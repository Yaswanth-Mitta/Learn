# URL Shortener — Complete System Design
### High-Level Design (HLD) + Low-Level Design (LLD)

> **Problem Statement:** Design a URL shortening service like bit.ly or TinyURL. Users paste a long URL, receive a short URL (e.g., `short.ly/abc123`). When someone visits the short URL, they are redirected to the original long URL.

---

## Table of Contents

1. [Step 1 — Requirements Clarification](#1-step-1--requirements-clarification)
2. [Step 2 — Capacity Estimation](#2-step-2--capacity-estimation)
3. [Step 3 — Core API Design](#3-step-3--core-api-design)
4. [HIGH-LEVEL DESIGN (HLD)](#high-level-design-hld)
   - [4.1 Components Overview](#41-components-overview)
   - [4.2 Write Path (Create Short URL)](#42-write-path-create-short-url)
   - [4.3 Read Path (Redirect)](#43-read-path-redirect)
5. [LOW-LEVEL DESIGN (LLD)](#low-level-design-lld)
   - [5.1 Short Code Generation Algorithm](#51-short-code-generation-algorithm)
   - [5.2 Database Schema](#52-database-schema)
   - [5.3 Caching Layer Design](#53-caching-layer-design)
   - [5.4 Redirect Service Deep Dive](#54-redirect-service-deep-dive)
   - [5.5 Analytics System Design](#55-analytics-system-design)
   - [5.6 Custom Aliases](#56-custom-aliases)
   - [5.7 URL Expiry](#57-url-expiry)
6. [Step 6 — Scalability Design](#6-step-6--scalability-design)
7. [Step 7 — Reliability & Failure Handling](#7-step-7--reliability--failure-handling)
8. [Step 8 — Trade-offs & Alternatives](#8-step-8--trade-offs--alternatives)
9. [Interview Q&A](#9-interview-qa)

---

## 1. Step 1 — Requirements Clarification

### Functional Requirements

```
Core:
  ✅ Shorten a long URL to a unique short code
  ✅ Redirect short URL to original long URL
  ✅ Custom alias support (user picks the short code)
  ✅ URL expiry (optional TTL per URL)
  ✅ Delete a short URL

Analytics (separate service):
  ✅ Track click count per short URL
  ✅ Track unique visitors, referrer, geographic location
  ✅ Time-series click data

Out of scope:
  ❌ User accounts / authentication (simplification)
  ❌ Link preview / metadata fetching
  ❌ QR code generation
```

### Non-Functional Requirements

```
Availability:   99.99%+ (read path especially — redirection must always work)
Latency:        Redirect p99 < 10ms (users expect near-instant redirect)
Durability:     Short codes are permanent unless explicitly deleted/expired
Scale:
  100M new URLs/day (writes)
  1B redirects/day  (reads)  — 10:1 read:write ratio
Uniqueness:     Every short code must be globally unique
Collision-free: Two long URLs can have the same short code (intentional for dedup)
```

---

## 2. Step 2 — Capacity Estimation

```
WRITES (URL creation):
  100M new URLs/day
  = 100M / 86,400 ≈ 1,160 writes/sec → ~1.2K WPS
  Peak: ~6K WPS

READS (Redirects):
  1B redirects/day
  = 1B / 86,400 ≈ 11,574 reads/sec → ~12K RPS
  Peak: ~60K RPS

READ:WRITE ratio = 10:1 → READ HEAVY
→ Design priority: optimize the read path (redirect)

STORAGE:
  Short URL record size:
    short_code (7 chars): 7 bytes
    long_url (avg 200 chars): 200 bytes
    created_at: 8 bytes
    expires_at: 8 bytes
    user_agent, etc: ~100 bytes
    Total per record: ~500 bytes

  100M records/day × 500 bytes = 50 GB/day
  50 GB × 365 = ~18 TB/year (5 years = ~90 TB)

SHORT CODE SPACE:
  Base62 (a-z, A-Z, 0-9) = 62 characters
  7 characters: 62^7 = 3.5 trillion unique codes
  At 1.2K writes/sec, it takes 3.5T / (1.2K × 86400 × 365) = ~92 years to exhaust

CACHE:
  80% of redirects hit 20% of URLs (Pareto principle)
  Cache hot 20%: 20% × 18TB × (1 day of URLs) ≈ few GB → fits comfortably in Redis
```

---

## 3. Step 3 — Core API Design

```http
POST /api/v1/urls
Content-Type: application/json

{
  "long_url": "https://www.example.com/very/long/path?with=query&params=here",
  "custom_alias": "my-link",           (optional)
  "expires_in_days": 30                (optional)
}

Response 201 Created:
{
  "short_code": "abc1234",
  "short_url": "https://short.ly/abc1234",
  "long_url": "https://www.example.com/very/long/path?with=query&params=here",
  "expires_at": "2024-02-15T00:00:00Z",
  "created_at": "2024-01-15T10:30:00Z"
}
```

```http
GET /{short_code}
→ 301 Moved Permanently (cached by browser)
   Location: https://www.example.com/very/long/path?...
→ 302 Found (NOT cached — use for analytics)
→ 404 Not Found if code doesn't exist
→ 410 Gone if expired
```

```http
GET /api/v1/urls/{short_code}
→ Returns URL metadata (no redirect)
{
  "short_code": "abc1234",
  "long_url": "...",
  "click_count": 14523,
  "created_at": "...",
  "expires_at": "..."
}
```

```http
DELETE /api/v1/urls/{short_code}
→ 204 No Content
```

```http
GET /api/v1/urls/{short_code}/analytics
→ {
    "total_clicks": 14523,
    "unique_visitors": 8910,
    "clicks_today": 234,
    "top_countries": [{"country": "US", "count": 8000}, ...],
    "clicks_by_day": [{"date": "2024-01-14", "count": 1200}, ...]
  }
```

**301 vs 302 for redirect — critical design decision:**
```
301 Permanent Redirect:
  → Browser caches it forever
  → After first click, redirect is browser-side (no server request)
  → Pro: Reduces server load
  → Con: Cannot track clicks (request never reaches us)
  → Use if: analytics don't matter, maximum performance

302 Temporary Redirect:
  → Browser does NOT cache
  → Every click hits our server
  → Pro: We can track every click
  → Con: Higher server load
  → Use if: analytics matter (bit.ly uses this)
```

---

## HIGH-LEVEL DESIGN (HLD)

### 4.1 Components Overview

```mermaid
graph TD
    Client["👤 User / Browser"]
    DNS["🌐 DNS"]
    CDN["📦 CDN\n(CloudFront)"]
    LB["⚖️ Load Balancer"]
    GW["🚪 API Gateway\n(rate limiting)"]

    subgraph "Application Layer"
        WriteAPI["✍️ URL Creation Service\n(write path)"]
        RedirectSvc["⚡ Redirect Service\n(hot read path)"]
        AnalyticsAPI["📊 Analytics Service"]
    end

    subgraph "Data Layer"
        Cache["⚡ Redis Cluster\n(short_code → long_url)"]
        PrimaryDB["🗄️ Primary DB\n(PostgreSQL - sharded)"]
        ReadReplica["🗄️ Read Replicas\n(x3)"]
        AnalyticsDB["📈 ClickHouse / Cassandra\n(click events)"]
    end

    subgraph "Async"
        Kafka["📨 Kafka\n(click events)"]
        AnalyticsWorker["🔧 Analytics Workers\n(aggregate clicks)"]
    end

    Client --> DNS
    DNS --> CDN
    CDN --> LB
    LB --> GW
    GW --> WriteAPI
    GW --> RedirectSvc
    GW --> AnalyticsAPI
    WriteAPI --> PrimaryDB
    WriteAPI --> Cache
    RedirectSvc --> Cache
    Cache -.->|"cache miss"| ReadReplica
    ReadReplica --> PrimaryDB
    RedirectSvc --> Kafka
    Kafka --> AnalyticsWorker
    AnalyticsWorker --> AnalyticsDB
    AnalyticsAPI --> AnalyticsDB
    style Cache fill:#b8460b,color:#fff
    style Kafka fill:#555,color:#fff
```

### 4.2 Write Path (Create Short URL)

```mermaid
sequenceDiagram
    participant Client
    participant API as URL Creation Service
    participant IDGen as ID Generator
    participant DB as PostgreSQL
    participant Cache as Redis

    Client->>API: POST /urls { long_url }
    API->>API: validate URL (parse, check safe browsing)
    API->>API: hash(long_url) → check if already shortened
    API->>DB: SELECT short_code WHERE url_hash = sha256(long_url)

    alt URL already exists
        DB-->>API: short_code = "abc1234"
        API-->>Client: 200 OK { short_url: "short.ly/abc1234" }
    else New URL
        API->>IDGen: generate unique short_code
        IDGen-->>API: "xyz7890"
        API->>DB: INSERT url (short_code, long_url, url_hash, ...)
        API->>Cache: SET xyz7890 → long_url (TTL 24h)
        API-->>Client: 201 Created { short_url: "short.ly/xyz7890" }
    end
```

### 4.3 Read Path (Redirect)

```mermaid
sequenceDiagram
    participant Browser
    participant LB as Load Balancer
    participant Redirect as Redirect Service
    participant Cache as Redis
    participant DB as Read Replica
    participant Kafka

    Browser->>LB: GET /abc1234
    LB->>Redirect: forward
    Redirect->>Cache: GET abc1234
    alt Cache HIT (>99% of requests)
        Cache-->>Redirect: long_url
        Redirect->>Kafka: async publish click_event (non-blocking)
        Redirect-->>Browser: 302 Location: long_url
    else Cache MISS (<1%)
        Cache-->>Redirect: nil
        Redirect->>DB: SELECT long_url WHERE short_code = 'abc1234'
        DB-->>Redirect: long_url
        Redirect->>Cache: SET abc1234 → long_url (TTL 24h)
        Redirect->>Kafka: async publish click_event
        Redirect-->>Browser: 302 Location: long_url
    end
    Browser->>LongURL: GET /very/long/path (actual destination)
```

**Key design principle:** The redirect path does NOT wait for analytics. Kafka publish is fire-and-forget. Redirect latency must be < 10ms.

---

## LOW-LEVEL DESIGN (LLD)

### 5.1 Short Code Generation Algorithm

This is the most critical design decision. Several approaches:

#### Approach 1: Hash + Truncate (Simple, has collision risk)

```python
import hashlib
import base64

def generate_short_code(long_url: str) -> str:
    # SHA256 → first 43 bits → Base62 encode → 7 chars
    hash_bytes = hashlib.sha256(long_url.encode()).digest()
    # Take first 8 bytes → 64-bit integer
    n = int.from_bytes(hash_bytes[:8], byteorder='big')
    return base62_encode(n)[:7]

# Base62 encoding
CHARS = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"

def base62_encode(n: int) -> str:
    result = []
    while n > 0:
        result.append(CHARS[n % 62])
        n //= 62
    return ''.join(reversed(result)).zfill(7)
```

```
Problem: Collision risk!
  hash("url_A")[:7] might equal hash("url_B")[:7]
  Solution: On collision → append counter and re-hash, or append random suffix
```

#### Approach 2: Counter + Base62 (Recommended — No Collisions)

```python
# A distributed counter service issues monotonically increasing IDs
# Each ID maps to exactly one Base62 string

CHARS = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"

def id_to_short_code(n: int) -> str:
    """Convert integer ID to Base62 short code"""
    if n == 0:
        return CHARS[0]
    result = []
    while n > 0:
        result.append(CHARS[n % 62])
        n //= 62
    return ''.join(reversed(result))

def short_code_to_id(code: str) -> int:
    """Convert Base62 short code back to integer ID"""
    result = 0
    for char in code:
        result = result * 62 + CHARS.index(char)
    return result

# Examples:
# id_to_short_code(1)         → "b"       (1 char, first URL)
# id_to_short_code(3,521,614,606,207) → "aaaaaaa" (7 chars)
# id_to_short_code(218,340,105,584,895) → "zzzzzzz" (7 chars, last 7-char code)
```

**Counter Service Design:**

```mermaid
graph LR
    WriteAPI["URL Creation\nService"] --> CounterSvc["Counter Service\n(Zookeeper / etcd)"]
    CounterSvc --> R1["Range 1\n1-1,000,000\n(Server 1 cache)"]
    CounterSvc --> R2["Range 2\n1,000,001-2,000,000\n(Server 2 cache)"]
    CounterSvc --> R3["Range 3\n2,000,001-3,000,000\n(Server 3 cache)"]
```

```
Range-based pre-allocation:
  Each API server requests a RANGE of IDs from counter service (e.g., 1M IDs at a time)
  API server uses IDs from its local range without hitting counter service for each request
  When range exhausted → request new range

Benefits:
  → Counter service not hit for every URL creation
  → Each ID is unique (no collision possible)
  → IDs are monotonically increasing (great for DB index)
  → Simple to implement with Zookeeper / etcd

Counter service code (etcd):
  txn: compare version(counter_key) = X
  if true:  put counter_key = X + 1,000,000  (claim range)
            return (X, X + 1,000,000)         (server gets this range)
  if false: retry
```

#### Approach 3: Snowflake ID + Base62

```
Use a Snowflake ID generator (like Twitter's) → 64-bit number
Base62 encode → produces ~11 chars (slightly long)
Trim to 7-8 chars

Advantage: No counter service SPOF, works per-machine
```

#### Comparison

| Method | Collision? | Distributed? | Sortable? | Complexity |
|---|---|---|---|---|
| Hash + truncate | Yes (need retry) | Yes | No | Low |
| Counter + Base62 | No | Needs counter svc | Yes | Medium |
| Snowflake + Base62 | No | Yes (per machine) | Yes | Medium |
| Random UUID trunc | Yes (rare) | Yes | No | Low |

> **Interview answer:** Use **Counter + Base62** with range pre-allocation. No collisions, deterministic, highly scalable.

### 5.2 Database Schema

```sql
-- Core URL mapping table
CREATE TABLE urls (
    id              BIGINT PRIMARY KEY,          -- auto-assigned counter ID
    short_code      VARCHAR(10) UNIQUE NOT NULL, -- Base62 encoded from id
    long_url        TEXT NOT NULL,
    url_hash        CHAR(64) NOT NULL,           -- SHA256(long_url) for dedup
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at      TIMESTAMPTZ,                 -- NULL = never expires
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    creator_ip      INET,                        -- for abuse detection
    custom_alias    BOOLEAN NOT NULL DEFAULT FALSE,
    click_count     BIGINT NOT NULL DEFAULT 0    -- approximate, updated async
);

-- Index for redirect (most critical — must be sub-millisecond)
CREATE UNIQUE INDEX idx_urls_short_code ON urls (short_code);

-- Index for deduplication (don't create duplicate short codes for same long URL)
CREATE UNIQUE INDEX idx_urls_url_hash ON urls (url_hash) WHERE is_active = TRUE;

-- Index for expiry cleanup job
CREATE INDEX idx_urls_expires ON urls (expires_at) WHERE expires_at IS NOT NULL;
```

```sql
-- Click events (analytics) — high-volume, append-only
-- Note: This goes to Cassandra or ClickHouse, not PostgreSQL
-- Schema shown for clarity

CREATE TABLE click_events (
    id              UUID DEFAULT gen_random_uuid(),
    short_code      VARCHAR(10) NOT NULL,
    clicked_at      TIMESTAMPTZ NOT NULL,
    ip_address      INET,
    user_agent      TEXT,
    referer         TEXT,
    country_code    CHAR(2),        -- from IP geolocation lookup
    device_type     TEXT,           -- 'mobile', 'desktop', 'tablet'
    PRIMARY KEY (short_code, clicked_at, id)  -- partitioned by short_code
);
-- In Cassandra: partition key = short_code, clustering key = clicked_at DESC
```

```sql
-- Custom aliases (separate table for fast lookup)
CREATE TABLE custom_aliases (
    alias           VARCHAR(50) PRIMARY KEY,
    url_id          BIGINT NOT NULL REFERENCES urls(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### 5.3 Caching Layer Design

The cache is the single most important performance component.

```
Cache key:    short_code
Cache value:  long_url (plain string — minimal memory per entry)
TTL:          24 hours (refreshed on access)

Redis memory estimate:
  Popular URL set = 10M URLs (top 10% of 100M)
  Per entry: 10 bytes (key) + 200 bytes (value) + 50 bytes overhead = 260 bytes
  10M × 260 bytes = 2.6 GB → fits in a single Redis instance (with headroom)
  Use Redis Cluster (3 master + 3 replica) for HA

Cache hit rate target: 99%+
  With 80/20 rule: 80% of clicks go to top 20% of URLs
  Caching top 20% achieves ~80% hit rate easily
  With 24h TTL and active eviction: 99%+ realistic for hot URLs

Eviction policy: allkeys-lru
  When Redis reaches max memory → evict least recently used URLs
  Recently accessed URLs stay, cold ones evicted

Redis Cluster:
  16,384 hash slots distributed across master nodes
  short_code hashed to slot → routed to right node
  Replication: each master has 1+ replicas
  Failover: replica promotes to master if master dies (<10s)
```

```python
# Redirect service pseudocode
import redis
import kafka

redis_client = redis.Redis(cluster=True)
kafka_producer = kafka.KafkaProducer()

def redirect(short_code: str) -> str:
    # 1. Check cache
    long_url = redis_client.get(short_code)

    if long_url:
        # Cache HIT — fire and forget analytics
        kafka_producer.send_async("click-events", {
            "short_code": short_code,
            "timestamp": now(),
            "ip": request.ip,
            "user_agent": request.headers.get("User-Agent"),
            "referer": request.headers.get("Referer")
        })
        return long_url

    # Cache MISS — query DB
    url = db.query("SELECT long_url, is_active, expires_at FROM urls WHERE short_code = %s", short_code)

    if not url:
        return None  # 404

    if not url.is_active:
        return None  # 404 or 410

    if url.expires_at and url.expires_at < now():
        return None  # 410 Gone

    # Populate cache
    redis_client.setex(short_code, ttl=86400, value=url.long_url)

    # Fire analytics event
    kafka_producer.send_async("click-events", {...})

    return url.long_url
```

### 5.4 Redirect Service Deep Dive

The redirect service has the tightest latency requirements: **p99 < 10ms**.

```mermaid
graph LR
    Req["GET /abc1234\n(incoming)"]
    GW["API Gateway\n(2ms)"]
    RS["Redirect Service\n(1ms logic)"]
    Cache["Redis Cache\n(0.5ms)"]
    Resp["302 Response\n(total ~5ms)"]

    Req --> GW
    GW --> RS
    RS --> Cache
    Cache --> RS
    RS --> Resp
```

```
Latency budget (target: p99 < 10ms):
  Network (client → LB → service):  2ms
  API Gateway processing:            1ms
  Redis cache lookup:                0.5ms
  Business logic:                    0.5ms
  Network (response):                2ms
  Total (cache hit):                 ~6ms ✅

  On cache miss (< 1% of traffic):
  + DB query (read replica):         2-5ms
  Total (cache miss):                ~10-13ms (acceptable, rare)
```

**Connection pooling critical for latency:**

```python
# Pre-warm connection pool at startup
redis_pool = redis.ConnectionPool(
    max_connections=100,
    socket_keepalive=True,
    socket_timeout=0.5  # 500ms timeout — fail fast
)

db_pool = psycopg2.pool.ThreadedConnectionPool(
    minconn=5,
    maxconn=50,
    host="read-replica.internal"
)
```

**HTTP response headers:**

```http
HTTP/1.1 302 Found
Location: https://www.example.com/very/long/url
Cache-Control: no-cache, no-store    ← Don't cache 302 (we need every click)
X-Redirect-Source: short.ly
X-Short-Code: abc1234
```

### 5.5 Analytics System Design

Analytics must never slow down the redirect. It is fully async.

```mermaid
graph LR
    RedirectSvc["Redirect Service"]
    Kafka["Kafka\nTopic: click-events\n(12 partitions)"]
    GeoWorker["Geo Enrichment\nWorker\n(IP → Country)"]
    AggWorker["Aggregation\nWorker\n(Flink / Spark)"]
    ClickHouse["ClickHouse\n(analytics DB)"]
    API["Analytics API"]
    Dashboard["Dashboard"]

    RedirectSvc -- "publish (async)" --> Kafka
    Kafka --> GeoWorker
    GeoWorker --> AggWorker
    AggWorker --> ClickHouse
    API --> ClickHouse
    Dashboard --> API
    style Kafka fill:#555,color:#fff
```

```
Kafka topic: click-events
  Partitions: 12 (sharded by short_code for ordering per URL)
  Retention: 7 days
  Throughput: 12K events/sec → ~1M events/minute

Geo Enrichment Worker:
  Consumes raw click events
  Looks up IP → Country using MaxMind GeoLite2 database (in-memory)
  Adds country_code, city, device_type to event
  Publishes enriched event to enriched-clicks topic

Aggregation Worker (Flink):
  Tumbling windows: compute per-URL stats every 1 minute
  Rolling aggregates:
    click_count (total)
    unique_visitors (HyperLogLog → approximate unique IPs)
    clicks_per_country (sorted map)
    clicks_per_day (time-series)

ClickHouse (analytics DB):
  Column-oriented storage → extremely fast aggregations
  Partitioned by date
  Materialized views for common queries (total_clicks, top_10_countries)

Analytics query examples:
  SELECT count() FROM click_events WHERE short_code = 'abc1234'
  → returns in milliseconds even for 100M rows

  SELECT country_code, count() FROM click_events
  WHERE short_code = 'abc1234' AND clicked_at > now() - INTERVAL 7 DAY
  GROUP BY country_code ORDER BY count() DESC LIMIT 10
```

**Approximate unique visitor count with HyperLogLog:**

```python
# Redis HyperLogLog — use when exact count not needed
# Memory: ~12 KB regardless of cardinality (vs millions of bytes for exact)

def record_click(short_code: str, ip: str):
    # Approximate unique visitors
    redis.pfadd(f"unique:{short_code}:{today()}", ip)

def get_unique_visitors(short_code: str) -> int:
    return redis.pfcount(f"unique:{short_code}:{today()}")
    # ~1% error rate, uses 12 KB memory
```

### 5.6 Custom Aliases

Users can pick their own short code (e.g., `short.ly/my-product-launch`).

```python
def create_custom_alias(long_url: str, alias: str) -> dict:
    # Validate alias: alphanumeric + hyphens, 3-50 chars
    if not re.match(r'^[a-zA-Z0-9-]{3,50}$', alias):
        raise ValidationError("Invalid alias format")

    # Check reserved aliases
    RESERVED = {'api', 'admin', 'health', 'static', 'docs', 'login'}
    if alias.lower() in RESERVED:
        raise ValidationError("Alias is reserved")

    # Attempt to insert (unique constraint will catch duplicates)
    try:
        url_id = db.insert_url(long_url)
        db.insert_custom_alias(alias, url_id)
    except UniqueConstraintError:
        raise ConflictError("Alias already taken")

    return { "short_url": f"https://short.ly/{alias}" }
```

**Namespace isolation:**

```
Auto-generated codes: a-z, A-Z, 0-9 — exactly 7 characters
Custom aliases:       a-z, A-Z, 0-9, hyphens — 3-50 characters

These never conflict because auto-generated codes are exactly 7 chars
and custom aliases are 3-50 chars (can be 7 but extremely unlikely to match auto-generated base62)

For absolute safety: store custom_alias flag on URL record
```

### 5.7 URL Expiry

```python
# Background expiry cleanup job (runs every hour)
def cleanup_expired_urls():
    # Find expired URLs (index on expires_at makes this fast)
    expired = db.query("""
        SELECT id, short_code FROM urls
        WHERE expires_at < NOW()
        AND is_active = TRUE
        LIMIT 10000
    """)

    for url in expired:
        # Soft delete (mark inactive)
        db.execute("UPDATE urls SET is_active = FALSE WHERE id = %s", url.id)
        # Remove from cache
        redis.delete(url.short_code)

    log(f"Expired {len(expired)} URLs")
```

```
Cache handling for expiry:
  Option 1: Set Redis TTL to match URL expiry time
    → Cache entry auto-expires, no cleanup needed
    → Problem: Long-lived URLs with 1-year expiry waste memory for TTL tracking

  Option 2: No TTL in Redis, check expiry on cache miss
    → Cache hit: Return URL (may be slightly past expiry — acceptable)
    → Cache miss: Check DB expiry before returning

  Recommended: Set Redis TTL = min(url.expires_at - now(), 24h)
    → URL expires on time, cache doesn't hold stale entries too long
```

---

## 6. Step 6 — Scalability Design

### Horizontal Scaling Plan

```mermaid
graph TD
    subgraph "Traffic Layer"
        DNS["DNS (Route 53\nGeo-routing)"]
        CDN["CloudFront CDN\n(cache popular redirects at edge)"]
        LB["ALB (Application Load Balancer)"]
    end

    subgraph "Application Layer (stateless, auto-scale)"
        RS1["Redirect Service\n(10 instances)"]
        RS2["..."]
        WS1["Write Service\n(3 instances)"]
    end

    subgraph "Cache Layer"
        RC["Redis Cluster\n(6 nodes: 3M+3R)\n~8 GB RAM"]
    end

    subgraph "DB Layer"
        PG1["PostgreSQL Shard 1\n(ids 0-500M)"]
        PG2["PostgreSQL Shard 2\n(ids 500M-1B)"]
        PG3["PostgreSQL Shard 3\n(ids 1B+)"]
        RR1["Read Replica × 3\n(Shard 1)"]
        RR2["Read Replica × 3\n(Shard 2)"]
    end

    DNS --> CDN
    CDN --> LB
    LB --> RS1
    LB --> RS2
    LB --> WS1
    RS1 --> RC
    RS1 --> RR1
    WS1 --> PG1
```

### CDN for Redirects (Advanced Optimization)

```
For extremely popular URLs (trending content, viral links):
  Configure CloudFront to cache the 302 response itself at the edge
  
  Cache-Control: public, max-age=300   ← 5-minute cache at CDN edge
  Vary: Accept-Language                ← Vary by language if needed

  Benefits:
    → User in Tokyo gets redirect from Tokyo POP (2ms vs 200ms to origin)
    → Reduces origin traffic by 70-80% for viral URLs

  Drawback:
    → Can't track every click (CDN serves without hitting origin)
    → Use CDN access logs (batch processed) for analytics on cached responses
```

### Database Sharding

```
Shard key: url_id (monotonically increasing counter)

Shard routing:
  shard_id = url_id / shard_size   (range-based)
  Shard 1: url_id 0 – 500M
  Shard 2: url_id 500M – 1B
  etc.

Alternative: Hash-based sharding on short_code
  shard_id = crc32(short_code) % num_shards
  Pros: Even distribution
  Cons: Can't do range queries (fine — we only look up by short_code)

Short code → shard:
  Redirect service must know which shard has the short_code
  Option 1: Embed shard_id in short_code (first 1-2 chars = shard bits)
  Option 2: Lookup table in Redis: short_code → shard_id (not scalable)
  Option 3: Cache hit avoids DB routing entirely (preferred — 99% hit rate)
```

---

## 7. Step 7 — Reliability & Failure Handling

### Failure Scenarios

| Failure | Impact | Mitigation |
|---|---|---|
| Redis node down | Cache misses → DB load spikes | Redis Cluster auto-failover (<10s); DB read replicas absorb load |
| DB primary down | Writes fail | Automatic failover to standby (~30s); writes queue in Kafka |
| Redirect service crash | Redirect fails | LB detects via health check, removes from pool; other instances serve |
| Kafka lag | Analytics delayed | Analytics are async — redirect still works; catch up when lag clears |
| Counter service down | New URL creation fails | Pre-allocated ID ranges (each server has 1M cached IDs); survive hours |
| DB read replica lag | Stale reads (very rare) | Only for metadata API — redirect uses cache, not read replica |

### Health Check Endpoints

```python
GET /health/liveness   → { "status": "up" }   (always return 200 if process alive)
GET /health/readiness  → check Redis + DB connection
                       → 200 if ready to serve traffic
                       → 503 if dependencies down
                       → LB only routes to "ready" instances
```

### Data Durability

```
URLs are written to PostgreSQL with synchronous commit before responding to client
Read replicas are asynchronous (small lag acceptable — redirect doesn't use replica)
Standby DB is synchronous replica → zero data loss on primary failure (RPO = 0)
Daily backups to S3 (point-in-time recovery)
```

---

## 8. Step 8 — Trade-offs & Alternatives

| Decision | Chosen | Alternative | Why |
|---|---|---|---|
| Short code generation | Counter + Base62 | Hash + truncate | No collisions; monotonic IDs great for B-tree index |
| Redirect type | 302 Temporary | 301 Permanent | 302 needed for click tracking; 301 uncacheable analytics |
| Cache eviction | LRU | LFU | LRU simpler, good enough for URL access patterns |
| Cache TTL | 24 hours | No TTL (infinite) | Prevents stale entries; cold URLs evicted, hot ones stay |
| Analytics DB | ClickHouse | PostgreSQL | ClickHouse 100x faster for aggregate queries on billions of rows |
| Analytics write | Async (Kafka) | Sync | Redirect latency must not depend on analytics write speed |
| DB sharding | Range-based on ID | Hash on short_code | Range sharding easier to rebalance; IDs are sequential |
| Deduplication | URL hash lookup | No dedup (always create new) | Saves storage; same long URL doesn't get two short codes |
| Custom aliases | Separate table | Same table with flag | Separate table makes uniqueness constraint cleaner |

---

## 9. Interview Q&A

**Q: How do you ensure short codes are unique?**
> Counter + Base62. A distributed counter service issues monotonically increasing 64-bit integers. Each integer maps to exactly one Base62 string. Using range pre-allocation, each API server caches a range of 1 million IDs — counter service only queried when the range is exhausted. No collision is mathematically possible.

**Q: What if two users submit the same long URL simultaneously?**
> We deduplicate using a SHA256 hash of the long URL. A `UNIQUE INDEX` on `url_hash` in the database prevents insertion of the same URL twice. The second concurrent request gets a `UNIQUE CONSTRAINT VIOLATION`, catches it, and returns the existing short code.

**Q: Why 302 instead of 301 for redirects?**
> 301 is cached permanently by browsers — after the first redirect, the browser never talks to us again, so we can't track clicks. 302 is temporary (not cached), so every click hits our server. If analytics don't matter and performance is all that matters, 301 would reduce server load dramatically. This is a deliberate trade-off.

**Q: How do you handle a Redis outage?**
> Redis Cluster provides automatic failover — a replica promotes to master within 10 seconds. During those 10 seconds, cache misses fall through to read replicas. The read replicas can handle the full redirect load (60K RPS) because they have appropriate connection pools and the query is a simple primary key lookup (< 5ms). There is no data loss since Redis is cache-only.

**Q: How does the system scale to 10x (120K RPS)?**
> Add more redirect service instances (stateless, scales linearly). Increase Redis Cluster from 6 to 12 nodes. Add more PostgreSQL read replicas. Use CloudFront to cache popular 302 redirects at the edge — this can reduce origin traffic by 70-80% for viral URLs. The counter service is the only stateful bottleneck — use range pre-allocation of 10M IDs per server to make it rarely accessed.

**Q: How would you implement URL expiry?**
> Store `expires_at` in the URL record (nullable). A background cleanup job runs hourly, finds URLs where `expires_at < NOW()`, marks them `is_active = FALSE`, and deletes their Redis cache entries. For the redirect: first check cache (fast path), on cache miss check DB including `is_active` and `expires_at`. Return `410 Gone` for expired URLs.

**Q: How do you prevent abuse (spam, phishing)?**
> Rate limiting by IP at API Gateway (e.g., 10 URL creations per minute per IP). Validate the long URL is a valid HTTP/HTTPS URL. Optionally integrate with Google Safe Browsing API to check if the destination URL is known malicious. For custom aliases, validate format and check against reserved words list. Store `creator_ip` for audit trail.

---

## Summary

```
KEY DESIGN DECISIONS:
  1. Counter + Base62  → collision-free short code generation
  2. 302 redirect      → enables click tracking (trade-off: more server load)
  3. Redis cache       → 99%+ cache hit rate, p99 < 10ms redirect latency
  4. Async analytics   → Kafka pub/sub, redirect never waits for analytics
  5. ClickHouse        → billions of click events, sub-second aggregate queries
  6. URL hash dedup    → same long URL → same short code (storage efficient)
  7. Append-only clicks → analytics data never updated, only inserted
  8. Range sharding    → DB scales to trillions of URLs

SCALE ACHIEVED:
  12K RPS reads   → 10 redirect service instances + Redis Cluster
  1.2K WPS writes → 3 write service instances + primary DB
  Analytics       → 12K events/sec through Kafka → ClickHouse

BOTTLENECKS AT 10x SCALE:
  Redis → add more nodes to cluster
  DB reads → add read replicas OR enable CDN caching of hot redirects
  Counter service → increase pre-allocation range
  Analytics ingestion → add Kafka partitions + more workers

COMPONENTS SUMMARY:
  Load Balancer        → NGINX / AWS ALB
  Redirect Service     → Go / Java (high concurrency)
  Write Service        → Python / Go
  Cache                → Redis Cluster (6 nodes)
  Primary DB           → PostgreSQL (sharded by url_id)
  Read Replicas        → PostgreSQL (3 per shard)
  Message Queue        → Kafka (12 partitions)
  Analytics DB         → ClickHouse
  CDN                  → CloudFront (for popular redirects)
  ID Generator         → Counter service with range pre-allocation
```
