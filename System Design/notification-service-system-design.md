# Notification Service — System Design (Interview Conversation Style)

> **Why this for a 1–2 yr backend engineer:** Notifications (email, SMS, push, in‑app) are *everywhere* — order updates, OTPs, marketing, alerts. It's a favorite mid‑level system‑design problem because in 45 minutes it tests: queues, fan‑out, retries, idempotency, third‑party integration, and rate limiting. Expect this at Swiggy, Zomato, Razorpay, PhonePe, Amazon, Uber, Atlassian.

Format: **interview transcript** between **You** and **I (interviewer)**, with 🟢 notes on *why* each answer scores.

---

## Table of Contents

1. [Problem & Clarifications](#1-problem--clarifications)
2. [Requirements](#2-requirements)
3. [Capacity Estimation](#3-capacity-estimation)
4. [API Design](#4-api-design)
5. [High‑Level Architecture](#5-highlevel-architecture)
6. [Why a Queue? Why Not Direct Call?](#6-why-a-queue-why-not-direct-call)
7. [Kafka vs. SQS vs. RabbitMQ — Picking One](#7-kafka-vs-sqs-vs-rabbitmq)
8. [Channel Workers Design](#8-channel-workers-design)
9. [Templates & Personalization](#9-templates--personalization)
10. [User Preferences & Do‑Not‑Disturb](#10-user-preferences)
11. [Idempotency, Retries, Dead‑Letter Queue](#11-idempotency-retries-dlq)
12. [Rate Limiting Third‑Party Providers](#12-rate-limiting-thirdparty)
13. [Tracking Delivery (Status Pipeline)](#13-tracking-delivery)
14. [Scheduled & Bulk (Marketing) Notifications](#14-scheduled--bulk)
15. [Database Choices](#15-database-choices)
16. [Failure Scenarios](#16-failure-scenarios)
17. [Common Follow‑ups](#17-common-followups)
18. [Scorecard](#18-scorecard)

---

## 1. Problem & Clarifications

> **I:** "Design a notification service for our e‑commerce platform."

> **You:** "Sure. Quick clarifying questions first:"

| Question | Why |
|----------|-----|
| Which channels — email, SMS, push, in‑app, WhatsApp? | Defines workers |
| Transactional (OTP, order) only, or also marketing campaigns? | Very different scale + scheduling needs |
| Real‑time guarantees (OTP must arrive ≤ 5s) or best‑effort? | Drives queue + retry design |
| Volume: per‑day notifications? | Sizing |
| Do we send via our own infra or third‑party (Twilio, SendGrid, FCM)? | Almost always third‑party — confirms |
| Do we need delivery tracking + analytics? | Adds a write‑heavy pipeline |
| User preferences / unsubscribe? | Legal must (GDPR, CAN‑SPAM, DLT in India) |

> **I:** "All four channels (email/SMS/push/in‑app), both transactional and marketing, ~50M notifications/day peaking 3M/hour during a flash sale, third‑party providers, full tracking, full preference management."

---

## 2. Requirements

**Functional**
- Send notifications on multiple channels (email, SMS, push, in‑app).
- Support templated messages with variables.
- Respect user preferences + DND windows.
- Retry on failure with backoff.
- Track delivery status (queued, sent, delivered, failed, opened, clicked).
- Schedule notifications (future time).
- Bulk campaigns (millions in one shot).
- Idempotent — same logical event must not double‑notify.

**Non‑functional**
- Availability: 99.95%.
- Transactional latency: p99 from request → provider call ≤ 2s.
- Throughput: sustain 1K/s, burst to 10K/s.
- Durable — never silently drop a notification.

---

## 3. Capacity Estimation

```
Notifications/day: 50,000,000
Avg RPS:    50M / 86,400 ≈ 580 req/s
Peak burst: 3M / 3,600    ≈ 830 req/s sustained, 10,000 req/s spikes

Storage per notification record: ~1 KB
50M × 1 KB × 30 days       = 1.5 TB hot
50M × 1 KB × 365 days × 3y = 55 TB → archive cold storage (S3) after 90 days

Status events per notification: ~3 (queued, sent, delivered)
=> 150M events/day in a time‑series store
```

---

## 4. API Design

```http
POST /v1/notifications
{
  "userId": "u_123",
  "eventId": "order_shipped:o_456",   # for idempotency
  "templateId": "order_shipped_v3",
  "channels": ["email", "push"],       # optional; else from user pref
  "variables": { "orderId": "o_456", "eta": "Jun 3" },
  "priority": "transactional",         # or "marketing"
  "sendAt": null                       # ISO ts for scheduling
}

200 OK
{ "notificationId": "n_abcd", "status": "queued" }
```

```http
GET /v1/notifications/{id}      # status timeline
PUT /v1/users/{userId}/preferences
POST /v1/campaigns               # bulk
```

🟢 **Why `eventId`:** the upstream service supplies a stable business key; the notification service hashes it to dedupe. This is **the** idempotency mechanism.

---

## 5. High‑Level Architecture

```
                                                       ┌────────────────┐
  Order Service ──┐                                    │ Provider APIs  │
  Auth Service  ──┤                                    │ (Twilio,       │
  Payments      ──┼─▶  Notification API  ──┐           │  SendGrid,     │
  Marketing UI  ──┘   (validate, dedupe,   │           │  FCM, APNs)    │
                       enrich, route)      │           └──────▲─────────┘
                                           ▼                  │
                                  ┌───────────────┐           │
                                  │  Queue(s)     │           │
                                  │  per priority │           │
                                  │  + per channel│           │
                                  └─────┬─────────┘           │
                                        │                     │
                       ┌────────────────┼──────────┬──────────┤
                       ▼                ▼          ▼          │
                Email Worker      SMS Worker   Push Worker  In‑App Worker
                       │                │          │
                       └─────► Provider call + status update ◄─┘
                                        │
                                        ▼
                              Status Pipeline (Kafka) ─▶ Status DB
                                                      ─▶ Analytics (warehouse)

  Side stores:
    Postgres : users, preferences, templates, campaigns
    Redis    : idempotency cache, rate‑limit counters per provider
    Cassandra/DynamoDB : per‑notification status (write‑heavy, time‑series)
```

---

## 6. Why a Queue? Why Not Direct Call?

> **I:** "Why not just have the Order Service call Twilio directly?"

| Approach | Pros | Cons |
|----------|------|------|
| Direct call from caller | Simplest | Caller's latency = third‑party latency (Twilio can be 800ms); caller fails if provider is down; no retries; tightly coupled |
| **Queue + worker (async)** | Caller responds in 5ms; durable; retries; absorbs bursts; decouples scaling | One more component to operate |

🟢 **Decoupling is the *primary* reason notification services exist.** The Order Service should not care which provider sends the SMS, and should not wait for it.

---

## 7. Kafka vs. SQS vs. RabbitMQ

> **I:** "Which queue?"

| Property | Kafka | AWS SQS | RabbitMQ |
|----------|-------|---------|----------|
| Throughput | 🔥 Millions/s | ~3K/queue (use many) | 10s of K/s |
| Ordering | Per partition | FIFO queues only | Per queue |
| Retention | Days–weeks (replay!) | 4–14 days | Until consumed |
| Delivery | At‑least‑once | At‑least‑once | At‑least‑once |
| Ops cost | Heavy | Zero (managed) | Medium |
| Best for | Event streaming, analytics, replay | Simple work queues | Complex routing |

> **You:** "I'd use **two layers**:
> 1. **SQS** (or **RabbitMQ** if self‑hosted) for the work queue between API and workers — simple at‑least‑once delivery, dead‑letter queues built in, low operational cost.
> 2. **Kafka** for the **status event stream** — workers publish delivery status; multiple consumers fan out (Status DB, analytics warehouse, fraud detection). Retention lets us replay if a downstream is down.
>
> I would **not** put the work queue on Kafka unless we already operate it, because at‑least‑once is enough and SQS removes the cluster ops burden."

🟢 **Why this wins:** different tools for different jobs, justified by traffic shape — not "Kafka because Kafka."

### Why multiple queues?
- **Per priority:** OTP queue separate from marketing queue → marketing burst can't delay OTPs.
- **Per channel:** push and SMS have different rate limits and provider behaviors.

---

## 8. Channel Workers Design

Each worker is a stateless service that:
1. Polls its queue (long‑poll, batch of 10).
2. Loads template + variables.
3. Renders message.
4. Checks user prefs + DND.
5. Calls provider (Twilio / SendGrid / FCM / APNs).
6. Emits status event to Kafka.
7. ACKs message on success; on failure, lets visibility timeout expire (SQS retries automatically).

**Scaling:** workers are stateless → KEDA / HPA scales on queue depth. Target ≤ 60s lag.

---

## 9. Templates & Personalization

```
Template:
  id: order_shipped_v3
  channel: email
  subject: "Your order {{orderId}} has shipped"
  body_html: "<p>Hi {{firstName}}, ETA {{eta}}.</p>"
  locale: en-IN
  version: 3
```

- Stored in Postgres; cached in Redis with 5 min TTL.
- **Versioned** — A/B testing + rollback.
- Rendered with a safe templating engine (e.g., Handlebars/Mustache) — never `eval`.
- Locale per user; fallback to English.

🟢 **Versioning matters.** Interviewers love hearing "we kept v2 alive while rolling out v3 to 10% via feature flag, then ramped."

---

## 10. User Preferences

```
preferences:
  user_id        | channel | category    | enabled | dnd_start | dnd_end | tz
  u_123          | email   | promotional | false   |           |         | IST
  u_123          | push    | order       | true    | 22:00     | 07:00   | IST
```

- Always check before sending — even transactional must respect legal opt‑outs (e.g., promotional SMS in India needs DLT consent).
- Transactional **OTPs** bypass DND (legal requirement varies; document the policy).
- Unsubscribe links → write to this table.

---

## 11. Idempotency, Retries, DLQ

### Idempotency
- Client sends `eventId` (e.g., `order_shipped:o_456`).
- API computes `key = sha256(userId + eventId + channel)`.
- `SETNX key notificationId EX 86400` in Redis → if exists, return original `notificationId`. No re‑send.

### Retries
- Provider call wrapped in exponential backoff: 1s, 5s, 30s, 2m, 10m (max 5 attempts).
- Distinguish **retryable** (5xx, timeout, 429) from **non‑retryable** (400 — bad number/email; user opted out; invalid template).
- Non‑retryable → straight to DLQ, no retries.

### Dead‑Letter Queue
- After max attempts, message → DLQ.
- DLQ monitored; alerts fire if depth > 100.
- On‑call engineer inspects, fixes root cause, re‑drives if appropriate.

🟢 **Mentioning DLQs + retry classification = instant credibility.**

---

## 12. Rate Limiting Third‑Party Providers

Providers themselves rate‑limit:
- SendGrid: ~10K req/s on paid tiers.
- FCM: 600K msgs/min per project.
- Twilio: ~100 msgs/s per phone number.

If we blast 10K SMS at Twilio, they return 429 and we burn retries.

**Solution:** Token Bucket (see Rate Limiter doc) in Redis per provider, enforced by the worker before each call.

```
worker:
  if not tokenBucket.try_acquire("twilio_sms", 1):
      sleep small jitter, requeue with delay
  call provider
```

---

## 13. Tracking Delivery

Provider callbacks (webhooks) update status:

```
queued → sent → delivered → opened → clicked
                        ↘ bounced
                        ↘ failed
```

**Why Cassandra/DynamoDB for status?**
- Write‑heavy (~150M events/day).
- Lookup pattern: by `notification_id` (point query) and recent‑by‑user (time range).
- Schema:
  ```
  PK: notification_id     # for point lookup
  SK: status_timestamp    # ordered timeline
  ```
- Cassandra/DynamoDB handle high write throughput cheaply; Postgres would need heavy partitioning.

Webhook endpoint must:
- Verify signature (Twilio, SendGrid all sign).
- Be idempotent (provider may resend).

---

## 14. Scheduled & Bulk

### Scheduled
- Store `send_at` in Postgres.
- A **scheduler service** (cron‑driven, or Temporal/Airflow) wakes every minute, pulls due rows, enqueues them.
- **Why not Redis sorted set?** Works for small scale, but Postgres + index handles millions and survives restarts.

### Bulk Campaigns (e.g., 5M users at 6 PM)
- Marketing UI creates a **Campaign** row.
- **Fan‑out job** (Spark/Flink, or just a batch worker) reads target segment from data warehouse → produces N enqueue messages.
- Rate‑limit the producer so we don't drown the workers (e.g., 5M over 10 min = 8.3K/s — match provider capacity).
- **Send window control** — pause/resume campaign if delivery rate dips (provider blocking).

🟢 **Why separate campaign path:** mixing 5M marketing pushes with OTPs in one queue is how you delay an OTP. **Priority isolation.**

---

## 15. Database Choices — Recap

| Data | Store | Why |
|------|-------|-----|
| Templates, preferences, campaigns | Postgres | Relational, low write rate, transactions |
| Idempotency keys | Redis | TTL + atomic SETNX, micro‑second lookups |
| Rate‑limit counters | Redis | Same as above |
| Notification status events | Cassandra / DynamoDB | Write‑heavy, time‑series |
| Long‑term archive | S3 + Athena | Cheap, queryable |

---

## 16. Failure Scenarios

| Failure | Mitigation |
|---------|------------|
| Provider down (SendGrid 5xx) | Backoff + retry; if sustained → **failover to secondary provider** (Mailgun) via config flag |
| Our DB down | Queue absorbs incoming; degrade to "queued" status only |
| Worker crash mid‑send | At‑least‑once → message visibility timeout returns it; **idempotency dedupe in provider call (use providerMessageId returned)** |
| Webhook spam | Verify signature, rate‑limit per‑provider |
| Bad template deployed | Version + canary 5% → automated rollback on bounce‑rate spike |
| DDoS on API | Per‑caller rate limit + auth tokens |

---

## 17. Common Follow‑ups

**Q: How do you ensure an OTP arrives in 5 seconds?**
A: Separate **high‑priority queue** (own workers, own provider quota), skip preference checks, skip DND, use **primary + secondary provider in parallel** for critical OTPs with first‑wins.

**Q: A user complains they got 3 copies of the same email.**
A: Either upstream sent 3 events with different `eventId`s, or our worker double‑acked. Check: (1) idempotency key in Redis — was it set? (2) status table — N rows? (3) provider IDs — same provider message? Most common cause: upstream retried without idempotent key. Action: enforce required `eventId`.

**Q: We need to send in 10 languages.**
A: Per‑locale template versions; user preference stores locale; fallback chain (hi-IN → en-IN → en).

**Q: Cost optimization?**
A: Email costs ~$0.0001, SMS ~$0.005 — SMS dominates. (1) Suppress sending to known bad numbers (NX list). (2) Prefer push over SMS where the app is installed. (3) Negotiate volume rates. (4) Archive status events > 90 days to S3.

**Q: GDPR — user requests data deletion.**
A: Soft delete in Postgres + tombstone in Cassandra + remove from analytics warehouse via scheduled job. Templates rendered with PII are not stored after send (only IDs).

**Q: Observability?**
A: Per channel: send rate, success rate, p50/p99 latency from enqueue → provider response, DLQ depth, provider error breakdown. Alert on DLQ depth, sudden drop in success rate, queue lag > 60s.

---

## 18. Scorecard

| Criterion | What scores |
|-----------|-------------|
| Clarification | Asked about channels, scale, marketing vs transactional |
| Async thinking | Used queue, justified decoupling |
| Tool selection | Justified Kafka **vs** SQS instead of defaulting |
| Idempotency | Explicit `eventId` flow |
| Retries + DLQ | Classified retryable vs not |
| Priority isolation | Separate OTP queue from marketing |
| Provider abstraction | Multi‑provider failover |
| Operational maturity | Webhooks, DLQ, observability, GDPR, cost |
| Trade‑offs | Always compared 2+ options |

**Pro tip:** When the interviewer says *"What if X breaks?"*, **don't say "it won't."** Say *"Here's how it would degrade, and here's the recovery path."* That single shift moves you from junior to mid.
