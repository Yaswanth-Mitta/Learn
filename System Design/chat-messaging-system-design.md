# Chat / Messaging System (WhatsApp‑lite) — System Design (Interview Conversation Style)

> **Why this for a 1–2 yr backend engineer:** Real‑time messaging is the second‑most‑asked design after URL shortener. It tests: long‑lived connections (WebSockets), fan‑out, message ordering, durability, presence, push notifications, and the difference between read‑heavy and write‑heavy patterns. Asked at Meta, Slack, Microsoft, Hike, Hotstar, Swiggy (chat support), Razorpay support, Atlassian.

Format: **interview transcript** with 🟢 notes explaining *why* each answer scores.

---

## Table of Contents

1. [Problem & Clarifications](#1-problem--clarifications)
2. [Requirements](#2-requirements)
3. [Capacity Estimation](#3-capacity-estimation)
4. [API & Protocol Design](#4-api--protocol-design)
5. [WebSocket vs Long‑Poll vs SSE vs MQTT](#5-websocket-vs-longpoll-vs-sse-vs-mqtt)
6. [High‑Level Architecture](#6-highlevel-architecture)
7. [Connection Layer — The Chat Service](#7-connection-layer)
8. [The Routing Problem (Where Is User B Connected?)](#8-the-routing-problem)
9. [Message Storage — Why Cassandra, Not MySQL/MongoDB](#9-message-storage)
10. [1‑to‑1 Send Flow (Step‑by‑Step)](#10-1to1-send-flow)
11. [Group Chat — Fan‑Out](#11-group-chat--fanout)
12. [Delivery Receipts (Sent/Delivered/Read)](#12-delivery-receipts)
13. [Offline Users & Push Notifications](#13-offline-users--push)
14. [Online / Presence (Last Seen, Typing)](#14-online--presence)
15. [Media Messages](#15-media-messages)
16. [End‑to‑End Encryption (High Level)](#16-endtoend-encryption)
17. [Failure & Edge Cases](#17-failure--edge-cases)
18. [Common Follow‑ups](#18-common-followups)
19. [Scorecard](#19-scorecard)

---

## 1. Problem & Clarifications

> **I:** "Design a messaging system like WhatsApp."

> **You:** "Massive scope — let me scope it down with you."

| Question | Why |
|----------|-----|
| 1‑to‑1 only, or also groups? Max group size? | Fan‑out design |
| Real‑time delivery latency target? | Drives connection model |
| Are messages persisted on server forever, or only until delivered? | Storage size |
| Read receipts / typing / presence? | Extra event traffic |
| Media (image/video/voice)? | Need object storage path |
| Multi‑device (phone + web)? | Per‑device fan‑out |
| E2E encryption required? | Server can't read messages → no server‑side search |
| Scale: DAU, msgs/day? | Capacity + sharding |

> **I:** "1‑to‑1 + groups up to 256, ≤500ms p99 delivery, persist until delivered then keep 30 days, all of read/typing/presence, media via separate flow, multi‑device, ignore E2E details (just architect for it), 200M DAU, 50B messages/day."

---

## 2. Requirements

**Functional**
- Send/receive text messages 1‑to‑1 and in groups (≤256 members).
- Delivery receipts: sent → delivered → read.
- Presence: online / last‑seen, typing indicators.
- Offline message delivery (push notification + replay on reconnect).
- Multi‑device (one user, ≤4 active devices).
- Media: photos/videos/voice (out‑of‑band upload).
- Message history (last 30 days on server; longer kept on device).

**Non‑functional**
- Delivery p99 ≤ 500ms for online recipients.
- Availability ≥ 99.99% for send.
- Durability: a delivered message is never lost.
- Ordering: messages in a conversation arrive in the order the sender sent them.

---

## 3. Capacity Estimation

```
DAU:               200M
Messages/day:      50B
Avg msgs/sec:      50B / 86,400 ≈ 580K msgs/sec
Peak (2.5×):       ~1.5M msgs/sec

Avg msg size (incl metadata): 200 B
Storage/day:       50B × 200B = 10 TB/day
30‑day hot store:  300 TB

Open connections:  200M concurrent (worst case) → at 50K conn / server = 4,000 chat servers
Bandwidth ingress: 1.5M msgs/s × 200B = 300 MB/s in
Egress (fan‑out):  ~2× (delivered + receipts) = 600 MB/s
```

🟢 **Doing this estimation out loud is mandatory.** It justifies every later choice.

---

## 4. API & Protocol Design

Two layers:
1. **Stateless REST** for auth, history fetch, media upload signed URLs.
2. **Persistent WebSocket** for live messaging.

**WebSocket message envelope (JSON or Protobuf):**
```json
{ "type": "MSG",
  "msgId": "client-uuid-abc",      // client-generated for idempotency
  "convoId": "c_42",
  "from": "u_1",
  "to": "u_2",                     // or groupId
  "body": "hey",
  "ts": 1717245600123 }

{ "type": "ACK", "msgId": "client-uuid-abc", "serverMsgId": "s_99", "serverTs": ... }
{ "type": "DELIVERED", "msgId": "s_99", "by": "u_2", "ts": ... }
{ "type": "READ",      "msgId": "s_99", "by": "u_2", "ts": ... }
{ "type": "TYPING",    "convoId": "c_42", "from": "u_1", "state": "start" }
```

🟢 **Why Protobuf in production:** 30–50% smaller than JSON × 1.5M msgs/s = serious bandwidth savings. Mention it.

🟢 **Client‑generated `msgId`** = idempotency on reconnect; server `ACK`s with stable `serverMsgId`.

---

## 5. WebSocket vs Long‑Poll vs SSE vs MQTT

> **I:** "Why WebSocket?"

| Protocol | Direction | Overhead | Battery | Verdict |
|----------|-----------|----------|---------|---------|
| HTTP Polling | Client pulls | High (req every X sec) | Awful | ❌ |
| HTTP Long‑Poll | Pseudo‑push | Moderate | OK | 🟡 Fallback only |
| Server‑Sent Events (SSE) | Server → Client only | Low | Good | ❌ One‑way; we need both directions |
| **WebSocket** | Full duplex over TCP | Low (after handshake) | Good | ✅ Default for web + desktop |
| **MQTT** | Pub/sub over TCP | Lowest | **Best on mobile** | ✅ WhatsApp actually uses this on mobile |

> **You:** "I'd use **WebSocket for web/desktop** and **MQTT for mobile** because MQTT has smaller keep‑alive packets — meaningful on cellular battery. Both terminate at the same connection layer behind a protocol adapter."

🟢 **WhatsApp famously uses MQTT.** Knowing that scores points.

---

## 6. High‑Level Architecture

```
   Mobile / Web Client
          │
          ▼
   ┌──────────────────────┐                ┌──────────────────────┐
   │  Load Balancer (L4)  │                │  REST API Service    │
   │  sticky by userId    │                │  (auth, history,     │
   └──────┬───────────────┘                │   contacts, media)   │
          │                                └─────────┬────────────┘
   ┌──────▼───────────────┐                          │
   │  Chat Service (WS)   │  ◀── publishes ─▶  Kafka (msg + events)
   │  4,000 stateless     │                          │
   │  conn nodes          │                          │
   └──────┬───────────────┘             ┌────────────┼─────────────┐
          │  reads where user lives     ▼            ▼             ▼
   ┌──────▼────────┐        Storage Writer    Push Notifier   Receipts Writer
   │  Routing /    │             │
   │  Session Svc  │◀────────────┘
   │  (user→node)  │             │
   └──────┬────────┘             ▼
          │                Cassandra (messages)
          ▼
        Redis  (session map, presence, undelivered queue)

   APNs / FCM ◀─ Push Notifier
```

---

## 7. Connection Layer (Chat Service)

- Long‑lived WebSocket per device.
- Stateless service; each node holds ~50K connections (a beefy box can do 1M; we keep room).
- On connect:
  1. JWT auth.
  2. Register in **Session Service (Redis)**: `userId:deviceId → nodeId`.
  3. Drain pending messages from **undelivered queue** for this user.
- On disconnect: remove session entry (TTL backup if crash).

🟢 **Why stateless:** any node can serve any user; we just need the *map* of where users are. This is the **Routing Problem**.

---

## 8. The Routing Problem

> **I:** "User A on node N1 sends to User B. How does N1 reach the node holding B?"

**Three approaches:**

| Approach | How | Pros | Cons |
|----------|-----|------|------|
| Pin user to node via consistent hashing | LB picks node by `hash(userId) mod N` | Simple lookup | Rebalancing on scale; hot users |
| Sticky LB + service registry | LB picks any free node; record in Redis | Even load | Extra Redis lookup |
| **Pub/sub broker (Kafka/Redis Streams)** | Producer publishes to topic `user:B`; B's node subscribes | Decouples sender/receiver; broker handles delivery | More moving parts |

> **You:** "I'd use **sticky LB + Redis session map**:
> - On connect, store `userId → nodeId` in Redis with a TTL refreshed by heartbeat.
> - On send, the sender's node looks up the receiver's node and RPCs it directly (HTTP/2 or gRPC) — sub‑millisecond on the same DC LAN.
> - **Plus Kafka** for durable replication and offline message storage."

🟢 **Why hybrid:** Direct RPC for live delivery (low latency), Kafka for "persist always, deliver eventually" guarantee.

---

## 9. Message Storage — Why Cassandra?

> **I:** "Which database for messages?"

| Store | Pros | Cons | Verdict |
|-------|------|------|---------|
| MySQL/Postgres | ACID, joins | Single‑node write throughput; partitioning by conversation is painful at 1.5M w/s | ❌ |
| MongoDB | Flexible schema | Replica set master = write bottleneck; ops harder than Cassandra at this scale | ❌ |
| **Cassandra** | Linear write scaling, time‑series friendly, tunable consistency, no single master | Eventual consistency; expensive ad‑hoc queries | ✅ |
| DynamoDB | Managed, scalable | Cost at 50B writes/day; AWS lock‑in | 🟡 |
| HBase | Used by FB Messenger | Operational heavy | 🟡 |

**Schema (Cassandra):**
```cql
CREATE TABLE messages (
  convo_id     uuid,
  bucket       int,            -- day bucket
  msg_ts       timeuuid,       -- TIMEUUID = sortable + unique
  sender_id    uuid,
  body         text,
  PRIMARY KEY ((convo_id, bucket), msg_ts)
) WITH CLUSTERING ORDER BY (msg_ts DESC);
```

- **Partition key:** `(convo_id, bucket)` — keeps partitions bounded.
- **Clustering key:** `msg_ts DESC` — latest messages first, perfect for "load last 50."
- **Pagination:** by `msg_ts`.
- **TTL:** 30 days on rows; old data auto‑expires.

🟢 **Why bucketing:** a 5‑year‑old WhatsApp group chat could have millions of messages — without a bucket, the partition explodes (>100MB Cassandra limit).

---

## 10. 1‑to‑1 Send Flow (Step‑by‑Step)

> **I:** "Walk me through User A sending 'hi' to User B."

1. A's app sends `MSG{clientMsgId, to: B, body}` over WebSocket to **Node N1**.
2. N1 assigns `serverMsgId` (snowflake ID — sortable, time‑ordered).
3. N1 writes to Cassandra **synchronously** (durability) — quorum write, ~10ms.
4. N1 publishes to Kafka topic `chat.events` (for receipts pipeline, analytics, replication).
5. N1 ACKs back to A: `ACK{clientMsgId → serverMsgId}` ← A's UI shows ✓.
6. N1 looks up `B` in Redis session map.
   - **Online:** found node N7 → gRPC push to N7 → N7 sends `MSG` down B's WebSocket. B's app sends `DELIVERED` back. N1 forwards to A: ✓✓.
   - **Offline:** Redis entry missing → N1 writes `serverMsgId` into **undelivered queue** (Redis list per user) and triggers a **push notification** via FCM/APNs.
7. When B reopens app → reconnects → drains undelivered queue → ACKs → DELIVERED bubbles back to A.
8. When B's UI scrolls msg into view → app sends `READ` → N7 → Kafka → status writer → eventually to A.

🟢 **Why write before ACK:** if we crash after ACK but before persist, message is lost. Durability > 10ms latency.

🟢 **Why Snowflake ID:** distributed unique + sortable by time without coordination.

---

## 11. Group Chat — Fan‑Out

256 members. A sends 1 message → 255 deliveries.

### Fan‑out on Write (server expands)
- A's node writes once to the group's Cassandra row.
- A's node publishes 255 delivery jobs to Kafka; worker fans out to each member's node.
- ✅ Receivers see message instantly.
- ❌ Write amplification: 1 send = 255 deliveries.

### Fan‑out on Read (client pulls)
- A's node writes once. Members pull the group's recent messages periodically.
- ✅ Cheap writes.
- ❌ Polling latency, doesn't fit real‑time.

> **You:** "For 1‑to‑1 and small groups (≤256), **fan‑out on write** — bounded amplification, real‑time experience. For mega‑groups or channels (e.g., 100K subscribers), **switch to fan‑out on read** because writing 100K notifications per message is unsustainable. This is exactly what Twitter does for celebrity tweets — *hybrid fan‑out*."

🟢 **The hybrid fan‑out answer is the senior‑level move.** Even mentioning it lifts you above peers.

---

## 12. Delivery Receipts

Three states per message per recipient: `sent` (stored on server), `delivered` (recipient device received), `read` (recipient opened).

- Each transition = a tiny event.
- Receipts are noisy: group of 256, 1 message → up to 510 receipt events.
- **Aggregate at the client** (don't send a READ per message; send a single READ‑UP‑TO `serverMsgId`). Reduces traffic 10×.
- Store as a separate `receipts` table keyed by `(convo_id, user_id)` storing `last_delivered_ts`, `last_read_ts`.

---

## 13. Offline Users & Push

- Push provider: **APNs (iOS), FCM (Android), Web Push (browser)**.
- On send to offline user: server queues message in Cassandra (already persisted) + triggers push.
- Push payload should be **minimal** — just "new message from Alice"; the actual message is pulled when the app opens (don't send sensitive content via APNs/FCM since they pass through Apple/Google).
- When app reopens → reconnects → server replays from last `serverMsgId` the client has.

---

## 14. Online / Presence

Most chatty data in the system. **Don't put it in Cassandra.**

- Stored in Redis: `presence:userId → { lastSeen, deviceCount }`.
- Heartbeat every 30s while connected.
- On disconnect → write `lastSeen = now`.
- Friends/contacts subscribe to presence updates **on demand only** (when chat window is open). Don't push presence for 5000 contacts.
- **Typing indicator** is an *ephemeral pub/sub* event — never persisted. TTL 5s.

🟢 **Saying "we don't store presence in our durable store" wins the question** — many candidates wastefully push presence into the message DB.

---

## 15. Media Messages

Never tunnel media through WebSocket.

```
Client wants to send photo:
  1. POST /v1/media/upload-url            → returns presigned S3 PUT URL
  2. Client PUTs bytes directly to S3
  3. Client sends WebSocket MSG with type=IMAGE, mediaId=...
  4. Recipient gets MSG; downloads via presigned GET URL
```

- CDN in front of S3 for downloads.
- Thumbnails generated async (Lambda triggered on S3 PUT).
- Server stores only the `mediaId` and metadata (size, mime, dimensions, blur‑hash).

---

## 16. End‑to‑End Encryption (High Level)

If E2E is required (WhatsApp, Signal):
- Each device has an **identity key pair** (long‑term).
- **Signal Protocol / Double Ratchet** establishes per‑conversation symmetric keys.
- Server stores **ciphertext only** — cannot read messages.
- Server still routes, persists, and notifies.

**Implications you should mention:**
- No server‑side search.
- Multi‑device requires per‑device encryption fan‑out (1 group msg in 256‑member group with 2 devices each = 512 ciphertexts).
- Backups need user‑held key.

---

## 17. Failure & Edge Cases

| Scenario | Handling |
|----------|----------|
| Network drops mid‑send | Client retries with same `clientMsgId`; server dedupes via Cassandra IF NOT EXISTS or Redis `SETNX` |
| Chat node crashes | LB rejects new conns to it; clients reconnect; sessions in Redis expire via TTL |
| Cassandra hot partition | Bucket by day; for huge groups, additionally bucket by hour |
| Out‑of‑order delivery | Sort on client by `serverMsgId`; UI never trusts arrival order |
| User on 2 devices | Each device = its own session entry; deliver to all; receipts aggregate |
| Message lost between Kafka producers and consumers | At‑least‑once + idempotent consumers (`serverMsgId` dedupe) |
| User blocks another user | Send rejected at the sender's node; sender's UI still shows ✓ (per WhatsApp design choice — privacy) |

---

## 18. Common Follow‑ups

**Q: How do you guarantee in‑order delivery?**
A: Single producer (the sender) writes with monotonically increasing `serverMsgId` from the sender's node. Receiver sorts by `serverMsgId`. Within a single conversation pinned to a partition, Kafka preserves order.

**Q: What if I have 10 devices?**
A: Each is a separate session; fan‑out N copies. Receipts aggregated per user, not per device.

**Q: How do you do search?**
A: With E2E: search runs on‑device only (each device indexes its own copy). Without E2E: server‑side Elasticsearch with conversation ACLs.

**Q: How do you handle "this message was deleted"?**
A: Tombstone — write a special event with `op=DELETE, targetMsgId=...`. All clients delete locally on receipt; server keeps tombstone for late joiners.

**Q: How do you scale the WebSocket layer?**
A: Stateless nodes behind L4 LB. Autoscale on connection count. Connection drain on shutdown — send `RECONNECT` hint so clients reconnect to a new node.

**Q: How do you handle a celebrity broadcast (100K members)?**
A: That's a channel, not a chat. Switch to **fan‑out on read** + **CDN‑cached recent messages** + rate limit posting.

**Q: How do you guarantee a message is durable before ACK?**
A: Cassandra write at `QUORUM` (e.g., 2 of 3 replicas) **then** ACK. Don't ACK on Kafka publish alone.

**Q: Cost?**
A: Storage dominates at 10 TB/day → ~$2K/day at S3 Glacier‑equivalent tiering. Chat servers (4K nodes) ≈ $100K/mo. Total roughly mid‑seven‑figures/yr for the messaging plane at this DAU — comparable to public benchmarks.

---

## 19. Scorecard

| Criterion | What scores |
|-----------|-------------|
| Asked about scope (groups, devices, E2E) | ✅ |
| Justified WebSocket / MQTT choice | ✅ |
| Explained routing (Redis session + direct RPC) | ✅ |
| Bucketed Cassandra schema correctly | ✅ |
| Distinguished fan‑out on write vs read; mentioned hybrid | ✅ Senior‑level |
| Separated presence into Redis (not in main DB) | ✅ |
| Out‑of‑band media via S3 + signed URLs | ✅ |
| Idempotency via `clientMsgId` | ✅ |
| Offline → push notification + replay on reconnect | ✅ |
| Compared 2+ options for *every* major choice | ✅ |

---

## Final Mental Model

At 1–2 years of experience, what interviewers really want:
1. You **decompose** a vague problem into bounded pieces.
2. You **always compare 2+ options** and pick one with reasoning tied to *the* constraint you uncovered in clarification.
3. You **think about failure modes** before you finish the happy path.
4. You **use the right tool for the right traffic shape** (Cassandra for write‑heavy time‑series, Redis for ephemeral hot state, Kafka for replay, RDBMS for relational config).
5. You **communicate** — narrate while drawing.

Run that loop, and you'll clear it.
