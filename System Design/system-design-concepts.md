# System Design Concepts
### The Complete Reference — Every Concept, When to Use, Pros & Cons

> **Instructor's Note:** Read each section actively — not just *what* the concept is, but *when you would choose it and why*. That is what interviewers test.

---

## Table of Contents

1. [Scalability](#1-scalability)
2. [Load Balancing](#2-load-balancing)
3. [Caching](#3-caching)
4. [Databases — SQL vs NoSQL](#4-databases--sql-vs-nosql)
5. [CAP Theorem & PACELC](#5-cap-theorem--pacelc)
6. [ACID vs BASE](#6-acid-vs-base)
7. [Database Replication](#7-database-replication)
8. [Database Sharding & Partitioning](#8-database-sharding--partitioning)
9. [Consistent Hashing](#9-consistent-hashing)
10. [Indexing](#10-indexing)
11. [Message Queues & Event Streaming](#11-message-queues--event-streaming)
12. [Content Delivery Network (CDN)](#12-content-delivery-network-cdn)
13. [DNS](#13-dns)
14. [Proxies — Forward & Reverse](#14-proxies--forward--reverse)
15. [API Gateway](#15-api-gateway)
16. [Rate Limiting](#16-rate-limiting)
17. [Microservices vs Monolith](#17-microservices-vs-monolith)
18. [Service Discovery](#18-service-discovery)
19. [Service Mesh](#19-service-mesh)
20. [Distributed Transactions](#20-distributed-transactions)
21. [Event Sourcing & CQRS](#21-event-sourcing--cqrs)
22. [Consistency Models](#22-consistency-models)
23. [Availability Patterns](#23-availability-patterns)
24. [Circuit Breaker, Retry & Backoff](#24-circuit-breaker-retry--backoff)
25. [Idempotency](#25-idempotency)
26. [Real-time Communication](#26-real-time-communication)
27. [Storage Types](#27-storage-types)
28. [Bloom Filters & HyperLogLog](#28-bloom-filters--hyperloglog)
29. [Unique ID Generation](#29-unique-id-generation)
30. [Observability — Metrics, Logs, Traces](#30-observability--metrics-logs-traces)

---

## 1. Scalability

Scalability is the ability of a system to handle increased load without degrading performance.

### Vertical Scaling (Scale Up)

Add more power to existing machines (bigger CPU, more RAM, faster disk).

```mermaid
graph LR
    A["Server\n2 CPU / 8 GB"] --> B["Server\n16 CPU / 64 GB"]
    style A fill:#555,color:#fff
    style B fill:#0d7a0d,color:#fff
```

| Pros | Cons |
|---|---|
| Simple — no code changes | Hard ceiling (hardware limit) |
| No distribution complexity | Single point of failure |
| Low latency (no network hops) | Very expensive at the top end |
| Good for stateful apps | Downtime during upgrades |

**Use When:** Small-to-medium workloads, databases (initial scaling), legacy applications.

### Horizontal Scaling (Scale Out)

Add more machines and distribute load across them.

```mermaid
graph TD
    LB["Load Balancer"]
    LB --> S1["Server 1"]
    LB --> S2["Server 2"]
    LB --> S3["Server 3"]
    LB --> S4["Server N..."]
    style LB fill:#1a73e8,color:#fff
```

| Pros | Cons |
|---|---|
| Near-unlimited scale | Complexity: distributed systems problems |
| No single point of failure | Requires stateless application design |
| Cost-efficient (commodity hardware) | Data consistency harder |
| Rolling upgrades with zero downtime | Network latency between nodes |

**Use When:** Stateless web servers, caches, modern cloud-native apps.

> **Key Insight:** To scale horizontally, your application must be **stateless** — no session stored on the server. Move state to Redis, a database, or a cookie.

---

## 2. Load Balancing

A load balancer distributes incoming requests across a pool of servers to maximize throughput and availability.

```mermaid
graph LR
    Client1["Client"] --> LB["Load Balancer\n(L4 / L7)"]
    Client2["Client"] --> LB
    LB --> A["Server A"]
    LB --> B["Server B"]
    LB --> C["Server C"]
    style LB fill:#1a73e8,color:#fff
```

### Load Balancing Algorithms

| Algorithm | How It Works | Best For |
|---|---|---|
| **Round Robin** | Rotate through servers in sequence | Uniform request size |
| **Weighted Round Robin** | More requests to more powerful servers | Heterogeneous servers |
| **Least Connections** | Send to server with fewest active connections | Long-lived connections |
| **Least Response Time** | Send to fastest-responding server | Latency-sensitive apps |
| **IP Hash** | Hash client IP → same server always | Session stickiness |
| **Random** | Pick a random server | Uniformly sized requests |
| **Consistent Hash** | Hash key → same server | Distributed caches |

### L4 vs L7 Load Balancing

```
L4 (Transport Layer — TCP/UDP):
  → Routes based on IP + port
  → Fast, no packet inspection
  → Cannot route based on URL path or headers
  → Example: AWS NLB, HAProxy (TCP mode)

L7 (Application Layer — HTTP/HTTPS):
  → Routes based on URL, headers, cookies, content
  → Can do SSL termination, compression, sticky sessions
  → Slightly slower but far more powerful
  → Example: AWS ALB, NGINX, Traefik
```

### Health Checks

Load balancers continuously probe servers. If a server fails, it's removed from rotation automatically.

```
Active health check:  LB sends periodic HTTP GET /health → expects 200 OK
Passive health check: LB monitors real traffic for errors/timeouts
```

| Pros | Cons |
|---|---|
| Eliminates single point of failure | The LB itself can be a SPOF (use active-passive LB pair) |
| Enables zero-downtime deployments | Adds network hop (few ms) |
| SSL termination (offload from servers) | Session affinity is complex |

---

## 3. Caching

Cache stores copies of frequently accessed data in a fast storage layer to reduce latency and DB load.

```mermaid
graph LR
    Client["Client"]
    Cache["⚡ Cache\n(Redis / Memcached)"]
    DB["🗄️ Database"]

    Client -- "1. Request" --> Cache
    Cache -- "2. Cache HIT → return" --> Client
    Cache -- "3. Cache MISS → fetch" --> DB
    DB -- "4. Store in cache" --> Cache
    Cache -- "5. Return" --> Client
```

### Cache Layers

```
Browser Cache      → Static assets (CSS, JS, images) — fastest
CDN Cache          → Content at edge, close to user
API Gateway Cache  → Response caching for common queries
Application Cache  → Redis/Memcached in app layer
DB Query Cache     → DB-level result caching (PostgreSQL shared_buffers)
```

### Caching Patterns

#### Cache-Aside (Lazy Loading) — Most Common

```
Read:
  1. Check cache
  2. If HIT → return
  3. If MISS → query DB, write to cache, return

Write:
  1. Write to DB
  2. Invalidate cache entry
```
```
Pros: Only caches what's actually needed, resilient to cache failure
Cons: Cache miss causes 3 operations (penalty on cold start)
When to use: Read-heavy, data doesn't change frequently
```

#### Write-Through

```
Write:
  1. Write to cache
  2. Write to DB synchronously
  Cache is ALWAYS consistent with DB
```
```
Pros: Cache always up-to-date, no stale reads
Cons: Write latency doubles (must wait for DB), wasted writes for rarely-read data
When to use: Data that's written and immediately read back
```

#### Write-Behind (Write-Back)

```
Write:
  1. Write to cache
  2. Return success to client immediately
  3. Asynchronously flush to DB
```
```
Pros: Very fast writes, great for write-heavy workloads
Cons: Risk of data loss if cache crashes before flush
When to use: High write throughput where small data loss is acceptable (analytics)
```

#### Read-Through

```
Read:
  1. Read from cache
  2. If MISS → cache itself loads from DB and returns
  (Application doesn't talk to DB directly)
```
```
Pros: Logic centralized in cache layer
Cons: First read is always slow (cold miss), less control
When to use: When using a cache library that supports it
```

### Cache Eviction Policies

| Policy | Description | Use Case |
|---|---|---|
| **LRU** (Least Recently Used) | Evict item unused longest | General purpose — most common |
| **LFU** (Least Frequently Used) | Evict least accessed item | When access frequency matters more than recency |
| **FIFO** | Evict oldest inserted item | Simple queues |
| **TTL** (Time to Live) | Evict after fixed time | Data with known freshness window |
| **Random** | Evict random item | Low-overhead approximation |

### Cache Invalidation — The Hardest Problem

> *"There are only two hard things in Computer Science: cache invalidation and naming things."* — Phil Karlton

```
Strategies:
  1. TTL-based:     Entry expires automatically after N seconds — simple, may serve stale
  2. Event-based:   On write, publish invalidation event → cache consumers delete entry
  3. Version tags:  Cache key includes version → changing version makes old keys orphaned
  4. Write-through: DB write always updates cache — no stale data, higher latency
```

### Cache Stampede (Thundering Herd)

When a popular cache entry expires and thousands of requests hit the DB simultaneously.

```
Solutions:
  1. Probabilistic early expiration: Randomly refresh before TTL hits
  2. Mutex/lock: First requester holds a lock, others wait
  3. Background refresh: A worker refreshes cache before it expires
  4. Staggered TTLs: Add random jitter to TTL to spread expiry
```

| Pros | Cons |
|---|---|
| Dramatically reduces DB load | Stale data risk |
| Sub-millisecond response times | Cache invalidation complexity |
| Horizontal scale of read tier | Cache memory is expensive |
| Offloads expensive computations | Cache stampede on cold start |

---

## 4. Databases — SQL vs NoSQL

### Relational Databases (SQL)

Structured data in tables with defined schemas. Relationships enforced by foreign keys.

```sql
-- Normalized schema example
CREATE TABLE users (id UUID PRIMARY KEY, email TEXT UNIQUE, name TEXT);
CREATE TABLE orders (id UUID PRIMARY KEY, user_id UUID REFERENCES users(id), total DECIMAL);
```

**Examples:** PostgreSQL, MySQL, SQLite, Oracle, SQL Server

| Pros | Cons |
|---|---|
| ACID transactions | Rigid schema (hard to change) |
| Complex queries via SQL joins | Harder to horizontally scale (sharding needed) |
| Rich ecosystem, mature tooling | Performance degrades at very high write volumes |
| Strong consistency | Object-relational impedance mismatch |

**Use When:** Financial data, user accounts, inventory, anything needing transactions.

### NoSQL Databases

Four main types:

#### Document Stores
Data stored as JSON/BSON documents.

```json
// MongoDB document
{
  "_id": "usr_123",
  "name": "Alice",
  "address": { "city": "NYC", "zip": "10001" },
  "orders": ["ord_1", "ord_2"]
}
```

**Examples:** MongoDB, CouchDB, Firestore

| Pros | Cons |
|---|---|
| Flexible schema (no migrations) | No joins across collections |
| Natural fit for nested/hierarchical data | Eventual consistency by default |
| Easy to scale horizontally | Duplication of data (denormalization) |

**Use When:** Product catalogs, user profiles, content management.

#### Key-Value Stores
Ultra-simple: key maps to a value blob.

```
SET user:123:session "jwt_token"  EX 3600
GET user:123:session
```

**Examples:** Redis, DynamoDB, Riak, etcd

| Pros | Cons |
|---|---|
| Extremely fast (O(1) reads/writes) | No complex queries |
| Simple mental model | No relationships |
| Supports rich data types (Redis) | Values are opaque blobs |

**Use When:** Sessions, caches, leaderboards, feature flags, rate limiting counters.

#### Column-Family Stores (Wide Column)
Data grouped by columns, not rows. Optimized for huge write and read volumes.

```
Row key: user_123
  → column: "2024-01-15:pageview" = "/home"
  → column: "2024-01-15:click"   = "button_signup"
```

**Examples:** Apache Cassandra, HBase, ScyllaDB

| Pros | Cons |
|---|---|
| Massive write throughput | No multi-row transactions |
| Designed for horizontal scale (no SPOF) | Must design table schema around query patterns |
| Excellent for time-series, event logs | No ad-hoc queries (no flexible WHERE) |
| Tunable consistency | Schema design is complex |

**Use When:** IoT sensor data, time-series, user activity logs, messaging.

#### Graph Databases
Nodes and edges to represent highly interconnected data.

```
(Alice)-[:FOLLOWS]->(Bob)
(Alice)-[:LIKES]->(Post#123)
(Bob)-[:AUTHORED]->(Post#123)
```

**Examples:** Neo4j, Amazon Neptune, ArangoDB

| Pros | Cons |
|---|---|
| Natural for relationship traversal | Does not scale horizontally easily |
| Multi-hop queries are efficient | Niche use case |
| Fraud detection, recommendations | Steep learning curve |

**Use When:** Social networks, recommendation engines, fraud detection, knowledge graphs.

### SQL vs NoSQL Decision Guide

```
Choose SQL when:
  ✅ Data has clear relationships (users → orders → items)
  ✅ You need ACID transactions (payments, inventory)
  ✅ Your schema is stable
  ✅ Complex analytical queries are needed

Choose NoSQL when:
  ✅ You need horizontal scale at massive volume
  ✅ Data is unstructured or semi-structured
  ✅ Schema evolves rapidly (early startup)
  ✅ Specific access patterns dominate (Cassandra: always by partition key)
  ✅ You can accept eventual consistency
```

---

## 5. CAP Theorem & PACELC

### CAP Theorem

In a distributed system, you can only guarantee **2 of 3**:

```mermaid
graph TD
    CAP["CAP Theorem"]
    C["Consistency\nAll nodes return the\nsame data at the same time"]
    A["Availability\nEvery request receives\na response (not an error)"]
    P["Partition Tolerance\nSystem works even if\nnetwork splits occur"]
    CAP --> C
    CAP --> A
    CAP --> P
    C --- A
    A --- P
    P --- C
```

> **Network partitions ALWAYS happen** in distributed systems. Therefore the real choice is **CP vs AP**.

| Type | Guarantees | Sacrifices | Examples |
|---|---|---|---|
| **CP** | Consistency + Partition tolerance | Availability (returns error if uncertain) | HBase, Zookeeper, etcd, MongoDB (default) |
| **AP** | Availability + Partition tolerance | Consistency (may return stale data) | Cassandra, CouchDB, DynamoDB |
| **CA** | Consistency + Availability | Partition tolerance | Single-node PostgreSQL (not distributed) |

### PACELC — More Nuanced Model

CAP only describes behavior during partitions. PACELC extends it:

```
If Partition (P):  trade-off between A (availability) and C (consistency)
Else (E):          trade-off between L (latency) and C (consistency)

Even without failures, strong consistency requires coordination → higher latency
```

| System | Partition | Else |
|---|---|---|
| DynamoDB | AP | EL (latency) |
| Cassandra | AP | EL |
| MongoDB | CP | EC |
| PostgreSQL (single) | — | EC |

---

## 6. ACID vs BASE

### ACID (Relational DB guarantee)

```
Atomicity:   Transaction is all-or-nothing
Consistency: DB always moves from one valid state to another
Isolation:   Concurrent transactions don't interfere
Durability:  Committed data survives crashes (written to disk)
```

**Example:** Bank transfer
```sql
BEGIN;
  UPDATE accounts SET balance = balance - 100 WHERE id = 'alice';
  UPDATE accounts SET balance = balance + 100 WHERE id = 'bob';
COMMIT;  -- Either both happen or neither
```

### BASE (NoSQL trade-off)

```
Basically Available: System is always available (may return stale data)
Soft State:          State can change over time without input (propagation)
Eventually Consistent: Data will become consistent... eventually
```

**Example:** DNS, social media likes/follower counts

| | ACID | BASE |
|---|---|---|
| Consistency | Strong (immediate) | Eventual |
| Availability | May sacrifice | Always available |
| Latency | Higher (coordination) | Lower (no coordination) |
| Use Case | Finance, inventory | Social feeds, analytics |

---

## 7. Database Replication

Replication copies data from one DB node (primary) to others (replicas) for redundancy and read scaling.

```mermaid
graph TD
    App["Application"]
    P["Primary DB\n(Write + Read)"]
    R1["Read Replica 1\n(Read Only)"]
    R2["Read Replica 2\n(Read Only)"]
    Standby["Hot Standby\n(Failover)"]

    App -- "Writes" --> P
    App -- "Reads" --> R1
    App -- "Reads" --> R2
    P -- "Async replication" --> R1
    P -- "Async replication" --> R2
    P -- "Sync replication" --> Standby
    style P fill:#0d7a0d,color:#fff
    style R1 fill:#1a73e8,color:#fff
    style R2 fill:#1a73e8,color:#fff
    style Standby fill:#b8460b,color:#fff
```

### Replication Types

| Type | How | Lag | Consistency | Use Case |
|---|---|---|---|---|
| **Synchronous** | Primary waits for replica ACK before returning success | None | Strong | Financial standby |
| **Asynchronous** | Primary returns success, replica catches up later | Seconds | Eventual | Read scaling, analytics |
| **Semi-sync** | At least one replica must ACK | Minimal | Near-strong | Balance of both |

### Replication Topologies

```
Single-Leader (Primary-Replica):
  One master accepts writes, replicas are read-only
  → PostgreSQL, MySQL, MongoDB

Multi-Leader:
  Multiple nodes accept writes, replicate to each other
  → Good for multi-datacenter (active-active)
  → Conflict resolution needed

Leaderless (Quorum-based):
  Any node accepts writes, quorum of nodes must agree
  → Cassandra, DynamoDB
  → Write quorum: W nodes, Read quorum: R nodes, where W + R > N (nodes)
```

### Replication Lag Problem

```
User writes post → goes to primary
User immediately reads → goes to read replica → post not there yet! (read your own write problem)

Solutions:
  1. Read-your-own-writes: After a write, read from primary for N seconds
  2. Session stickiness: Always read from same replica for a user
  3. Monotonic reads: User always reads from same replica
  4. Synchronous replication (at cost of latency)
```

| Pros | Cons |
|---|---|
| High read scalability | Replication lag (eventual consistency) |
| High availability (failover) | Failover is complex and has downtime risk |
| Disaster recovery | Write still bottlenecked by primary |

---

## 8. Database Sharding & Partitioning

When a single DB can't handle the load — **split the data** across multiple databases.

```mermaid
graph TD
    App["Application"]
    SR["Shard Router\n(Which shard?)"]
    S1["Shard 1\nUsers A-F"]
    S2["Shard 2\nUsers G-M"]
    S3["Shard 3\nUsers N-Z"]

    App --> SR
    SR --> S1
    SR --> S2
    SR --> S3
    style SR fill:#1a73e8,color:#fff
```

### Sharding Strategies

#### Range-Based Sharding
```
Users A-F → Shard 1
Users G-M → Shard 2
Users N-Z → Shard 3

Pros: Easy range queries, simple to reason about
Cons: Hotspot risk (names starting with A are more common)
```

#### Hash-Based Sharding
```
shard_id = hash(user_id) % num_shards

Pros: Even distribution, no hotspots
Cons: Range queries require hitting all shards
      Resharding is painful (adding/removing shards changes all mappings)
```

#### Directory-Based Sharding
```
A lookup table maps keys to shards
  key_range: [0-1000] → Shard 1
  key_range: [1001-5000] → Shard 2

Pros: Flexible, can rebalance without full rehash
Cons: Lookup service is a bottleneck and SPOF
```

#### Geo-Based Sharding
```
US users → US Shard
EU users → EU Shard
APAC users → APAC Shard

Pros: Data residency, low latency for regional users
Cons: Cross-region queries expensive, uneven growth
```

### Problems with Sharding

```
❌ Cross-shard joins:   JOIN across two shards requires scatter-gather
❌ Cross-shard transactions: Distributed transactions are expensive
❌ Resharding:          Adding shards requires moving data (use consistent hashing)
❌ Hotspot keys:        One shard overloaded (celebrity problem — add read replicas)
```

| Pros | Cons |
|---|---|
| Unlimited write scalability | Enormous operational complexity |
| Data locality (geo sharding) | No cross-shard transactions |
| Smaller dataset per node → faster queries | Hard to rebalance shards |

---

## 9. Consistent Hashing

Solves the resharding problem in hash-based sharding. When you add/remove nodes, only `K/N` keys move (not all of them).

```mermaid
graph TD
    Ring["Hash Ring (0 to 2^32)"]
    N1["Node A\n(hash: 100)"]
    N2["Node B\n(hash: 200)"]
    N3["Node C\n(hash: 300)"]
    K1["Key X\n(hash: 150)\n→ goes to Node B"]
    K2["Key Y\n(hash: 250)\n→ goes to Node C"]

    Ring --> N1
    Ring --> N2
    Ring --> N3
    Ring --> K1
    Ring --> K2
```

### How It Works

```
1. Map both nodes and keys onto a circular hash ring (0 to 2^32)
2. Each key is assigned to the first node clockwise on the ring
3. Add a node: only keys between new node and its predecessor move
4. Remove a node: only its keys move to the next node clockwise

Without consistent hashing:   Add 1 node in a 10-node cluster → 90% of keys move
With consistent hashing:       Add 1 node in a 10-node cluster → 10% of keys move
```

### Virtual Nodes (VNodes)

Each physical node owns multiple positions on the ring to ensure even distribution:

```
Node A: positions 10, 45, 89, 134...  (not just one position)
Node B: positions 22, 67, 102, 178...
```

**Used by:** Cassandra, DynamoDB, Redis Cluster, Memcached, Chord DHT.

| Pros | Cons |
|---|---|
| Minimal key movement on node add/remove | Ring metadata must be synchronized |
| No centralized shard map needed | Hot partitions still possible without vnodes |
| Works well with replication | More complex than simple hash mod N |

---

## 10. Indexing

An index is a data structure that allows fast lookup of rows without scanning the entire table.

### B-Tree Index (Default Index)

```
Balanced tree structure.
  → O(log N) reads
  → Good for: equality, range queries, ORDER BY, GROUP BY
  → Bad for: full-text search, highly skewed data
```

### Hash Index

```
Hash of the column value → pointer to row.
  → O(1) reads
  → Good for: exact equality only
  → Bad for: range queries
```

### Composite Index

```sql
CREATE INDEX idx_orders ON orders (user_id, created_at);
-- Works for: WHERE user_id = 123
-- Works for: WHERE user_id = 123 AND created_at > '2024-01-01'
-- Does NOT use index: WHERE created_at > '2024-01-01' (left-prefix rule)
```

### Inverted Index (Full-Text Search)

```
Document 1: "the quick brown fox"
Document 2: "the lazy brown dog"

Inverted index:
  the   → [Doc1, Doc2]
  quick → [Doc1]
  brown → [Doc1, Doc2]
  fox   → [Doc1]

Query "brown fox" → intersection([Doc1,Doc2], [Doc1]) = [Doc1]
```

Used by: Elasticsearch, PostgreSQL `tsvector`.

### Covering Index

An index that contains all columns needed by a query — no need to touch the main table.

```sql
CREATE INDEX idx_covering ON orders (user_id, status, total);
SELECT total FROM orders WHERE user_id = 123 AND status = 'pending';
-- All needed columns are in the index — zero table access
```

### Index Trade-offs

| Pros | Cons |
|---|---|
| Fast reads (O(log N) or O(1)) | Slows down writes (index must be updated) |
| Supports range queries, sorting | Takes additional storage space |
| Enables query optimization | Too many indexes → write throughput degrades |

> **Rule of thumb:** Index columns you filter by, sort by, or join on. Don't index every column.

---

## 11. Message Queues & Event Streaming

Decouple producers and consumers. The producer doesn't wait for the consumer.

```mermaid
sequenceDiagram
    participant Producer
    participant Queue as Queue/Topic
    participant Consumer1
    participant Consumer2

    Producer->>Queue: publish(event)
    Queue-->>Producer: ack
    Consumer1->>Queue: consume()
    Queue-->>Consumer1: event
    Consumer2->>Queue: consume()
    Queue-->>Consumer2: same event (if topic/fan-out)
```

### Message Queue vs Event Stream

| | Message Queue | Event Stream |
|---|---|---|
| **Model** | Queue: each message consumed once | Log: messages retained, consumers track offset |
| **Retention** | Deleted after consumption | Retained for days/forever |
| **Replay** | Not possible | Yes — replay from any offset |
| **Consumers** | Competing consumers (one reads each msg) | Fan-out (all consumer groups get all events) |
| **Examples** | RabbitMQ, SQS, ActiveMQ | Kafka, Kinesis, Pulsar |
| **Use Case** | Task queues, job processing | Event sourcing, audit logs, stream processing |

### Apache Kafka Deep Dive

```mermaid
graph LR
    P1["Producer 1"] --> T["Topic: orders\n(3 partitions)"]
    P2["Producer 2"] --> T
    T --> CG1["Consumer Group 1\n(Order Service)"]
    T --> CG2["Consumer Group 2\n(Analytics)"]
    T --> CG3["Consumer Group 3\n(Notification)"]
    CG1 --> DB["Order DB"]
    CG2 --> DW["Data Warehouse"]
    CG3 --> Email["Email/SMS"]
```

**Key Kafka Concepts:**

```
Topic:     Named stream of messages
Partition: Ordered, immutable log. Topic is split into N partitions.
Offset:    Position of a message within a partition
Consumer Group: Set of consumers that share work. Each partition consumed by one consumer.
Broker:    Kafka server that stores and serves messages
ZooKeeper: Coordination service (being replaced by KRaft)

Ordering guarantee: Only within a partition, not across partitions
Throughput:         Millions of messages/second
Retention:          Configurable (1 day to forever)
```

### Delivery Guarantees

| Guarantee | Meaning | Trade-off |
|---|---|---|
| **At-most-once** | Message delivered 0 or 1 times (may be lost) | Highest performance, acceptable for logs |
| **At-least-once** | Message delivered 1+ times (may be duplicate) | Default Kafka. Consumer must be idempotent |
| **Exactly-once** | Delivered exactly once | Kafka Transactions. High overhead |

### Dead Letter Queue (DLQ)

```
Messages that fail processing after N retries → moved to DLQ
Ops team can inspect, fix, and replay DLQ messages
Critical for preventing poison pill messages from blocking the queue
```

| Pros | Cons |
|---|---|
| Decouples producer from consumer | Added infrastructure complexity |
| Absorbs traffic spikes (backpressure) | Latency: async by nature |
| Enables event replay and audit | Ordering is tricky across partitions |
| Independent scaling of producers/consumers | At-least-once requires idempotent consumers |

---

## 12. Content Delivery Network (CDN)

A CDN is a geographically distributed network of servers that cache content close to end users.

```mermaid
graph LR
    User1["User in Tokyo"] --> Edge1["Edge Node\n(Tokyo POP)"]
    User2["User in London"] --> Edge2["Edge Node\n(London POP)"]
    User3["User in NYC"] --> Edge3["Edge Node\n(NYC POP)"]
    Edge1 -- "Cache MISS" --> Origin["Origin Server\n(US-East)"]
    Edge2 -- "Cache MISS" --> Origin
    Edge3 -- "Cache MISS" --> Origin
```

### Push vs Pull CDN

```
Pull CDN (most common):
  → CDN fetches content from origin on first request (cache miss)
  → Subsequent requests served from CDN edge
  → Good for: large websites, unpredictable traffic

Push CDN:
  → You proactively push content to CDN before users request it
  → Good for: large files, video, content with predictable release schedule
```

### What to Put on CDN

```
✅ Good for CDN:
  Static assets (JS, CSS, fonts, images)
  Video/audio files
  Software downloads
  Public API responses (with appropriate Cache-Control)

❌ Not for CDN:
  Private/user-specific data (unless using edge authentication)
  Frequently mutating real-time data
  API endpoints with authentication requirements
```

| Pros | Cons |
|---|---|
| Low latency (edge near users) | Cache invalidation can be slow |
| Reduces origin server load | Cost per GB transfer |
| DDoS mitigation | Stale content if TTL too long |
| High availability | Debugging cache misses is hard |

**Examples:** AWS CloudFront, Cloudflare, Akamai, Fastly.

---

## 13. DNS

The Domain Name System translates human-readable domain names to IP addresses.

```mermaid
sequenceDiagram
    participant Client
    participant Recursive as Recursive Resolver\n(ISP / 8.8.8.8)
    participant Root as Root Nameserver
    participant TLD as TLD Nameserver (.com)
    participant Auth as Authoritative NS\n(example.com)

    Client->>Recursive: What is example.com?
    Recursive->>Root: What is example.com?
    Root-->>Recursive: Ask .com TLD
    Recursive->>TLD: What is example.com?
    TLD-->>Recursive: Ask ns1.example.com
    Recursive->>Auth: What is example.com?
    Auth-->>Recursive: 93.184.216.34
    Recursive-->>Client: 93.184.216.34 (cached for TTL)
```

### DNS Record Types

| Record | Purpose | Example |
|---|---|---|
| `A` | Domain → IPv4 | `api.example.com → 1.2.3.4` |
| `AAAA` | Domain → IPv6 | `api.example.com → 2001:db8::1` |
| `CNAME` | Alias to another domain | `www → example.com` |
| `MX` | Mail server for domain | `example.com → mail.example.com` |
| `TXT` | Arbitrary text (SPF, DKIM, verification) | `"v=spf1 include:mailgun.org"` |
| `NS` | Nameserver for domain | `example.com → ns1.cloudflare.com` |
| `SOA` | Start of Authority (zone metadata) | TTL, admin email |

### DNS-Based Load Balancing

```
Round-Robin DNS: Return multiple A records, rotate them
  api.example.com → 1.2.3.4
  api.example.com → 5.6.7.8  (next query returns 5.6.7.8 first)

Geo DNS: Return different IPs based on requester's location
  US users  → us-east.api.example.com
  EU users  → eu-west.api.example.com
```

**TTL (Time to Live):** How long clients/resolvers cache the DNS answer.
- Short TTL (60s): Fast failover, more DNS traffic
- Long TTL (3600s): Fewer lookups, slow failover

---

## 14. Proxies — Forward & Reverse

### Forward Proxy

Sits between client and internet. The server sees the proxy's IP, not the client's.

```mermaid
graph LR
    Client["Client"] --> FP["Forward Proxy"]
    FP --> Internet["Internet / Server"]
    style FP fill:#1a73e8,color:#fff
```

**Use cases:** VPNs, corporate firewalls, content filtering, anonymization.

### Reverse Proxy

Sits in front of servers. The client sees the proxy's IP, not the backend server's.

```mermaid
graph LR
    Internet["Internet / Client"] --> RP["Reverse Proxy\n(NGINX / Traefik)"]
    RP --> S1["Server 1"]
    RP --> S2["Server 2"]
    RP --> S3["Server 3"]
    style RP fill:#0d7a0d,color:#fff
```

**Use cases:** Load balancing, SSL termination, caching, compression, DDoS protection, hiding backend topology.

| | Forward Proxy | Reverse Proxy |
|---|---|---|
| Hides | Client identity | Server identity |
| Protects | Clients | Servers |
| Used by | Clients (VPN, corporate) | Servers (NGINX, CDN) |
| Examples | Squid, corporate firewalls | NGINX, HAProxy, Traefik |

---

## 15. API Gateway

A single entry point that handles cross-cutting concerns for all backend services.

```mermaid
graph TD
    Client["Client"] --> GW["API Gateway"]
    GW --> |"Auth check"| A["Auth Service"]
    GW --> |"Route /users"| US["User Service"]
    GW --> |"Route /orders"| OS["Order Service"]
    GW --> |"Route /payments"| PS["Payment Service"]
    style GW fill:#1a73e8,color:#fff
```

### What an API Gateway Does

```
Authentication & Authorization   → Validate JWT, call auth service
Rate Limiting                    → Per-key, per-user, per-IP limits
SSL Termination                  → Decrypt HTTPS, forward HTTP internally
Request Routing                  → Route based on path, headers, method
Request/Response Transformation  → Translate between protocols
Load Balancing                   → Across service instances
Caching                          → Cache GET responses
Logging & Tracing                → Centralized request log, trace ID injection
Circuit Breaking                 → Fail fast when upstream is down
```

**Examples:** AWS API Gateway, Kong, NGINX, Envoy, Traefik.

| Pros | Cons |
|---|---|
| Single entry point (simplifies clients) | SPOF if not HA |
| Centralized security | Adds latency (one extra hop) |
| Simplifies microservices | Can become a bottleneck |
| Decouples client from services | Operational overhead |

---

## 16. Rate Limiting

Controls how many requests a client can make in a time window.

### Algorithms

#### Token Bucket

```mermaid
graph LR
    Refill["Token Refill\n(rate R/sec)"] --> Bucket["Bucket\n(capacity C)"]
    Bucket --> |"token available"| Allow["Allow Request"]
    Bucket --> |"empty"| Deny["Deny (429)"]
```

```
Bucket capacity C tokens, refills at rate R tokens/second
Each request consumes 1 token
Allows bursts up to C, then throttles to R/sec long-term
→ Most common in practice (AWS, Stripe use this)
```

#### Leaky Bucket

```
Requests enter a queue, processed at fixed rate R
Queue size = bucket capacity
If queue full → drop request
→ Smooths out bursts into constant output rate
→ Good for rate-shaping outbound traffic
```

#### Fixed Window Counter

```
Count requests in windows [0:00-1:00], [1:00-2:00], etc.
If count > limit → reject
Problem: Spike at window boundary (allow 2x limit in 1 second straddling windows)
```

#### Sliding Window Log

```
Keep timestamps of all requests in a sorted set
On each request: remove timestamps older than window, count remaining
If count >= limit → reject
→ Most accurate, uses O(limit) memory per user
```

#### Sliding Window Counter

```
Hybrid: current window count + (previous window count × overlap ratio)
→ Approximation, memory efficient
→ Used by Redis-based rate limiters
```

### Rate Limiting in Distributed Systems

```
Challenge: Multiple API servers each have their own counter
Solution:  Centralized counter in Redis using atomic INCR + EXPIRE
           Or: Redis Sorted Sets for sliding window logs

INCR rate_limit:{user_id}:{window}
EXPIRE rate_limit:{user_id}:{window} 60
```

| Pros | Cons |
|---|---|
| Protects against DDoS, abuse | Legitimate users can be blocked |
| Fair usage across users | Race conditions in distributed counting |
| Enables tiered pricing | Redis becomes critical dependency |

---

## 17. Microservices vs Monolith

### Monolith

Single deployable unit containing all functionality.

```mermaid
graph TD
    App["Monolith Application"]
    App --> UI["UI Layer"]
    App --> BL["Business Logic\n(Users, Orders, Payments, Notifications)"]
    App --> DAL["Data Access Layer"]
    DAL --> DB["Single Database"]
    style App fill:#555,color:#fff
```

| Pros | Cons |
|---|---|
| Simple to develop and deploy | Scales as a unit (can't scale only hot component) |
| Easy local development | Single bug can bring down entire app |
| Low latency (in-process calls) | Tech stack is locked in |
| Transactional consistency | Large codebase → slow CI/CD |
| No distributed systems complexity | Deployment coupling |

**Use When:** Early-stage startup, small team, simple domain.

### Microservices

System decomposed into small, independently deployable services.

```mermaid
graph TD
    GW["API Gateway"] --> US["User Service\n(own DB)"]
    GW --> OS["Order Service\n(own DB)"]
    GW --> PS["Payment Service\n(own DB)"]
    GW --> NS["Notification Service"]
    OS --> MQ["Kafka"]
    MQ --> PS
    MQ --> NS
    style GW fill:#1a73e8,color:#fff
    style MQ fill:#b8460b,color:#fff
```

| Pros | Cons |
|---|---|
| Independent deployment per service | Network latency between services |
| Independent scaling | Distributed transactions are hard |
| Tech freedom per service | Operational complexity (K8s, service mesh) |
| Fault isolation | Testing across services is difficult |
| Clear ownership per team | Data duplication for decoupling |

**Use When:** Large teams, different scaling needs per component, mature organization.

### Service Decomposition Strategies

```
By Domain (DDD):       User service, Order service, Payment service
By Volatility:         Frequently changing logic in its own service
By Team Structure:     Conway's Law — architecture mirrors org structure
By Data Access Pattern: Write-heavy service vs read-heavy service
```

---

## 18. Service Discovery

In microservices, services need to find each other dynamically (IPs change with auto-scaling).

```mermaid
graph LR
    SR["Service Registry\n(Consul / Eureka)"]
    OS["Order Service"] -- "register on start" --> SR
    US["User Service"] -- "register on start" --> SR
    PS["Payment Service"] -- "register on start" --> SR
    Client["API Gateway"] -- "lookup order-service" --> SR
    SR -- "return 10.0.1.5:8080" --> Client
    Client --> OS
    style SR fill:#1a73e8,color:#fff
```

### Client-Side vs Server-Side Discovery

```
Client-Side Discovery:
  Client queries registry, picks an instance, calls it directly
  → Client implements load balancing
  → Example: Netflix Eureka + Ribbon

Server-Side Discovery:
  Client calls load balancer, LB queries registry
  → Simpler client, LB handles discovery
  → Example: Kubernetes service + kube-proxy
```

**Examples:** Consul, Kubernetes DNS, etcd, Netflix Eureka, AWS Cloud Map.

---

## 19. Service Mesh

Infrastructure layer that handles service-to-service communication (sidecar proxy pattern).

```mermaid
graph LR
    SA["Service A\nApp Container"]
    SB["Service B\nApp Container"]
    ProxyA["Sidecar Proxy\n(Envoy)"]
    ProxyB["Sidecar Proxy\n(Envoy)"]
    CP["Control Plane\n(Istio / Linkerd)"]

    SA <--> ProxyA
    SB <--> ProxyB
    ProxyA <--> ProxyB
    CP -.->|"config push"| ProxyA
    CP -.->|"config push"| ProxyB
    style CP fill:#1a73e8,color:#fff
```

**What a Service Mesh Provides:**

```
mTLS between services (mutual authentication, encrypted traffic)
Retries and timeouts (without code changes)
Circuit breaking
Load balancing (L7)
Distributed tracing (automatically injected trace headers)
Traffic splitting (canary deployments, A/B testing)
Observability (metrics per service-to-service communication)
```

**Examples:** Istio, Linkerd, Consul Connect, AWS App Mesh.

| Pros | Cons |
|---|---|
| Zero-trust security with mTLS | Significant operational complexity |
| Observability without code changes | Sidecar adds CPU/memory overhead |
| Traffic control without deploys | Steep learning curve (Istio) |

---

## 20. Distributed Transactions

When a single business operation spans multiple services or databases.

### Problem

```
Create Order = {
  Deduct inventory (Service A)
  Charge payment (Service B)
  Send confirmation (Service C)
}
→ If Service B fails after A succeeds, we have inconsistency
```

### Two-Phase Commit (2PC)

```mermaid
sequenceDiagram
    participant Coord as Coordinator
    participant A as Service A
    participant B as Service B

    Coord->>A: PREPARE
    Coord->>B: PREPARE
    A-->>Coord: READY
    B-->>Coord: READY
    Coord->>A: COMMIT
    Coord->>B: COMMIT
    A-->>Coord: DONE
    B-->>Coord: DONE
```

```
Phase 1 (Prepare): Coordinator asks all participants if they can commit
Phase 2 (Commit):  If all say YES → commit; if any says NO → rollback all

Pros: ACID guarantees across services
Cons: Blocking protocol — coordinator failure leaves participants locked
      Very slow for high-throughput systems
Use: Rarely in modern microservices, used in RDBMS internal XA transactions
```

### Saga Pattern (Preferred for Microservices)

Break the distributed transaction into a sequence of local transactions, each with a compensating transaction for rollback.

```mermaid
sequenceDiagram
    participant Order as Order Service
    participant Payment as Payment Service
    participant Inventory as Inventory Service
    participant Notify as Notification Service

    Order->>Payment: charge_payment
    Payment-->>Order: payment_success
    Order->>Inventory: reserve_items
    Inventory-->>Order: reservation_failed
    Order->>Payment: refund_payment (compensate)
    Payment-->>Order: refund_success
```

**Choreography Saga:**
```
Services emit events and react to each other's events
No central coordinator
→ Loose coupling, but complex to trace/debug
```

**Orchestration Saga:**
```
A central orchestrator tells each service what to do
→ Easier to trace, easier to implement compensations
→ Orchestrator can be a SPOF
```

| | 2PC | Saga |
|---|---|---|
| Consistency | Strong (ACID) | Eventual |
| Performance | Slow (blocking) | Fast (async) |
| Failure handling | Automatic rollback | Manual compensation |
| Use case | Database-level | Microservices |

---

## 21. Event Sourcing & CQRS

### Event Sourcing

Instead of storing current state, store the sequence of events that led to that state.

```
Traditional:
  User table: { id: 123, balance: $950 }
  (Lost history — how did we get to $950?)

Event Sourcing:
  Events:
    AccountCreated    { balance: $1000 }
    MoneyDebited      { amount: $50 }
  Current state = replay all events = $950
```

```
Pros:
  ✅ Complete audit log (financial, compliance)
  ✅ Replay events to rebuild state or debug bugs
  ✅ Time travel — reconstruct state at any point in time
  ✅ Natural integration with event-driven architecture

Cons:
  ❌ Query complexity (must aggregate events to get current state)
  ❌ Event schema evolution is tricky
  ❌ Storage grows forever (use snapshots to mitigate)
```

### CQRS (Command Query Responsibility Segregation)

Separate the write model (commands) from the read model (queries).

```mermaid
graph LR
    Client["Client"]
    CW["Command Handler\n(Write)"]
    WDB["Write DB\n(Normalized)"]
    CQ["Query Handler\n(Read)"]
    RDB["Read DB\n(Denormalized / View)"]
    EB["Event Bus"]

    Client -- "POST /orders" --> CW
    CW --> WDB
    WDB --> EB
    EB --> RDB
    Client -- "GET /orders" --> CQ
    CQ --> RDB
    style EB fill:#b8460b,color:#fff
```

```
Write side: Optimized for writes, normalized, ACID transactions
Read side:  Optimized for specific queries, denormalized, can be eventually consistent

Pros:
  ✅ Read and write models optimized independently
  ✅ Read side can be scaled independently (read replicas)
  ✅ Multiple read models for different client needs

Cons:
  ❌ Eventual consistency between write and read sides
  ❌ Complexity: two models, synchronization logic
  ❌ Overkill for simple CRUD apps
```

---

## 22. Consistency Models

How up-to-date is the data a client reads?

```
Strongest                                            Weakest
    |                                                   |
    v                                                   v
Linearizable → Sequential → Causal → Read-your-write → Eventual
```

| Model | Description | Latency | Use Case |
|---|---|---|---|
| **Linearizable** (Strong) | Every read reflects the most recent write | High | Banking, leader election |
| **Sequential** | All operations appear in a consistent order, not necessarily real-time | High | Collaborative editors |
| **Causal** | Causally related operations are seen in order | Medium | Social feed, comments |
| **Read-your-own-write** | Client always reads its own writes | Medium | User profile updates |
| **Eventual** | All replicas will converge eventually | Low | DNS, shopping carts, likes |

---

## 23. Availability Patterns

### Active-Passive (Hot Standby)

```mermaid
graph LR
    LB["Load Balancer"]
    A["Active Server\n(serving traffic)"]
    P["Passive / Standby\n(idle, ready)"]
    LB --> A
    LB -.-> |"if A fails"| P
    style A fill:#0d7a0d,color:#fff
    style P fill:#555,color:#fff
```

```
Pros: Simple, clear state, no split-brain
Cons: Passive node is wasted resources; failover takes time (seconds to minutes)
Use: Databases, stateful services
```

### Active-Active

```mermaid
graph LR
    LB["Load Balancer"]
    A["Active Server 1\n(serving traffic)"]
    B["Active Server 2\n(serving traffic)"]
    LB --> A
    LB --> B
    style A fill:#0d7a0d,color:#fff
    style B fill:#0d7a0d,color:#fff
```

```
Pros: Full utilization of resources, instant failover
Cons: Requires stateless apps or shared state; conflict resolution for writes
Use: Stateless web servers, API servers
```

### Availability Math

```
Availability = uptime / (uptime + downtime)

99%    = 3.65 days downtime/year      (2 nines)
99.9%  = 8.7 hours downtime/year      (3 nines)
99.99% = 52 minutes downtime/year     (4 nines)
99.999%= 5.2 minutes downtime/year    (5 nines)

Series (A then B): A × B           = lower availability
Parallel (A or B): 1 - (1-A)(1-B)  = higher availability

Example: Two 99.9% servers in parallel: 1 - (0.001 × 0.001) = 99.9999%
```

---

## 24. Circuit Breaker, Retry & Backoff

### Circuit Breaker

Prevents a service from hammering a failing downstream.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : failure_rate > threshold
    Open --> HalfOpen : after timeout (e.g. 30s)
    HalfOpen --> Closed : test requests succeed
    HalfOpen --> Open : test requests fail
```

```
CLOSED:    Normal. Requests pass through. Track failures.
OPEN:      Fail fast. No requests sent. Return error immediately.
HALF-OPEN: Let a few test requests through. If OK → CLOSED. If fail → OPEN.

Threshold: e.g., 50% failure rate in 60 seconds → open the circuit
Timeout:   e.g., 30 seconds in OPEN before trying HALF-OPEN
```

### Retry with Exponential Backoff + Jitter

```
Retry 1: wait 1s
Retry 2: wait 2s
Retry 3: wait 4s
Retry 4: wait 8s
+ Jitter: add random(0, 1s) to prevent synchronized retries (thundering herd)

Max retries: 3-5 (don't retry forever)
Only retry idempotent operations or operations with idempotency keys
```

### Timeout

```
Always set timeouts. Without them, one slow service hangs your thread pool.
  Connection timeout: How long to wait to establish connection (e.g., 2s)
  Read timeout:       How long to wait for response (e.g., 5s)
  Circuit breaker trip: After N timeouts, open circuit
```

---

## 25. Idempotency

An operation is idempotent if calling it multiple times produces the same result.

```
Idempotent:     GET, PUT, DELETE (same result no matter how many times)
Not idempotent: POST (creates new resource each time)
```

### Idempotency Keys for Non-Idempotent Operations

```
Client sends: POST /payments
              Idempotency-Key: uuid-123-abc

Server logic:
  1. Check: has key "uuid-123-abc" been processed?
  2. If YES: return stored response (don't process again)
  3. If NO:  process, store result with key, return result

Storage: Redis with TTL (24h), or DB table

This makes POST payments safe to retry — no double charges!
```

Used heavily by: Stripe, Twilio, Braintree.

---

## 26. Real-time Communication

### Short Polling

```
Client polls server every N seconds
GET /messages?since=lastTimestamp  (every 5 seconds)

Pros: Simple, stateless, works everywhere
Cons: Latency = polling interval; wasteful HTTP overhead
Use: Infrequent updates, simple dashboards
```

### Long Polling

```
Client makes request, server holds it open until data is available
Then responds, client immediately makes new request

Pros: Near-real-time, no persistent connection needed
Cons: Server holds threads; not truly bidirectional
Use: Notifications, older chat apps
```

### Server-Sent Events (SSE)

```
Persistent HTTP connection. Server pushes events to client.
Only server → client (one-way).
Auto-reconnect built into browser EventSource API.

Pros: Native browser support, simple, over HTTP
Cons: One-way only; multiplexing issues with HTTP/1.1
Use: Live feeds, dashboards, progress updates
```

### WebSockets

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Client->>Server: HTTP Upgrade Request
    Server-->>Client: 101 Switching Protocols
    Client->>Server: message (frame)
    Server->>Client: message (frame)
    Server->>Client: message (frame)
    Client->>Server: message (frame)
    Note over Client,Server: Persistent bi-directional connection
```

```
Full-duplex, persistent TCP connection.
Both client and server can send at any time.
Low overhead per message (no HTTP headers after handshake).

Pros: True real-time, low latency, bi-directional
Cons: Stateful connections (complicates LB), harder to scale
Use: Chat, multiplayer games, live collaboration, trading platforms
```

### Comparison

| | Polling | Long Poll | SSE | WebSocket |
|---|---|---|---|---|
| Direction | Pull | Pull | Push | Both |
| Real-time | ❌ | ≈ | ✅ | ✅ |
| Overhead | High | Medium | Low | Very Low |
| Scale | Easy | Medium | Medium | Hard |
| Browser support | ✅ | ✅ | ✅ | ✅ |

---

## 27. Storage Types

| Type | Description | Access Pattern | Examples | Use Case |
|---|---|---|---|---|
| **Block Storage** | Raw blocks, like a virtual hard disk | Byte-level random I/O | AWS EBS, GCP Persistent Disk | Databases, VMs, OS volumes |
| **File Storage** | Hierarchical file system | File-level (NFS, SMB) | AWS EFS, NFS, NAS | Shared file access, home directories |
| **Object Storage** | Flat namespace, key → blob, immutable | HTTP GET/PUT | AWS S3, GCS, Azure Blob | Images, videos, backups, static assets |
| **In-Memory** | RAM-resident | Sub-millisecond | Redis, Memcached | Cache, sessions, leaderboards |
| **Time-Series DB** | Optimized for timestamped data | Append, range queries | InfluxDB, TimescaleDB | Metrics, IoT sensor data |
| **Search Engine** | Inverted index for full-text | Text queries | Elasticsearch, OpenSearch | Product search, log analysis |

### Object Storage Deep Dive (S3)

```
Flat hierarchy: bucket/object-key → data
Immutable: versioning supported, but objects are replaced not mutated
Durability: 99.999999999% (11 nines) — multi-AZ replication
Consistency: Strong read-after-write consistency (S3 since 2020)
Price: ~$0.023/GB/month — cheapest storage option

Use for: User uploads, video files, database backups, data lake, static assets
Don't use for: Database storage (too slow for random access), frequently mutated data
```

---

## 28. Bloom Filters & HyperLogLog

Probabilistic data structures for solving scale problems with minimal memory.

### Bloom Filter

Answers: **"Is this element in the set?"**
- False positives possible: "Maybe yes" (small probability)
- False negatives impossible: "Definitely no" is always correct

```
Uses:
  → "Has user X seen this notification?" (avoid re-sending)
  → "Is this URL malicious?" (Google Safe Browsing)
  → "Does this username exist?" (avoid DB lookup for most cases)
  → Cache negative lookups (don't hit DB for non-existent keys)

Bit array + K hash functions
Adding element: set K bits to 1
Checking element: all K bits must be 1 (if any is 0 → definitely not in set)

Space: ~10 bits per element for 1% false positive rate
```

### HyperLogLog

Answers: **"How many unique elements are in this set?"**
Approximation with ~1-2% error using only ~12 KB of memory (vs millions of bytes for exact count).

```
Uses:
  → "How many unique visitors today?" (web analytics)
  → "How many unique IPs hit this endpoint?"
  → "How many distinct items in this stream?"

Redis: PFADD, PFCOUNT commands built-in
```

---

## 29. Unique ID Generation

IDs must be **globally unique**, **scalable**, and ideally **sortable**.

### Options Comparison

| Method | Uniqueness | Sortable | Distributed-Safe | Notes |
|---|---|---|---|---|
| Auto-increment DB | Only within DB | ✅ | ❌ | Not distributed |
| UUID v4 | Global | ❌ (random) | ✅ | Random → bad for B-tree index |
| UUID v7 | Global | ✅ | ✅ | Timestamp-prefixed — recommended |
| Twitter Snowflake | Global | ✅ | ✅ | 64-bit, popular |
| ULID | Global | ✅ | ✅ | URL-safe, lexicographic |

### Twitter Snowflake (Most Common in Interviews)

```
64-bit integer:
  [1 bit sign][41 bits timestamp][5 bits datacenter][5 bits machine][12 bits sequence]

  Timestamp: ms since custom epoch → 69 years
  Datacenter: 32 datacenters
  Machine:    32 machines per datacenter
  Sequence:   4096 IDs per millisecond per machine

Total: 32 × 32 × 4096 = 4.2 million IDs/ms globally → 4.2 billion/sec
```

```mermaid
graph LR
    SF["Snowflake ID Generator"]
    SF --> T["Timestamp\n41 bits"]
    SF --> D["Datacenter ID\n5 bits"]
    SF --> M["Machine ID\n5 bits"]
    SF --> S["Sequence\n12 bits"]
```

**Clock skew problem:** If machine clock goes backward, IDs may collide. Solution: Wait until clock catches up, or use NTP with guards.

---

## 30. Observability — Metrics, Logs, Traces

You can't fix what you can't see. The three pillars of observability:

```mermaid
graph TD
    O["Observability"]
    M["📊 Metrics\n(What is happening?)"]
    L["📋 Logs\n(What happened exactly?)"]
    T["🔍 Traces\n(Where did it happen?)"]
    O --> M
    O --> L
    O --> T
```

### Metrics

Numerical measurements over time.

```
Types:
  Counter:    Monotonically increasing (requests_total, errors_total)
  Gauge:      Can go up or down (active_connections, queue_depth)
  Histogram:  Distribution of values (request_latency_ms — p50, p95, p99)
  Summary:    Pre-computed quantiles

Key metrics to monitor (RED method):
  Rate:    Requests per second
  Errors:  Error rate (%)
  Duration: p50 / p95 / p99 latency

Tools: Prometheus + Grafana, Datadog, AWS CloudWatch
```

### Logs

Timestamped, immutable record of events.

```json
{
  "timestamp": "2024-01-15T10:30:00.123Z",
  "level": "ERROR",
  "service": "payment-service",
  "trace_id": "abc123",
  "user_id": "usr_456",
  "event": "payment_failed",
  "reason": "CARD_DECLINED",
  "duration_ms": 234
}
```

```
Structured logging (JSON) > unstructured text logging
Centralize logs: ELK Stack (Elasticsearch + Logstash + Kibana), Datadog, Splunk, Loki
Never log: passwords, tokens, card numbers, PII
```

### Distributed Tracing

Track a single request across multiple services.

```
Request enters system → assigned Trace ID
Each service adds Span with timing + metadata
Result: A complete picture of where time was spent

GET /orders → [API Gateway 5ms] → [Order Service 45ms] → [DB Query 40ms]

Tools: Jaeger, Zipkin, AWS X-Ray, OpenTelemetry (vendor-neutral standard)
```

### Alerting

```
Page immediately (PagerDuty):
  → Error rate > 5% for 5 minutes
  → p99 latency > 2s
  → Service down (health check failing)

Alert (Slack/Email):
  → Error rate > 1%
  → Disk usage > 80%
  → Queue depth > 10K messages

SLI / SLO / SLA:
  SLI (Indicator): Actual measured metric (p99 latency = 250ms)
  SLO (Objective): Target (p99 latency < 500ms)
  SLA (Agreement): Contract with consequence (99.99% uptime or SLA credits)
  Error Budget:    Allowed downtime before SLO is violated
```

---

## Quick Concept Reference

```
WHEN TO USE WHAT:

SQL:           Transactions, relationships, complex queries
NoSQL (Doc):   Flexible schema, nested data, product catalog
NoSQL (KV):    Cache, sessions, leaderboards
NoSQL (Wide):  Time-series, massive writes, user activity
Kafka:         Event streaming, audit log, fan-out, replay
RabbitMQ/SQS:  Simple task queues, at-most-once processing
Redis:         Cache, pub/sub, rate limiting, distributed lock
Elasticsearch: Full-text search, log analytics
S3:            File/image/video storage, backups
CDN:           Static assets, public GET responses
WebSocket:     Chat, live data, multiplayer
SSE:           Feed updates, dashboards (server-push only)
Bloom Filter:  "Is X in set?" with minimal memory
HyperLogLog:   "How many unique X?" with minimal memory
Snowflake ID:  Distributed unique sortable IDs
Saga:          Distributed transactions in microservices
CQRS:          Different read/write scaling needs
Event Sourcing: Full audit trail required, replay capability
Circuit Breaker: Prevent cascade failures
Consistent Hash: Distributed cache, minimize resharding cost
```

---

*Master the trade-offs, not just the definitions. Every concept is a tool — know when to pick it up.*
