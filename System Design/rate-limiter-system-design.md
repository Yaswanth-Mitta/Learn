# Rate Limiter — System Design (Interview Conversation Style)

> **Why this problem matters for a 1–2 year backend engineer:** Rate limiting shows up in *every* real backend — API gateways, login endpoints, payment APIs, third‑party integrations. Interviewers love it because in 45 minutes they can test: data structures, distributed systems, Redis, trade‑offs, and edge cases. Expect this at companies like Stripe, Razorpay, Atlassian, Uber, Cloudflare, Amazon (L4/L5), and most fintechs.

This doc is written as a **simulated interview transcript** between **You (candidate)** and **I (interviewer)**, with side notes explaining *why* you say what you say.

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Clarifying Questions (Don't Skip!)](#2-clarifying-questions)
3. [Requirements](#3-requirements)
4. [Capacity Estimation](#4-capacity-estimation)
5. [API Design](#5-api-design)
6. [The 5 Rate‑Limiting Algorithms — Picking One](#6-the-5-ratelimiting-algorithms--picking-one)
7. [High‑Level Architecture](#7-highlevel-architecture)
8. [Where to Run the Limiter — 4 Options](#8-where-to-run-the-limiter)
9. [Distributed Rate Limiting — The Hard Part](#9-distributed-rate-limiting)
10. [Storage Choice — Why Redis, Not MySQL/Memcached/DynamoDB](#10-storage-choice)
11. [Handling Failures](#11-handling-failures)
12. [Returning the Right Response (HTTP 429)](#12-returning-the-right-response)
13. [Common Follow‑up Questions](#13-common-followup-questions)
14. [The Interviewer's Hidden Scorecard](#14-the-interviewers-hidden-scorecard)

---

## 1. Problem Statement

> **I (interviewer):** "Design a rate limiter for our public API. Walk me through it."

> **You:** "Great. Before I start drawing boxes, can I ask a few questions to make sure I solve the right problem?"

**🟢 Why:** Jumping straight to a diagram is the #1 reason juniors fail this round. Two minutes of clarifying questions signals seniority.

---

## 2. Clarifying Questions

| Question you ask | Why you ask it |
|------------------|----------------|
| Is this for a single service or a multi‑service platform (API gateway)? | Determines where it lives. |
| What's the dimension — per user, per IP, per API key, per endpoint, or combinations? | Drives the key design. |
| What rules? Fixed (100 req/min) or tiered (free=10/min, paid=1000/min)? | Drives the config schema. |
| Strict (must never exceed) or best‑effort (small overshoot OK)? | Drives algorithm + sync strategy. |
| Approximate scale — RPS, # of clients? | Drives storage + sharding. |
| Single region or multi‑region? | Drives distributed‑state design. |
| What should happen on limit hit — block, queue, or degrade? | Drives the response contract. |

> **I:** "Multi‑tenant SaaS, per API key, tiered plans, must be reasonably strict, ~50K RPS globally, 3 regions, return 429 on block."

---

## 3. Requirements

**Functional**
- Limit requests per API key per time window.
- Support multiple tiers (free / pro / enterprise).
- Support per‑endpoint overrides (e.g., `/login` stricter than `/search`).
- Return standard `HTTP 429` with `Retry-After` and `X-RateLimit-*` headers.

**Non‑functional**
- p99 added latency **< 5 ms** (limiter itself).
- Availability **≥ 99.99%** — limiter must never bring down the API.
- Accuracy: tolerate ≤ 1% overshoot at burst boundaries (acceptable trade‑off for performance).
- Horizontally scalable.

---

## 4. Capacity Estimation

```
Global RPS: 50,000
Per limiter call: 1 read + 1 write to counter store
=> 100,000 ops/sec on the counter store

Active API keys: assume 1M
Counter size per key: ~80 bytes (key + counter + TTL metadata)
=> 1M × 80B = 80 MB hot working set — easily fits in Redis.

If we kept 30 days of history per key (we won't — TTLs handle it):
1M × 30 × 80B = 2.4 GB. Still small. Validates Redis choice.
```

---

## 5. API Design

The limiter itself isn't user‑facing. It's a library/middleware. But the *config* API is:

```http
PUT /v1/limits
{
  "apiKey": "ak_live_abc",
  "tier": "pro",
  "rules": [
    { "endpoint": "*",        "limit": 1000, "windowSec": 60 },
    { "endpoint": "/login",   "limit": 5,    "windowSec": 60 }
  ]
}
```

Response headers on **every** rate‑limited call (very important — interviewers check this):

```
X-RateLimit-Limit:     1000
X-RateLimit-Remaining: 873
X-RateLimit-Reset:     1717245600    # epoch seconds
Retry-After:           23            # only when 429
```

---

## 6. The 5 Rate‑Limiting Algorithms — Picking One

> **I:** "Which algorithm would you use?"

> **You:** "Let me walk through the five common ones, then justify."

### 6.1 Fixed Window Counter

- Bucket = `floor(now / window)`. Increment counter; block above limit.

| Pros | Cons |
|------|------|
| Trivial: 1 INCR in Redis | **Burst at window edges** — 100 reqs at 12:00:59 + 100 at 12:01:00 = 200 in 1 second. |
| O(1) memory per key | Not smooth. |

**Verdict:** Fine for non‑critical use. ❌ Not for `/login` or payments.

### 6.2 Sliding Window Log

- Store timestamp of every request in a sorted set. Count entries in last N seconds.

| Pros | Cons |
|------|------|
| Perfectly accurate | **Memory grows with traffic** — 1000 req/min/key × 1M keys = huge |
| | Slower (ZRANGE + ZREMRANGEBYSCORE per call) |

**Verdict:** Most accurate, but ❌ too expensive at scale.

### 6.3 Sliding Window Counter (Approximate) ⭐

- Combine current + previous fixed window, weighted by overlap.
- Formula: `count = curWindow + prevWindow * ((windowSize - elapsed) / windowSize)`

| Pros | Cons |
|------|------|
| O(1) memory | ~1% error (fine for most APIs) |
| Smooths burst at boundary | |
| 2 INCRs + 1 small calc | |

**Verdict:** ✅ **This is what we'll use by default.** It's what Cloudflare uses.

### 6.4 Token Bucket

- Bucket holds N tokens; refilled at R tokens/sec. Each request takes 1 token; empty bucket = block.

| Pros | Cons |
|------|------|
| **Allows controlled bursts** (great for human UX) | State: tokens + last‑refill timestamp per key |
| Simple to implement | Need atomic update (Lua script in Redis) |

**Verdict:** ✅ Best for user‑facing APIs where small bursts are fine (e.g., typing in search). Use for non‑critical endpoints.

### 6.5 Leaky Bucket (Queue)

- Requests enter a FIFO queue; processed at constant rate; queue full = reject.

| Pros | Cons |
|------|------|
| Smooth output rate (good for downstream protection) | Adds latency (requests wait) |
| | Stateful queue per key |

**Verdict:** ✅ Use when *downstream* needs protection (e.g., wrapping a slow third‑party API). ❌ Not great for user‑facing limits.

### My Final Pick

> **You:** "I'd default to **Sliding Window Counter** for accuracy + O(1) memory at our scale, and use **Token Bucket** for endpoints where allowing small bursts improves UX (e.g., search auto‑complete). I'd avoid Sliding Window Log due to memory cost at 1M keys, and Fixed Window because boundary bursts can break `/login`."

**🟢 Why this answer wins:** You showed all five, then *justified* the pick against the requirements you gathered in §3.

---

## 7. High‑Level Architecture

```
                ┌──────────────────────────────┐
   Client ──▶  │   API Gateway / Load Balancer│
                │  ┌────────────────────────┐  │
                │  │ Rate Limiter Middleware│──┼──▶ Redis Cluster (counters)
                │  └─────────┬──────────────┘  │       │
                │            │ allowed         │       │
                │            ▼                 │       │
                │   Backend Service            │       │
                └──────────────────────────────┘       │
                                                       ▼
                                            Config Service (rules DB)
                                                       │
                                                       ▼
                                                  Postgres
```

**Flow per request:**
1. Request hits gateway.
2. Middleware extracts API key + endpoint.
3. Looks up rule (cached locally with 60s TTL — config rarely changes).
4. Executes algorithm atomically in Redis (Lua script).
5. Reads result → allow & forward, **or** reject 429.

---

## 8. Where to Run the Limiter

> **I:** "Why middleware? Why not somewhere else?"

| Option | Pros | Cons | Verdict |
|--------|------|------|---------|
| **Client‑side** | Zero server load | Anyone can bypass; useless for security | ❌ Never alone |
| **In each service** | Simple | Duplicated logic; no global view | ❌ Doesn't scale across services |
| **At API Gateway / Sidecar** | Centralized, language‑agnostic, single config | One more hop | ✅ **Best** |
| **In CDN (e.g., Cloudflare)** | Stops attacks at edge | Limited customizability | ✅ Combine with gateway |

**Layered defense (real production):** CDN (DDoS) → Gateway (per‑API‑key limit) → Service (per‑endpoint logical limit).

---

## 9. Distributed Rate Limiting

> **I:** "You have 50 gateway instances behind a load balancer. How do they share the counter?"

This is **the** question that separates juniors from mid‑level.

### Option A — Local in‑memory counter per instance

Each gateway keeps its own count.

- ❌ Total allowed = limit × N instances → 50× overshoot.
- ✅ Zero latency.
- 🟡 Acceptable only if you divide the limit by N (works poorly with autoscaling).

### Option B — Central Redis (the standard answer)

All gateways INCR a shared Redis key.

- ✅ Globally accurate.
- ❌ +1–3 ms per request, single point of failure.
- ✅ Mitigate with **Redis Cluster** (sharded by key) and **local fallback** if Redis is down.

**Use a Lua script** to make the read‑modify‑write atomic:

```lua
-- KEYS[1] = "rl:apiKey:endpoint:window"
-- ARGV[1] = limit, ARGV[2] = ttl
local current = redis.call("INCR", KEYS[1])
if current == 1 then
  redis.call("EXPIRE", KEYS[1], ARGV[2])
end
if current > tonumber(ARGV[1]) then
  return {0, current}   -- blocked
end
return {1, current}      -- allowed
```

🟢 **Why Lua, not pipeline:** Lua runs atomically inside Redis — no race between INCR and EXPIRE/check.

### Option C — Local counter + async sync (Cloudflare‑style)

Each node tracks local count; pushes deltas to Redis every 100ms.

- ✅ Sub‑millisecond p99.
- ✅ Survives Redis blips.
- ❌ Small overshoot during the sync interval.

> **You:** "For 50K RPS and ≤1% accuracy tolerance, I'd start with **Option B (central Redis + Lua)** because it's simpler to operate, and only move to Option C if profiling shows the Redis hop hurts p99."

🟢 **Why this wins:** Picks the simpler solution that meets the SLA; mentions when to upgrade.

---

## 10. Storage Choice — Why Redis?

> **I:** "Why Redis? Why not MySQL?"

| Store | Pros | Cons | Verdict |
|-------|------|------|---------|
| **Redis** | In‑memory, ~100µs ops, atomic INCR, native TTL, Lua scripts, cluster mode | Volatile (but we don't need durability for counters!) | ✅ **Pick** |
| MySQL/Postgres | Durable, transactional | Disk I/O per request → 10–50ms; row locks → contention hell | ❌ Way too slow |
| Memcached | Fast | No atomic INCR with TTL in one op; no Lua | ❌ Loses to Redis |
| DynamoDB | Managed, scalable | ~5–10ms per call, costlier, conditional writes are clunky | 🟡 Only if already on AWS and can't run Redis |
| In‑process map | Fastest | Not shared across nodes (Option A problem) | ❌ Unless local‑sync hybrid |

> **You:** "Redis. Counters don't need durability — if Redis loses a counter, the worst case is a 1‑minute window resets early. That's an acceptable failure mode, and we get 100×+ throughput vs. an RDBMS."

---

## 11. Handling Failures

> **I:** "What if Redis is down?"

Two philosophies — **state your choice explicitly**:

| Strategy | Behavior on Redis outage | When to choose |
|----------|--------------------------|----------------|
| **Fail‑open** | Allow all traffic | Public APIs where availability > strict limit |
| **Fail‑closed** | Block all traffic | Sensitive endpoints (e.g., `/login`, `/payments`) |
| **Fail‑soft (hybrid)** | Switch to local in‑memory limits w/ degraded accuracy | ✅ Best — combines both |

> **You:** "Default fail‑open for the platform with local in‑memory fallback per node, but **fail‑closed for `/login` and `/payments`** because the business cost of an overshoot there (brute‑force, fraud) exceeds the cost of brief unavailability."

Also discuss:
- **Redis replication:** primary + replica per shard.
- **Circuit breaker** around Redis calls so timeouts don't pile up.
- **Bulk‑head:** rate‑limit middleware has its own thread pool — can't starve request handlers.

---

## 12. Returning the Right Response

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 30
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1717245660

{
  "error": "rate_limit_exceeded",
  "message": "You have exceeded 1000 requests/minute.",
  "retryAfterSec": 30,
  "docs": "https://api.example.com/docs/rate-limits"
}
```

🟢 **Why this matters:** Many candidates forget headers. Stripe, GitHub, Twilio all follow this exact pattern — citing it scores points.

---

## 13. Common Follow‑up Questions

**Q: How do you prevent a single client from DDoSing you with new API keys?**
A: Layer with IP‑based limits + WAF + CAPTCHA on signup. Rate limits alone don't stop DDoS — that's the CDN's job.

**Q: A whale customer needs 10× the limit — how?**
A: Tier override stored per API key in the config DB; cached locally; hot‑reload via pub/sub on change.

**Q: How do you test this?**
A: (1) Unit‑test the algorithm with a fake clock. (2) Load test with k6/Locust ramping to 2× limit, assert ≤1% over. (3) Chaos test: kill Redis, verify fail‑soft.

**Q: Multi‑region. Same key, two regions, do they share?**
A: Three options:
   - **Region‑local limits** (simple, customer may get 2× allowance) — fine for most.
   - **Active‑active CRDT counter** (complex).
   - **Single global Redis** in one region (added latency).
   I'd start region‑local; revisit if customers abuse it.

**Q: Cost?**
A: 1 Redis Cluster (3 shards × 2 replicas, cache.r6g.large) ≈ $700/mo on AWS — negligible vs. the cost of an unprotected outage.

---

## 14. The Interviewer's Hidden Scorecard

| Criterion | What they look for |
|-----------|--------------------|
| Clarification | Did you ask before designing? |
| Trade‑offs | Did you compare ≥ 2 options for the algorithm AND storage? |
| Distributed thinking | Did you address the multi‑node counter problem? |
| Failure handling | Fail‑open vs. fail‑closed conversation. |
| Operational maturity | Headers, metrics, alerts, cost. |
| Communication | Did you narrate, or just dump? |

**Mental script during the interview:**
> *"Here's what I'd do, here's why, here's what I'd do differently at 10× scale, and here's the trade‑off I'm accepting."*

If you can run that loop 4–5 times in 45 minutes, you've passed.
