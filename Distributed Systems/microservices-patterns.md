# Microservices Patterns — The Complete Guide

> **Goal:** Every pattern you need to know to design, build, debug, and interview about microservices as a 1–3 year backend engineer. Each pattern includes: what it is, when to use it, when NOT to use it, trade‑offs, and how it shows up in interviews.

---

## Table of Contents

1. [Why Microservices? (And When NOT)](#1-why-microservices-and-when-not)
2. [Decomposition Patterns](#2-decomposition-patterns)
3. [Communication Patterns](#3-communication-patterns)
4. [API Gateway Pattern](#4-api-gateway-pattern)
5. [Backend for Frontend (BFF)](#5-backend-for-frontend-bff)
6. [Service Discovery](#6-service-discovery)
7. [Service Mesh](#7-service-mesh)
8. [Database Patterns (Database per Service & Shared DB)](#8-database-patterns)
9. [Saga Pattern (Distributed Transactions)](#9-saga-pattern)
10. [CQRS Pattern](#10-cqrs-pattern)
11. [Event Sourcing](#11-event-sourcing)
12. [Transactional Outbox Pattern](#12-transactional-outbox-pattern)
13. [Strangler Fig Pattern (Migration)](#13-strangler-fig-pattern)
14. [API Versioning](#14-api-versioning)
15. [Circuit Breaker Pattern](#15-circuit-breaker-pattern)
16. [Bulkhead Pattern](#16-bulkhead-pattern)
17. [Retry + Backoff + Jitter](#17-retry--backoff--jitter)
18. [Timeout Pattern](#18-timeout-pattern)
19. [Sidecar Pattern](#19-sidecar-pattern)
20. [Ambassador Pattern](#20-ambassador-pattern)
21. [Anti‑Corruption Layer](#21-anticorruption-layer)
22. [Idempotent Consumer](#22-idempotent-consumer)
23. [Competing Consumers](#23-competing-consumers)
24. [Priority Queue](#24-priority-queue)
25. [Inbox / Outbox for Exactly‑Once Semantics](#25-inbox--outbox-for-exactlyonce-semantics)
26. [Distributed Caching Patterns](#26-distributed-caching-patterns)
27. [Health Check & Watchdog](#27-health-check--watchdog)
28. [Log Aggregation & Correlation ID](#28-log-aggregation--correlation-id)
29. [Distributed Tracing](#29-distributed-tracing)
30. [Configuration Externalization](#30-configuration-externalization)
31. [Deployment Patterns (Blue/Green, Canary, Rolling, Shadow)](#31-deployment-patterns)
32. [Testing Patterns](#32-testing-patterns)
33. [Anti‑Patterns to Avoid](#33-antipatterns-to-avoid)
34. [Interview Questions](#34-interview-questions)
35. [Pattern Decision Matrix](#35-pattern-decision-matrix)

---

## 1. Why Microservices? (And When NOT)

### What microservices are
A system decomposed into **small, independently deployable services**, each owning its own data and communicating over the network (HTTP/gRPC/messaging).

### Real benefits (not just buzzwords)
- **Independent deploy** — ship Order Service without touching Payment Service.
- **Independent scale** — scale Search (read‑heavy) differently from Checkout (write‑heavy).
- **Team autonomy** — team A owns service A end‑to‑end (dev + deploy + on‑call).
- **Tech heterogeneity** — ML team uses Python; payments team uses Go.
- **Fault isolation** — a bug in Recommendations doesn't crash Checkout.

### When NOT to use microservices
- **Startup with <5 engineers** — the distributed‑systems tax (networking, tracing, deployment) kills velocity.
- **Domain is unclear** — if you draw the wrong boundaries, you get a *distributed monolith* (worst of both worlds).
- **Team can't do DevOps** — no CI/CD, no observability, no containerization? Don't do microservices.
- **"Because Netflix does it"** — Netflix has 2,000 engineers. You have 4.

> **Rule:** Start monolith → modular monolith → extract services when you *need* to. This is the **monolith‑first** strategy (Martin Fowler).

---

## 2. Decomposition Patterns

How to carve a monolith into services.

### By Business Domain (DDD — Domain‑Driven Design) ⭐
Each service = a **bounded context** from DDD.

```
E-commerce:
  User Service       → registration, profile, auth
  Product Service    → catalog, search, categories
  Order Service      → cart, checkout, order state machine
  Payment Service    → charges, refunds, wallets
  Notification Svc   → email, SMS, push
  Inventory Service  → stock counts, reservations
```

- ✅ Services align with business; each team owns a domain.
- ❌ Requires deep domain understanding upfront.

### By Subdomain
DDD distinguishes: **Core** (competitive advantage), **Supporting** (necessary), **Generic** (buy off the shelf).
- Core → build in‑house, invest.
- Generic → use SaaS (auth → Auth0, email → SendGrid).

### By Verb / Use Case
Split by action, not entity.
```
PlaceOrder Service (handles the full checkout flow)
TrackOrder Service (handles tracking + status updates)
```
- ✅ Clear responsibility.
- ❌ Can get too granular.

### By Volatility
Separate frequently‑changing logic from stable logic.
```
Pricing rules change weekly    → Pricing Service (fast deploys)
Product schema changes yearly  → Product Service (slow, stable)
```

### Decomposition Anti‑pattern: Entity Service
```
❌ UserService, OrderService, ProductService... where each is a thin CRUD wrapper.
   → No business logic, no encapsulation, "distributed monolith with extra hops."
   → Services become anemic; all logic lives in an orchestrator → single point of coupling.
```

---

## 3. Communication Patterns

### Synchronous (Request/Response)

| Style | Transport | When |
|---|---|---|
| REST (JSON over HTTP) | HTTP/1.1+ | Public APIs, CRUD, simple flows |
| gRPC (Protobuf over HTTP/2) | HTTP/2 | Internal service-to-service, low latency, streaming |
| GraphQL | HTTP POST | Multi‑client UIs needing flexible shapes |

**Trade‑offs:**
- ✅ Simple mental model — call and get a response.
- ❌ Temporal coupling — caller waits; if callee is slow/down, caller suffers.
- ❌ Cascading failures — A → B → C → D; D is slow → all slow.

### Asynchronous (Event / Message)

| Style | Broker | When |
|---|---|---|
| **Point‑to‑point (queue)** | SQS, RabbitMQ | Task dispatch, one consumer processes each message |
| **Pub/sub (topic)** | Kafka, SNS+SQS, Redis Streams | Multiple consumers react to same event |
| **Event streaming** | Kafka, Kinesis, Pulsar | Replay, audit log, event sourcing |

**Trade‑offs:**
- ✅ Temporal decoupling — producer doesn't wait.
- ✅ Absorbs bursts (queue buffers).
- ✅ Independent scaling of producers/consumers.
- ❌ Eventual consistency — consumer lags.
- ❌ Harder to debug (no request‑response trace).
- ❌ Ordering guarantees only per partition/queue.

### Choreography vs Orchestration

| | Choreography | Orchestration |
|---|---|---|
| How | Services emit events; others react autonomously | Central orchestrator tells each service what to do |
| Coupling | Very loose | Orchestrator couples to all services |
| Visibility | Hard to see overall flow | Easy to see in orchestrator (state machine) |
| Error handling | Each service handles its own compensations | Orchestrator drives compensations |
| Best for | Simple flows, few steps | Complex multi‑step workflows |
| Example | Order created → Payment listens → Inventory listens | Order Orchestrator: call Payment, then Inventory, then Notify |
| Tools | Kafka + consumers | Temporal, Step Functions, Cadence, Netflix Conductor |

> **Interview answer:** "For simple event‑driven flows I'd choreograph; for multi‑step business processes with compensations, I'd orchestrate with Temporal/Step Functions."

---

## 4. API Gateway Pattern

Single entry point for all clients.

```
Mobile App ─┐
Web App   ──┼──▶ API Gateway ──▶ User Service
Partner API ┘                 ──▶ Order Service
                              ──▶ Product Service
```

### Responsibilities
- **Routing** — path‑based or header‑based to backend services.
- **Auth** — validate JWT / API key before forwarding.
- **Rate limiting** — per client/key.
- **SSL termination** — decrypt HTTPS.
- **Request aggregation** — one client call → N internal calls, combine response.
- **Response transformation** — strip internal fields.
- **Caching** — cache GET responses.
- **Logging / tracing** — inject `X-Request-Id`.
- **Circuit breaking** — fail fast when a backend is down.

### Tools
Kong, NGINX, Envoy, AWS API Gateway, Traefik, Apigee.

### Trade‑offs
- ✅ Simplifies clients; centralizes cross‑cutting concerns.
- ❌ SPOF if not HA'd (run ≥2 instances behind LB).
- ❌ Added latency (one hop).
- ❌ Can become a "god service" — keep it thin (routing + auth + rate limit only).

---

## 5. Backend for Frontend (BFF)

One API gateway per client type.

```
Mobile App  ──▶ Mobile BFF   ──▶ services
Web App     ──▶ Web BFF      ──▶ services
Smart Watch ──▶ Watch BFF    ──▶ services
```

### Why?
Mobile needs **small payloads** (bandwidth), web needs **rich responses**, watch needs **minimal data**. A single gateway can't optimize for all.

### How
Each BFF is owned by the frontend team. It aggregates, transforms, and shapes data specifically for its client.

### Trade‑offs
- ✅ Tailored API per client; no bloated responses.
- ✅ Frontend team controls their gateway.
- ❌ Code duplication across BFFs.
- ❌ More services to maintain.

---

## 6. Service Discovery

Dynamic environments (K8s, cloud) — IPs change. Services need to **find** each other.

### Client‑side discovery
```
Service A ──▶ Service Registry (Consul/Eureka)  ──▶ "Order Service is at 10.0.1.5:8080"
Service A ──▶ 10.0.1.5:8080  (direct call)
```
- Client queries registry, picks an instance, calls directly.
- Client handles load balancing (Ribbon, gRPC built-in).

### Server‑side discovery
```
Service A ──▶ Load Balancer ──▶ Service Registry ──▶ instance
```
- Client calls a fixed LB address; LB resolves via registry.
- Simpler client; LB does the work.

### Kubernetes DNS
```
http://order-service.default.svc.cluster.local:8080
```
- K8s has **built‑in** server‑side discovery: Service object + kube‑proxy + CoreDNS.
- No Consul/Eureka needed in K8s (but you may still want one for cross‑cluster).

### Trade‑offs
- Client‑side: more control, fewer hops; but library per language.
- Server‑side: simpler clients; LB can be a bottleneck.

---

## 7. Service Mesh

Infrastructure layer handling service‑to‑service communication via **sidecar proxies**.

```
┌────────────────────────────┐    ┌────────────────────────────┐
│ Pod A                      │    │ Pod B                      │
│ ┌─────────┐  ┌───────────┐ │    │ ┌───────────┐  ┌─────────┐ │
│ │ App     │←→│ Envoy     │←┼───→│ Envoy     │←→│ App     │ │
│ │ (your   │  │ (sidecar) │ │    │ (sidecar) │  │ (your   │ │
│ │  code)  │  │           │ │    │           │  │  code)  │ │
│ └─────────┘  └───────────┘ │    └───────────┘  └─────────┘ │
└────────────────────────────┘    └────────────────────────────┘
              ▲                              ▲
              └──────── Control Plane (Istio/Linkerd) ────────┘
                        pushes config, collects telemetry
```

### What it gives you (without code changes)
- **mTLS** — encrypted + authenticated traffic between all services.
- **Retries, timeouts, circuit breaking** — in the proxy, not your app.
- **Load balancing** (L7).
- **Distributed tracing** — automatic span injection.
- **Traffic management** — canary (90%→v1, 10%→v2), fault injection, mirroring.
- **Observability** — per‑service latency, error rates, throughput (golden signals).

### Tools
- **Istio** (most features, most complex, Envoy‑based).
- **Linkerd** (simplest, Rust‑based proxy, lighter weight).
- **Consul Connect** (HashiCorp).
- **AWS App Mesh**.

### When NOT to use
- < 10 services → overhead not worth it.
- Team isn't comfortable with K8s yet.
- Sidecar memory/CPU cost matters (small clusters).

---

## 8. Database Patterns

### Database per Service ⭐ (the default)
Each service owns its own data store. No other service touches it directly.

```
Order Service   → order_db (Postgres)
Product Service → product_db (MongoDB)
Analytics       → analytics_db (ClickHouse)
```

- ✅ Loose coupling; independent schema evolution; right DB for the job.
- ❌ Cross‑service queries are hard (no joins!).
- ❌ Distributed transactions needed.

### Shared Database (anti‑pattern for true microservices)
Multiple services share one DB.

- ✅ Joins are easy; ACID across services.
- ❌ Schema changes break multiple services; tight coupling; single bottleneck.
- 🟡 Acceptable temporarily during migration from monolith.

### How to query across services without shared DB?
1. **API Composition** — a query service calls N services, merges in memory. Simple but slow; no complex joins.
2. **CQRS** — maintain a read‑optimized view built from events. Complex but powerful.
3. **Data Mesh / Analytics pipeline** — CDC into a data lake / warehouse; BI queries there.

---

## 9. Saga Pattern

The standard way to do **distributed transactions** across microservices.

### What
A saga = a sequence of **local transactions** in different services. Each step has a **compensating transaction** for rollback.

### Choreography Saga

```
OrderCreated event
  → Payment Service listens → charge → PaymentSucceeded
    → Inventory Service listens → reserve → InventoryReserved
      → Notification Service listens → send email

If Inventory fails:
  → InventoryFailed event
    → Payment Service listens → refund (compensation)
    → Order Service listens → cancel order (compensation)
```

- ✅ Loose coupling; no orchestrator.
- ❌ Hard to see the full flow; hard to add new steps; "event spaghetti."

### Orchestration Saga ⭐

```
Order Saga Orchestrator:
  Step 1: call Payment.charge()     → if fail → abort
  Step 2: call Inventory.reserve()  → if fail → Payment.refund()
  Step 3: call Notification.send()  → if fail → Inventory.release(), Payment.refund()
  → all succeed → mark order CONFIRMED
```

- ✅ Clear, visible, debuggable workflow.
- ✅ Easy to add steps, retries, timeouts per step.
- ❌ Orchestrator is a single point of logic.

### Tools for orchestration
- **Temporal** (most popular, durable execution, language SDKs).
- **AWS Step Functions** (managed, state machine DSL).
- **Netflix Conductor** (open source, JSON workflows).
- **Cadence** (predecessor of Temporal).

### Saga guarantees
- ❌ NOT ACID — no isolation between steps.
- ✅ Eventually consistent: either all complete or all compensate.
- **Semantic locks**: during a saga, mark the order as `PENDING` so other operations know it's in‑flight.

---

## 10. CQRS Pattern

**Command Query Responsibility Segregation** — separate the write model from the read model.

```
        ┌──── Command (Write) ────┐
Client ─┤                         ├──▶ Write DB (normalized, ACID)
        │                         │
        └──── Query (Read) ───────┴──▶ Read DB (denormalized, fast)
                                            ▲
                                            │ events
                                        Write DB
```

### When to use
- Read and write patterns are **very different** (e.g., writes = Postgres ACID, reads = Elasticsearch full‑text).
- Read load is 100× write load → scale read DB independently.
- Complex queries that would require expensive joins → pre‑materialize into read views.

### When NOT to use
- Simple CRUD with uniform read/write patterns → overkill.
- Small scale → a read replica of the same DB is simpler.

### Implementation
1. Write side: receives commands (create order, update status), writes to Postgres.
2. On write: emit event to Kafka.
3. Read side: consumer builds/updates a denormalized view in Elasticsearch / Redis / DynamoDB.
4. Queries hit the read store only.

### Trade‑offs
- ✅ Optimized reads; independent scaling.
- ❌ Eventual consistency between write and read (lag).
- ❌ Two data stores to maintain.

---

## 11. Event Sourcing

Store **events** (facts that happened) instead of mutable state.

```
Traditional:  accounts table → { id: 1, balance: 950 }
Event Sourced: events table →
  { type: AccountOpened, balance: 1000 }
  { type: MoneyDebited,  amount: 50 }
  → current state = replay events = 950
```

### Why
- **Complete audit log** — you know exactly what happened and when.
- **Time travel** — rebuild state at any point.
- **Replay** — reprocess events to fix bugs, build new projections.
- **Natural fit with CQRS** — events feed the read model.

### Snapshots
Replaying 10M events on every read is impractical. **Snapshots** = checkpoint of state at event N; replay from N+1.

### When NOT to use
- Simple CRUD with no audit requirement → massive overhead.
- Schema evolution of events is painful (must handle old event formats forever).

---

## 12. Transactional Outbox Pattern

Solves the **dual‑write problem** (write to DB + publish to Kafka — what if crash between?).

```
BEGIN TRANSACTION;
  INSERT INTO orders (id, ...) VALUES (...);
  INSERT INTO outbox (id, event_type, payload) VALUES (...);   -- same tx!
COMMIT;

Outbox Publisher (separate process):
  SELECT * FROM outbox WHERE published = false ORDER BY id LIMIT 100;
  → publish each to Kafka
  → mark published = true (or delete row)
```

### Alternatives
- **CDC (Change Data Capture)** — Debezium reads DB WAL → publishes to Kafka. No outbox table needed.
- **Listen/Notify (Postgres)** — lighter weight for small scale.

### Trade‑offs
- ✅ Guaranteed consistency: if DB commit fails, no event; if it succeeds, event will eventually publish.
- ❌ Additional table + polling/CDC process.
- ❌ At‑least‑once delivery (consumers must be idempotent).

---

## 13. Strangler Fig Pattern

Incrementally migrate from monolith to microservices.

```
Phase 1:  All traffic → Monolith
Phase 2:  /orders → New Order Service (via proxy)
          /everything-else → Monolith
Phase 3:  /orders, /payments → New Services
          /rest → Monolith
Phase N:  Monolith is empty → decommission
```

### How
- Put a **facade/proxy** (API Gateway, NGINX) in front of the monolith.
- Route specific endpoints to new services.
- Gradually migrate, one domain at a time.
- Old code stays alive until the new service is proven.

### Why it works
- Zero big‑bang rewrite.
- Each step is low‑risk and reversible.
- The monolith keeps running throughout.

### Named after the Strangler Fig tree, which grows around a host tree and eventually replaces it.

---

## 14. API Versioning

APIs evolve. Clients can't all update at once.

### Strategies

| Strategy | Example | Pros | Cons |
|---|---|---|---|
| **URL path** | `/v1/orders`, `/v2/orders` | Clear, easy to route | URL bloat |
| **Header** | `Accept: application/vnd.api+json; version=2` | Clean URLs | Harder to test with curl |
| **Query param** | `/orders?version=2` | Easy | Unconventional |
| **No versioning** (additive only) | Never remove/rename fields; only add | Simplest | Can't make breaking changes |

### Best practice
- **Default:** additive changes (new fields, new endpoints) — no version bump.
- **Breaking change?** New URL path version (`/v2/`) + deprecation notice on `/v1/` with sunset date.
- **Internal services:** gRPC with Protobuf — strong backward compat rules (never reuse field numbers, use `reserved`).

---

## 15. Circuit Breaker Pattern

Prevent cascading failures when a downstream service is unhealthy.

```
States:
  CLOSED  → normal; track failure rate
  OPEN    → short‑circuit; return error immediately (don't call downstream)
  HALF-OPEN → let a few test requests through; if OK → CLOSED, if fail → OPEN

Thresholds:
  Open when:  failure rate > 50% in last 60s
  Half‑open after: 30s cooldown
  Close when: 3 consecutive successes in half‑open
```

### Tools
- **Resilience4j** (Java).
- **Polly** (.NET).
- **gobreaker** (Go).
- **Envoy/Istio** (sidecar‑level, no code).

### Trade‑off
- ✅ Saves thread pool from stalling on a dead service.
- ❌ Legit requests fail immediately during OPEN state → use fallback (cached response, default value, degraded experience).

---

## 16. Bulkhead Pattern

Isolate components so a failure in one doesn't sink the whole ship.

```
❌ Without bulkhead:
  One shared thread pool (100 threads).
  Service C is slow → 90 threads stuck waiting → Service A and B also starved.

✅ With bulkhead:
  Pool for A: 40 threads
  Pool for B: 40 threads
  Pool for C: 20 threads
  C is slow → only C's pool exhausted → A and B unaffected.
```

### Implementation
- Separate **thread pools** per downstream.
- Separate **connection pools** per dependency.
- In K8s: separate **pods/node pools** per workload class.
- Envoy/Istio: per‑destination connection limits.

---

## 17. Retry + Backoff + Jitter

```
Retry 1: wait   1s + random(0, 500ms)
Retry 2: wait   2s + random(0, 500ms)
Retry 3: wait   4s + random(0, 500ms)
Retry 4: wait   8s + random(0, 500ms)
Max 4 retries. Give up → DLQ or error to user.
```

### Rules
1. **Only retry idempotent operations** (or operations with idempotency keys).
2. **Only retry retryable errors** (5xx, timeout, 429). Never retry 400/401/403/404.
3. **Always add jitter** — without it, all callers retry at the same instant → thundering herd.
4. **Cap total retry time** — don't retry for 10 minutes on a user‑facing request.
5. **Use circuit breaker together** — if retries keep failing, stop trying.

---

## 18. Timeout Pattern

**Every outgoing call must have a timeout.** Without it, a slow downstream holds your threads forever.

```
Connection timeout:  2s   (time to establish TCP connection)
Read timeout:        5s   (time to get response after connected)
Overall deadline:   10s   (total end-to-end for the user request)
```

### Deadline propagation (gRPC style)
If you have 10s total, and step 1 took 3s, pass 7s as the deadline to step 2 — don't give step 2 a full 10s.

---

## 19. Sidecar Pattern

Deploy a helper process alongside your main app in the same pod/VM.

```
┌── Pod ──────────────────────┐
│  ┌─────────┐  ┌───────────┐ │
│  │ App     │  │ Sidecar   │ │
│  │ (Go)    │←→│ (Envoy)   │ │
│  └─────────┘  └───────────┘ │
└─────────────────────────────┘
```

### Use cases
- **Service mesh proxy** (Envoy) — mTLS, retries, tracing.
- **Log shipper** (Fluentd/Fluent Bit) — tail log files, ship to Loki.
- **Config agent** (Vault agent) — inject secrets.
- **Monitoring agent** (Datadog agent).

### Trade‑offs
- ✅ Separation of concerns; polyglot (sidecar works with any language).
- ❌ Resource overhead (CPU/mem per pod).
- ❌ Lifecycle coupling — sidecar must start before app; shutdown order matters.

---

## 20. Ambassador Pattern

A variant of sidecar that acts as an **outbound proxy** for your app.

```
App → Ambassador (sidecar) → External Service (database, 3rd party API)
```

The ambassador handles: **connection pooling, retries, circuit breaking, TLS, protocol translation**.

Your app thinks it's talking to localhost; the ambassador handles all the complexity.

---

## 21. Anti‑Corruption Layer

When integrating with a legacy system or a third‑party with a bad API, put a **translation layer** between your clean domain and their mess.

```
Your Order Service ──▶ ACL (adapter/translator) ──▶ Legacy ERP (SOAP/XML/weird schema)
```

- Translates models both ways.
- Isolates your clean domain from external pollution.
- If the legacy changes, only the ACL changes — your services are untouched.

---

## 22. Idempotent Consumer

Messages are delivered **at least once**. Your consumer must handle duplicates.

### Strategies
1. **Idempotency key table**: `INSERT INTO processed_events (event_id) VALUES (?) ON CONFLICT DO NOTHING`. If conflict → skip.
2. **Natural idempotency**: `UPDATE balance SET amount = 500` (absolute) is idempotent. `UPDATE balance SET amount = amount - 50` (relative) is NOT.
3. **Dedup in Redis**: `SETNX event:{id} 1 EX 86400`.
4. **Database unique constraint**: use the event/message ID as a unique key on the result table.

---

## 23. Competing Consumers

Multiple consumers read from the same queue; each message is processed by **exactly one** consumer.

```
Queue: [msg1, msg2, msg3, msg4, msg5]
  Consumer A picks msg1
  Consumer B picks msg2
  Consumer A picks msg3
  ...
```

- ✅ Horizontal scaling of processing.
- ❌ **No ordering guarantee** across consumers (msg2 may finish before msg1).
- To preserve order: use **partitioned queues** (Kafka) and assign partitions to consumers.

---

## 24. Priority Queue

Not all messages are equal. OTPs > marketing emails.

```
High priority queue   ← OTP, payment confirmation
Medium priority queue ← order updates
Low priority queue    ← marketing, analytics
```

- Workers check high queue first, then medium, then low.
- Or: separate worker pools per priority.
- ❌ Starvation risk on low — implement minimum throughput or weighted fair queuing.

---

## 25. Inbox / Outbox for Exactly‑Once Semantics

### Outbox (producer side)
Write event + business data in same DB transaction. Publisher reads outbox → publishes to broker.

### Inbox (consumer side)
Consumer writes incoming event_id to an `inbox` table in the **same transaction** as processing. On duplicate → already in inbox → skip.

```
BEGIN;
  INSERT INTO inbox (event_id) VALUES ('e_123') ON CONFLICT DO NOTHING;
  -- if inserted (not duplicate):
  UPDATE accounts SET balance = balance + 100 WHERE id = 'u_1';
COMMIT;
```

**Outbox + Inbox = exactly‑once end‑to‑end** (even though the broker is at‑least‑once).

---

## 26. Distributed Caching Patterns

### Cache‑Aside (Lazy Load)
App checks cache → miss → query DB → populate cache.

### Write‑Through
App writes to cache → cache writes to DB (synchronous).

### Write‑Behind (Write‑Back)
App writes to cache → cache asynchronously flushes to DB. ❌ Data loss risk.

### Read‑Through
Cache itself loads from DB on miss (app doesn't talk to DB directly).

### Local + Remote Cache (L1/L2)
- L1: in‑process (Caffeine, Guava) — µs reads, per‑instance, small.
- L2: Redis / Memcached — ms reads, shared, large.
- Check L1 → miss → check L2 → miss → DB.
- ❌ L1 invalidation is hard (use short TTL + pub/sub invalidation).

### Cache Stampede solutions
1. **Mutex lock** — first requester locks, others wait.
2. **Probabilistic early refresh** — refresh a bit before TTL.
3. **Background refresh** — worker refreshes before expiry.

---

## 27. Health Check & Watchdog

### Liveness probe (K8s)
"Is the process alive?" — if NO, K8s **restarts** the pod.

### Readiness probe (K8s)
"Can it serve traffic?" — if NO, K8s removes it from the Service (no traffic routed).

### Startup probe (K8s)
"Has it finished booting?" — gives slow‑starting apps time before liveness kicks in.

### Deep health check
Check downstream dependencies (DB, Redis, external APIs). Expose at `/health/ready`.
- ❌ Don't include slow dependencies in liveness (a slow DB shouldn't restart your pod — that's readiness).

---

## 28. Log Aggregation & Correlation ID

### Problem
A user request touches 5 services. How do you correlate logs?

### Solution
Generate a **correlation ID** (UUID) at the gateway → propagate via header (`X-Request-Id`) → every service logs it.

```json
{"ts": "...", "service": "order", "request_id": "abc-123", "msg": "order created"}
{"ts": "...", "service": "payment", "request_id": "abc-123", "msg": "charge succeeded"}
{"ts": "...", "service": "notification", "request_id": "abc-123", "msg": "email sent"}
```

Search by `request_id = abc-123` → full picture.

### Stack
Structured logs (JSON) → Fluent Bit (collect) → Loki / Elasticsearch (store) → Grafana / Kibana (query).

---

## 29. Distributed Tracing

Like correlation IDs but with **timing, parent‑child spans, and visualization**.

```
Trace: abc-123
  Span: API Gateway    [0ms ─────── 120ms]
    Span: Order Service  [5ms ──── 100ms]
      Span: DB Query       [10ms ── 30ms]
      Span: Payment Service [35ms ── 90ms]
        Span: Stripe API      [40ms ── 85ms]
```

### Standard
**OpenTelemetry** — vendor‑neutral; collects traces + metrics + logs. Single SDK.

### Tools
Jaeger, Tempo (Grafana), Zipkin, AWS X‑Ray, Datadog APM.

### Auto‑instrumentation
Libraries for Go, Java, Python, Node inject spans automatically for HTTP/gRPC/DB calls.

---

## 30. Configuration Externalization

Don't bake config into the image.

```
❌  config.json bundled in Docker image → rebuild to change
✅  Config from:
    - Environment variables (12-factor app)
    - ConfigMaps / Secrets (K8s)
    - Central config service (Consul KV, Spring Cloud Config, AWS Parameter Store)
    - Feature flag service (LaunchDarkly, Unleash)
```

### Hot reload
Some configs should apply **without restart** (feature flags, rate limits). Use:
- Watch on ConfigMap (K8s) with sidecar reloader.
- Polling config service every 30s.
- Pub/sub notification of config change.

---

## 31. Deployment Patterns

| Strategy | How | Risk | Rollback speed |
|---|---|---|---|
| **Recreate** | Kill v1, start v2 | Downtime | Re‑deploy |
| **Rolling** | Replace pods batch‑by‑batch | Low; mixed versions briefly | Roll back pods |
| **Blue/Green** | v1 (blue) + v2 (green) parallel; flip LB | Low; 2× resources | Flip LB back (seconds) |
| **Canary** | 1% → 10% → 50% → 100% | Lowest | Reduce to 0% |
| **Shadow (dark launch)** | Mirror prod traffic to v2; v2 response discarded | Zero user impact | N/A |
| **A/B testing** | Route segments (by user/region) to different versions | Low | Remove segment |

**Canary is the modern default** for critical services. Combine with automated metric checks (error rate, latency) → auto‑promote or auto‑rollback.

---

## 32. Testing Patterns

### Test Pyramid
```
         /  E2E  \        Few, slow, expensive
        / Integration \    Medium
       /    Unit        \  Many, fast, cheap
```

### Contract Testing (Pact, Spring Cloud Contract)
- Producer and consumer agree on an API contract (request/response shapes).
- Contract is tested independently on both sides.
- Catches breaking changes **before** deployment.
- ✅ Faster than E2E; catches integration issues.

### Consumer‑Driven Contract
Consumer writes the contract (what they need). Producer must satisfy it.

### Integration Testing
- Use **Testcontainers** to spin up real Postgres/Kafka/Redis in Docker during tests.
- Much more reliable than mocking.

### Chaos Testing
Kill pods, add latency, drop packets in staging → verify graceful degradation (see Chaos Engineering in System Design concepts doc).

---

## 33. Anti‑Patterns to Avoid

| Anti‑pattern | What it is | Fix |
|---|---|---|
| **Distributed monolith** | Services are tightly coupled — must deploy together, share DB, synchronous chains | Real domain boundaries, DB per service, async communication |
| **Chatty services** | 20 HTTP calls to render one page | BFF, API composition, denormalization, gRPC batching |
| **Shared library coupling** | Every service imports `common-lib v3.2.1` → one change breaks all | Keep shared libs thin (just DTOs/interfaces); version independently |
| **Entity services** | CRUD wrappers with no business logic (UserService, OrderService) | Services own a **capability** not an entity |
| **Big bang migration** | Rewrite entire monolith at once | Strangler Fig pattern |
| **Golden hammer** | Use Kafka/K8s/microservices for everything | Right tool for the job |
| **Missing observability** | No tracing, no structured logs, no correlation IDs | Invest before you split |
| **Synchronous chains** | A → B → C → D → E; latency = sum, reliability = product | Async where possible; circuit breakers; timeouts |

---

## 34. Interview Questions

### Foundational
1. **What are microservices? How do they differ from a monolith?**
2. **When would you NOT use microservices?** (Small team, unclear domain, no DevOps maturity.)
3. **How do you decompose a monolith into microservices?** (DDD bounded contexts, strangler fig.)
4. **What is a distributed monolith?** (Microservices done wrong — coupled, must co‑deploy.)

### Communication
5. **Sync vs async communication — when which?** (Sync = need immediate answer; async = decouple, absorb bursts.)
6. **Choreography vs orchestration?** (Simple = choreograph; complex multi‑step = orchestrate.)
7. **What is an API Gateway? What does it do?** (Routing, auth, rate limit, SSL, tracing.)
8. **What is BFF?** (Gateway per client type.)

### Data
9. **Database per service — how do you query across services?** (API composition, CQRS, data pipeline.)
10. **What is the Saga pattern? Choreography vs orchestration?**
11. **What is the dual‑write problem? How do you solve it?** (Outbox pattern, CDC.)
12. **CQRS — when to use, when to avoid?**
13. **Event sourcing — pros, cons, when?**

### Resilience
14. **What is a circuit breaker? States?** (Closed, Open, Half‑Open.)
15. **How do you handle retries safely?** (Idempotency keys, exponential backoff + jitter, only retryable errors.)
16. **What is the bulkhead pattern?** (Isolate resource pools per dependency.)
17. **How do you handle a downstream service being slow?** (Timeout → circuit breaker → fallback → degrade.)
18. **How do you prevent cascading failures?** (Timeout + circuit breaker + bulkhead + async decoupling.)

### Operational
19. **How do you trace a request across 10 services?** (Correlation ID + distributed tracing with OpenTelemetry.)
20. **How do you do canary deployments?** (Route X% to new version, monitor, ramp.)
21. **How do you manage config across services?** (Externalize: env vars, ConfigMaps, Consul, feature flags.)
22. **How do you test microservices?** (Unit, contract (Pact), integration (Testcontainers), E2E, chaos.)
23. **How do you version APIs?** (Additive by default; URL versioning for breaking changes.)

### Scenario
24. **Design a migration from a monolith to microservices for an e‑commerce app.** (Strangler fig; start with the domain that changes most; DB per service; outbox for events.)
25. **You deploy a new version of Payment Service and errors spike. What do you do?** (Rollback canary to 0%; check logs/traces/dashboards; identify root cause; fix; re‑canary.)

---

## 35. Pattern Decision Matrix

```
Need to ...                             → Use
─────────────────────────────────────────────────────────────────
Break monolith incrementally            → Strangler Fig
Manage distributed transactions         → Saga (choreography or orchestration)
Separate read/write scaling             → CQRS
Full audit trail / time travel          → Event Sourcing
Publish events reliably from DB         → Transactional Outbox / CDC
Prevent cascading failures              → Circuit Breaker + Bulkhead + Timeout
Retry safely                            → Idempotency key + Backoff + Jitter
Handle duplicate messages               → Idempotent Consumer (inbox table / dedup)
Aggregate APIs for clients              → API Gateway / BFF
Encrypt service-to-service traffic      → Service Mesh (mTLS)
Add retries/tracing without code        → Service Mesh / Sidecar
Integrate with legacy/bad APIs          → Anti-Corruption Layer
Scale consumers horizontally            → Competing Consumers on partitioned queue
Deploy safely                           → Canary + Feature Flags + Automated rollback
Correlate logs across services          → Correlation ID + Structured logging
Understand request flow + latency       → Distributed Tracing (OpenTelemetry)
```

---

*The right pattern depends on the constraint. Always explain the trade‑off, not just the pattern name.*
