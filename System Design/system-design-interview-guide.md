# System Design Interview Guide
### How to Crack Any System Design Interview End-to-End

> **Instructor's Note:** System design interviews are not about finding the "correct" answer — they are about demonstrating structured thinking, knowing trade-offs, and communicating clearly under ambiguity. This guide teaches you the exact process.

---

## Table of Contents

1. [What Interviewers Are Really Evaluating](#1-what-interviewers-are-really-evaluating)
2. [The 7-Step Framework](#2-the-7-step-framework)
3. [Step 1 — Clarify Requirements (5 min)](#step-1--clarify-requirements-5-min)
4. [Step 2 — Capacity Estimation (5 min)](#step-2--capacity-estimation-5-min)
5. [Step 3 — Define the API (3 min)](#step-3--define-the-api-3-min)
6. [Step 4 — High-Level Design (10 min)](#step-4--high-level-design-10-min)
7. [Step 5 — Deep Dive (15 min)](#step-5--deep-dive-15-min)
8. [Step 6 — Handle Trade-offs (5 min)](#step-6--handle-trade-offs-5-min)
9. [Step 7 — Wrap Up & Identify Bottlenecks (2 min)](#step-7--wrap-up--identify-bottlenecks-2-min)
10. [Questions to Ask the Interviewer](#10-questions-to-ask-the-interviewer)
11. [Communication Strategies](#11-communication-strategies)
12. [Common Mistakes to Avoid](#12-common-mistakes-to-avoid)
13. [Numbers Every Engineer Must Know](#13-numbers-every-engineer-must-know)
14. [The Trade-off Decision Matrix](#14-the-trade-off-decision-matrix)
15. [Practice Problem Bank](#15-practice-problem-bank)

---

## 1. What Interviewers Are Really Evaluating

| Signal | What They Look For |
|---|---|
| **Problem Scoping** | Do you clarify before jumping in? |
| **Structured Thinking** | Do you have a clear, repeatable framework? |
| **Technical Breadth** | Do you know the components and how they fit? |
| **Technical Depth** | Can you go deep on any component when asked? |
| **Trade-off Reasoning** | Do you know *why* you chose something? |
| **Communication** | Can you explain complex ideas simply? |
| **Scalability Instinct** | Do you naturally think about scale? |

> A candidate who articulates **why they chose SQL over NoSQL** impresses more than one who just says "I'd use Postgres."

---

## 2. The 7-Step Framework

Use this for every system design problem. Never skip a step.

```mermaid
flowchart TD
    A[Problem Statement] --> B[Step 1: Clarify Requirements\n5 min]
    B --> C[Step 2: Capacity Estimation\n5 min]
    C --> D[Step 3: Define APIs\n3 min]
    D --> E[Step 4: High-Level Design\n10 min]
    E --> F[Step 5: Deep Dive\n15 min]
    F --> G[Step 6: Trade-offs\n5 min]
    G --> H[Step 7: Bottlenecks & Wrap-up\n2 min]

    style A fill:#4a4a4a,color:#fff
    style B fill:#1a73e8,color:#fff
    style C fill:#1a73e8,color:#fff
    style D fill:#1a73e8,color:#fff
    style E fill:#0d7a0d,color:#fff
    style F fill:#0d7a0d,color:#fff
    style G fill:#b8460b,color:#fff
    style H fill:#b8460b,color:#fff
```

**Time allocation for a 45-minute interview:**

```
0:00 - 0:05  → Clarify requirements
0:05 - 0:10  → Capacity estimation
0:10 - 0:13  → API design
0:13 - 0:23  → High-level design
0:23 - 0:38  → Deep dive (interviewer-guided)
0:38 - 0:43  → Trade-offs discussion
0:43 - 0:45  → Wrap-up, bottlenecks, future work
```

---

## Step 1 — Clarify Requirements (5 min)

This is the **most important step**. Jumping straight to design without clarity is the #1 mistake.

### Functional Requirements Questions

These define **what the system does**.

```
"What are the core features for this design scope?
 What can I leave out?"

For a URL Shortener:
  ✅ Must have: Create short URL, redirect, expiry
  ❌ Out of scope: Analytics dashboard, user accounts (unless specified)

For a Chat App:
  ✅ Must have: 1-on-1 messaging, message delivery
  ❌ Out of scope: Voice/video, message reactions (unless specified)
```

### Non-Functional Requirements Questions

These define **how well the system performs**.

```
Ask about:
- Scale:         "How many users? DAU? Requests per second?"
- Availability:  "What uptime is expected? 99.9%? 99.99%?"
- Latency:       "What's the acceptable p99 response time?"
- Consistency:   "Is strong consistency required, or is eventual OK?"
- Durability:    "Can we lose data? How much?"
- Geography:     "Global system? One region?"
- Read/Write ratio: "Is this read-heavy or write-heavy?"
```

### Template for Requirements Clarification

```
"Before I start designing, let me clarify the requirements.

Functionally, I'm thinking the system needs to:
  1. [Core feature 1]
  2. [Core feature 2]
  3. [Core feature 3]
  Are there any other must-haves, or things I should explicitly exclude?

Non-functionally:
  - Scale: I'll assume [X] DAU / [Y] RPS — does that sound right?
  - Availability: I'll target [99.99%] — any SLA we need to hit?
  - Consistency vs Latency: I'll lean toward [availability/consistency]
    because [reason] — is that acceptable?

Let me also confirm: are we designing for global or single-region?"
```

---

## Step 2 — Capacity Estimation (5 min)

Estimation drives your architectural choices. A system serving 1K users is built very differently from one serving 100M.

### The Back-of-Envelope Method

```
1. Start with DAU (Daily Active Users)
2. Derive requests per second (RPS)
3. Estimate storage requirements
4. Estimate bandwidth
5. Identify the dominant constraint
```

### Estimation Cheat Sheet

```
Traffic:
  DAU × average_requests_per_user / 86,400 = RPS
  Peak RPS ≈ average RPS × 2-5x

Storage (per year):
  writes_per_second × record_size × 86,400 × 365

Bandwidth:
  RPS × average_response_size

Example — URL Shortener:
  100M DAU
  Each user creates 1 URL, clicks 10 URLs per day
  Writes: 100M / 86,400 ≈ 1,160 writes/sec → ~1K writes/sec
  Reads:  1B / 86,400  ≈ 11,574 reads/sec  → ~12K reads/sec
  Read:Write ratio = 12:1 → READ HEAVY

  Storage (per URL record ≈ 500 bytes):
  1K writes/sec × 500B × 86,400 × 365 ≈ 15.7 TB/year
```

### Common Scale Tiers

| Scale | DAU | RPS | Architecture |
|---|---|---|---|
| Small | < 10K | < 10 | Single server + DB |
| Medium | 10K – 1M | 10 – 1K | Multiple servers, single DB with replica |
| Large | 1M – 100M | 1K – 100K | Sharded DB, caching, CDN, multiple regions |
| Hyper | 100M+ | 100K+ | Full distributed system, custom solutions |

---

## Step 3 — Define the API (3 min)

Define the main API endpoints before drawing boxes. This anchors the design.

```
"Let me define the key APIs to make sure we agree on the contract."

For URL Shortener:
  POST /urls
    body: { long_url, expiry_days }
    returns: { short_code, short_url }

  GET /{short_code}
    returns: 301/302 redirect to long_url

For Notification System:
  POST /notifications
    body: { user_id, type, message, channels: ["push", "email"] }
    returns: { notification_id, status }
```

---

## Step 4 — High-Level Design (10 min)

Draw the major components and their connections. **Think in terms of boxes and arrows**.

### Components to Always Consider

```mermaid
graph TD
    Client["👤 Client\n(Web / Mobile / API)"]
    DNS["🌐 DNS"]
    CDN["📦 CDN\n(CloudFront / Akamai)"]
    LB["⚖️ Load Balancer"]
    GW["🚪 API Gateway\n(Auth, Rate Limit)"]
    SVC["⚙️ Application Servers\n(Stateless)"]
    CACHE["⚡ Cache\n(Redis)"]
    DB["🗄️ Primary DB\n(Write)"]
    RDB["🗄️ Read Replica\n(Read)"]
    MQ["📨 Message Queue\n(Kafka)"]
    WORKER["🔧 Worker/Consumer"]
    OBJ["🪣 Object Storage\n(S3)"]

    Client --> DNS
    DNS --> CDN
    CDN --> LB
    LB --> GW
    GW --> SVC
    SVC --> CACHE
    SVC --> DB
    SVC --> RDB
    SVC --> MQ
    MQ --> WORKER
    WORKER --> OBJ
    DB --> RDB
```

### HLD Drawing Tips

```
1. Start with the client on the left / top
2. Draw the "happy path" data flow first
3. Add cross-cutting components (LB, cache, queue) next
4. Label every arrow with the operation
5. Note key data stores and their type (SQL / NoSQL / Object)
6. Don't get lost in details — save for deep dive
```

### Saying This Out Loud

> *"A request comes in from the client, hits DNS which resolves to our load balancer. The load balancer distributes across stateless application servers. For reads, the server checks Redis cache first. On cache miss, it queries the read replica. For writes, it goes to the primary database and also publishes an event to Kafka for async processing."*

---

## Step 5 — Deep Dive (15 min)

The interviewer will steer you here. Be ready to deep-dive **any** component. Common deep dives:

### Deep Dive Topics & What to Cover

| Component | Key Points to Cover |
|---|---|
| **Database** | Schema design, indexing strategy, sharding key, replication lag |
| **Cache** | What to cache, eviction policy, cache invalidation, stampede prevention |
| **Message Queue** | Delivery guarantees (at-least-once), consumer groups, partition strategy |
| **Load Balancer** | Algorithm (round-robin, least-connections, consistent hash) |
| **Auth** | JWT vs session, token refresh, scope validation |
| **Search** | Inverted index, Elasticsearch, tokenization, ranking |
| **Unique ID** | UUID, Snowflake ID, auto-increment trade-offs |
| **Consistency** | What needs strong consistency vs eventual? How to achieve it? |

### Unique ID Generation — Common Deep Dive

```
Options:
1. Auto-increment DB         → Simple, not distributed-safe
2. UUID v4                   → Globally unique, but random (bad for B-tree index)
3. Twitter Snowflake         → 64-bit: timestamp(41) + datacenter(5) + machine(5) + sequence(12)
4. ULID                      → Lexicographically sortable UUID

Snowflake breakdown:
  [sign 1bit][timestamp 41bit][datacenter 5bit][machine 5bit][sequence 12bit]
  → 41-bit timestamp = 69 years from epoch
  → 4096 IDs per millisecond per machine
```

---

## Step 6 — Handle Trade-offs (5 min)

Every design choice is a trade-off. Proactively mention alternatives you considered and why you chose your approach.

### Trade-off Framework

```
For every major decision, say:
"I chose [X] over [Y] because [reason], accepting the trade-off that [downside]."

Examples:
  "I chose SQL over NoSQL because we need ACID transactions for payments,
   accepting that horizontal scaling will require sharding rather than
   native horizontal scale."

  "I chose eventual consistency for the social feed because strong
   consistency would require distributed locks and hurt latency by 10x,
   and users can tolerate seeing a post 1-2 seconds late."

  "I chose polling over WebSockets for notifications because it's
   simpler to implement and our SLA allows 30-second delivery windows.
   For real-time chat I would choose WebSockets."
```

### Common Trade-off Pairs

| Choose A | Choose B | When |
|---|---|---|
| SQL | NoSQL | Transactions vs. scale/flexibility |
| Strong consistency | Eventual consistency | Correctness vs. availability/latency |
| Sync processing | Async (queue) | Latency vs. throughput/resilience |
| Monolith | Microservices | Simplicity vs. independent scaling |
| Cache | Always DB | Speed vs. consistency |
| Push (WebSocket) | Pull (polling) | Real-time vs. simplicity |
| Horizontal scale | Vertical scale | Cost/complexity vs. simplicity |

---

## Step 7 — Wrap Up & Identify Bottlenecks (2 min)

End strong. Show you can think beyond the happy path.

```
"Let me quickly summarize what we've designed and call out potential
 bottlenecks and how I'd address them.

 Bottleneck 1: The primary database becomes the bottleneck at 50K+ writes/sec
               → Solution: Shard by user_id / region

 Bottleneck 2: The cache layer — Redis is single-threaded
               → Solution: Redis Cluster with consistent hashing

 Bottleneck 3: Message queue consumer lag during traffic spikes
               → Solution: Auto-scaling consumer groups + DLQ for failures

 If I had more time, I'd also add:
 - Circuit breakers between services
 - Distributed tracing (Jaeger/Zipkin)
 - A canary deployment pipeline
 - Multi-region active-active setup"
```

---

## 10. Questions to Ask the Interviewer

### Phase 1: Scoping (Ask at the Start)

```
Functional:
  "What are the top 3 features we must design today?"
  "What can I explicitly leave out of scope?"
  "Should I design the admin/ops tooling or just the user-facing API?"

Scale:
  "How many daily active users are we designing for?"
  "What's the expected read-to-write ratio?"
  "Are there peak usage patterns? (e.g., flash sales, holidays)"

Availability:
  "What's the uptime SLA? 99.9% or 99.99%?"
  "Is this a global system or single-region?"
  "What happens if a component goes down — degrade gracefully or fail hard?"

Data:
  "How long should we retain data?"
  "Are there data residency or compliance requirements (GDPR, PCI-DSS)?"
  "Can we lose any data? What's the RPO (Recovery Point Objective)?"
```

### Phase 2: Deep Dive (Ask When Redirected)

```
"Which component would you like me to go deeper on?"
"Should I focus on the read path or the write path here?"
"Are there any specific failure scenarios you'd like me to address?"
"Would you like me to go into the database schema, or stay at component level?"
```

### Phase 3: Clarification During Design

```
"I'm going to make an assumption here — [assumption]. Does that align
 with your expectations?"
"I see two approaches here: [A] or [B]. Given our latency requirements,
 I'd lean toward [A]. What do you think?"
```

---

## 11. Communication Strategies

### Narrate Your Thinking

Never go silent. Think out loud.

```
❌ Silent → draws diagram → says "done"

✅ "I'm thinking about where to put the cache. The question is whether
    to cache at the API gateway level or application level. Since our
    data is user-specific, a shared gateway cache won't work, so I'll
    put Redis at the application layer keyed by user_id..."
```

### Signal Breadth, Then Depth

```
"There are a few ways to handle this:
  Option 1: [brief description] — pros/cons
  Option 2: [brief description] — pros/cons
  I'd go with Option 2 because [specific reason tied to requirements]."
```

### Use Precise Vocabulary

Instead of: *"I'd use a fast database"*
Say: *"I'd use Redis with an LRU eviction policy for hot-path reads, TTL of 1 hour"*

Instead of: *"Split the service"*
Say: *"I'd apply CQRS — separate the write model (command) from the read model (query) because our read patterns are fundamentally different from our write patterns"*

---

## 12. Common Mistakes to Avoid

```
❌ Jumping to solution without clarifying
   → Always spend 5 min on requirements

❌ Over-engineering from the start
   → Start simple, then scale

❌ Choosing a technology without justification
   → "I'd use Kafka because..." not just "I'd use Kafka"

❌ Designing only the happy path
   → Always address: what if the DB goes down? what if the service crashes?

❌ Ignoring the interviewer's hints
   → If they say "interesting, but what about X?" — they're guiding you

❌ Saying "it depends" without following up
   → "It depends — in this case, given our read-heavy workload, I'd choose..."

❌ Going deep on one component and never surfacing
   → Time-box your deep dives. Say "I could go deeper here, should I?"

❌ Not considering consistency
   → Every design has a consistency model — know what yours is

❌ Forgetting failure modes
   → Partial failure, network partition, database replication lag
```

---

## 13. Numbers Every Engineer Must Know

### Latency Numbers

```
Operation                    | Approx Latency
-----------------------------|----------------
L1 cache reference           | 0.5 ns
L2 cache reference           | 7 ns
RAM reference                | 100 ns
SSD random read              | 150 µs (150,000 ns)
HDD seek                     | 10 ms  (10,000,000 ns)
Same datacenter round trip   | 500 µs
Cross-region (US → EU)       | 150 ms
Mutex lock/unlock            | 25 ns
Send 1 KB over 1 Gbps network| 10 µs
```

### Powers of 2

```
2^10 = 1 KB
2^20 = 1 MB
2^30 = 1 GB
2^32 = 4 GB (IPv4 address space)
2^40 = 1 TB
2^64 = 18.4 × 10^18 (18.4 quintillion)
```

### Traffic Cheat Sheet

```
1 million requests/day  = ~12 req/sec
10 million/day          = ~115 req/sec
100 million/day         = ~1,150 req/sec (≈ 1.2K RPS)
1 billion/day           = ~11,574 req/sec (≈ 12K RPS)
```

### Storage Sizes

```
1 character = 1 byte
Short tweet (280 chars) = 280 bytes ≈ 300B
Average URL = 100 bytes
Average user profile = 1 KB
Average image thumbnail = 50 KB
Average HD photo = 5 MB
Average video (1 min HD) = 50 MB
```

---

## 14. The Trade-off Decision Matrix

Use this table during design to make fast, confident decisions:

| Requirement | Choose | Because |
|---|---|---|
| Financial transactions | SQL + ACID | Correctness > performance |
| Social feed, catalog | NoSQL (Cassandra/DynamoDB) | Scale, flexibility |
| User sessions | Redis | Speed, TTL support |
| Full-text search | Elasticsearch | Inverted index, relevance ranking |
| Time-series metrics | InfluxDB / TimescaleDB | Optimized for time-ordered data |
| File/image/video storage | Object store (S3) | Cheap, durable, scalable |
| Event streaming | Kafka | High throughput, replay, consumer groups |
| Simple job queue | RabbitMQ / SQS | Simpler ops, FIFO |
| Real-time notifications | WebSocket | Bi-directional, persistent connection |
| Read-heavy (stable data) | CDN + aggressive caching | Push data close to user |
| Write-heavy | Async + queue | Decouple write from processing |
| Strong consistency needed | Single-leader replication | One source of truth |
| High availability over consistency | Multi-leader / leaderless | AP in CAP theorem |

---

## 15. Practice Problem Bank

Work through these in order of complexity:

### Tier 1 — Fundamentals
- [ ] Design a URL Shortener (like bit.ly)
- [ ] Design a Rate Limiter
- [ ] Design a Key-Value Store
- [ ] Design a Web Crawler

### Tier 2 — Intermediate
- [ ] Design a Notification System
- [ ] Design a Pastebin (text sharing)
- [ ] Design a Typeahead/Autocomplete
- [ ] Design a News Feed (Facebook-style)

### Tier 3 — Advanced
- [ ] Design a Chat Application (WhatsApp)
- [ ] Design a Payment System (Stripe)
- [ ] Design a Ride-Sharing System (Uber)
- [ ] Design YouTube / Netflix (video streaming)
- [ ] Design a Distributed Message Queue (Kafka)
- [ ] Design a Search Engine (Google)

### For Each Practice Problem, Answer These

```
1. What are the functional requirements?
2. What are the non-functional requirements (scale, latency, availability)?
3. What is the read:write ratio?
4. What is the dominant storage type (relational, document, time-series, blob)?
5. Where are the bottlenecks as scale increases?
6. How do you handle failures?
7. How do you ensure data consistency?
```

---

## Quick Reference Cheat Sheet

```
INTERVIEW FLOW:
  Clarify (5) → Estimate (5) → API (3) → HLD (10) → Deep Dive (15) → Trade-offs (5) → Wrap-up (2)

KEY QUESTIONS TO ASK:
  → How many DAU?
  → Read:write ratio?
  → Consistency vs availability trade-off?
  → Global or single-region?
  → Uptime SLA?

TRADE-OFF PHRASES:
  → "I chose X over Y because [reason tied to requirements], accepting [trade-off]"
  → "This gives us [benefit] at the cost of [drawback], which is acceptable because..."
  → "There are two approaches: ... Given our [constraint], I'd go with..."

NEVER DO:
  → Start drawing without clarifying
  → Stay silent
  → Say "I'd use microservices" without explaining why
  → Ignore failure modes
  → Design only the happy path
```

---

*The best system designers are the best communicators. Design, explain, justify — repeat.*
