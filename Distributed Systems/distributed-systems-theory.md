# Distributed Systems Theory — The Complete Guide

> **Goal:** Every foundational concept you need to reason about distributed systems in interviews and on the job. This is the *theory* layer — the "why things break" and "what's provably impossible" knowledge that separates a backend engineer from a senior backend engineer.

---

## Table of Contents

1. [What Is a Distributed System?](#1-what-is-a-distributed-system)
2. [Why Distributed Systems Are Hard — The 8 Fallacies](#2-why-distributed-systems-are-hard--the-8-fallacies)
3. [Time in Distributed Systems](#3-time-in-distributed-systems)
4. [Logical Clocks — Lamport & Vector Clocks](#4-logical-clocks--lamport--vector-clocks)
5. [CAP Theorem (Brewer's Theorem)](#5-cap-theorem-brewers-theorem)
6. [PACELC — CAP Extended](#6-pacelc--cap-extended)
7. [FLP Impossibility](#7-flp-impossibility)
8. [Consistency Models Spectrum](#8-consistency-models-spectrum)
9. [Linearizability (Strong Consistency)](#9-linearizability-strong-consistency)
10. [Sequential Consistency](#10-sequential-consistency)
11. [Causal Consistency](#11-causal-consistency)
12. [Eventual Consistency](#12-eventual-consistency)
13. [Read‑Your‑Own‑Writes & Session Guarantees](#13-readyourownwrites--session-guarantees)
14. [Consensus Problem & Algorithms (Paxos, Raft, ZAB)](#14-consensus-problem--algorithms)
15. [Raft — Step by Step](#15-raft--step-by-step)
16. [Leader Election](#16-leader-election)
17. [Replication Strategies](#17-replication-strategies)
18. [Quorum Systems (R + W > N)](#18-quorum-systems)
19. [Sloppy Quorum & Hinted Handoff](#19-sloppy-quorum--hinted-handoff)
20. [Two‑Phase Commit (2PC)](#20-twophase-commit-2pc)
21. [Three‑Phase Commit (3PC)](#21-threephase-commit-3pc)
22. [Saga Pattern (vs 2PC)](#22-saga-pattern-vs-2pc)
23. [Vector Clocks & Version Vectors](#23-vector-clocks--version-vectors)
24. [CRDTs (Conflict‑free Replicated Data Types)](#24-crdts)
25. [Gossip Protocol](#25-gossip-protocol)
26. [Failure Detection — Heartbeats, Phi Accrual](#26-failure-detection)
27. [Split Brain & Fencing](#27-split-brain--fencing)
28. [Byzantine Fault Tolerance](#28-byzantine-fault-tolerance)
29. [Idempotency in Distributed Systems](#29-idempotency-in-distributed-systems)
30. [Exactly‑Once Delivery — The Myth and Reality](#30-exactlyonce-delivery)
31. [Consistent Hashing](#31-consistent-hashing)
32. [Merkle Trees](#32-merkle-trees)
33. [Bloom Filters](#33-bloom-filters)
34. [Distributed Snapshots (Chandy‑Lamport)](#34-distributed-snapshots)
35. [MapReduce & Batch Processing Model](#35-mapreduce--batch-processing)
36. [Stream Processing Model](#36-stream-processing)
37. [The Exactly‑Once Myth Revisited (Kafka, Flink)](#37-the-exactlyonce-myth-revisited)
38. [Real‑World Systems & What They Chose](#38-realworld-systems--what-they-chose)
39. [Interview Questions (with Answers)](#39-interview-questions)
40. [Cheat Sheet](#40-cheat-sheet)

---

## 1. What Is a Distributed System?

> A distributed system is a system where **failure of a computer you didn't even know existed can render your own computer unusable.** — Leslie Lamport

A collection of independent computers that appear to the user as a single coherent system.

### Properties
- **No shared memory** — nodes communicate only via messages (network).
- **No global clock** — each node has its own clock; they drift.
- **Partial failure** — some nodes fail while others work fine.
- **Concurrency** — events happen simultaneously; no single ordering.

### Why we build them
- **Scalability** — one machine can't handle the load.
- **Availability** — if one machine dies, others serve.
- **Latency** — serve users near them (geo‑distribution).
- **Fault tolerance** — survive failures.

### Why they're hard
- Network is unreliable.
- Clocks are unreliable.
- Nodes crash.
- You **cannot** have everything: must trade off consistency, availability, and partition tolerance.

---

## 2. Why Distributed Systems Are Hard — The 8 Fallacies

Peter Deutsch's fallacies — assumptions programmers wrongly make:

| # | Fallacy | Reality |
|---|---------|---------|
| 1 | **The network is reliable** | Packets get lost, reordered, duplicated; cables get cut |
| 2 | **Latency is zero** | Cross‑AZ: 1–2ms; cross‑region: 50–200ms; cross‑ocean: 100–300ms |
| 3 | **Bandwidth is infinite** | Saturated links, noisy neighbors, egress limits |
| 4 | **The network is secure** | Anyone on the wire can intercept, modify, replay |
| 5 | **Topology doesn't change** | Nodes come/go, routes change, DNS updates |
| 6 | **There is one administrator** | Multiple teams, multiple clouds, multiple policies |
| 7 | **Transport cost is zero** | Serialization, compression, TLS overhead, cloud egress bills |
| 8 | **The network is homogeneous** | Different OSes, libraries, protocols, versions |

Every distributed systems design mistake traces back to violating one of these.

---

## 3. Time in Distributed Systems

### Why time is a problem
- Physical clocks drift (~200µs/sec without NTP).
- NTP synchronizes to ~1–50ms accuracy — not good enough for ordering events.
- **Two events happening 1ms apart on different machines — which was first?** You can't know from wall clocks alone.
- GPS‑synced clocks (Google TrueTime) give bounded uncertainty (~7ms) — but most of us don't have access.

### Implications
- You **cannot rely on timestamps for ordering** in a distributed system (unless you have TrueTime‑like guarantees).
- Use **logical clocks** instead.

### Wall clock vs Monotonic clock
- **Wall clock** (`System.currentTimeMillis()`) — can jump backward on NTP correction. Never use for measuring durations.
- **Monotonic clock** (`System.nanoTime()`) — always moves forward. Use for durations/timeouts.

---

## 4. Logical Clocks — Lamport & Vector Clocks

### Lamport Timestamps
Leslie Lamport, 1978.

**Rules:**
1. Before any event, increment your counter: `C = C + 1`.
2. When sending a message, attach your counter.
3. When receiving a message: `C = max(C, received_C) + 1`.

**What it gives you:**
- If event A **happened before** event B → `L(A) < L(B)`.
- But the **converse is false**: `L(A) < L(B)` does NOT mean A happened before B (could be concurrent).

**What it doesn't give you:** detection of concurrency.

### Vector Clocks
Each node maintains a **vector** of counters, one per node.

```
3 nodes: A, B, C

A sends msg to B:
  A's clock: [A:2, B:0, C:0]  → attached to message
  B receives: B's clock was [A:0, B:3, C:1]
  B updates: [max(2,0), max(0,3)+1, max(0,1)] = [A:2, B:4, C:1]
```

**What it gives you:**
- Detect **causality**: if V1 ≤ V2 component‑wise → V1 happened before V2.
- Detect **concurrency**: if neither V1 ≤ V2 nor V2 ≤ V1 → concurrent → **conflict**.

**Used by:** Amazon Dynamo (original paper), Riak.

**Trade‑off:** Vector size = number of nodes. At millions of clients → impractical. Use **version vectors** (per replica, not per client).

---

## 5. CAP Theorem (Brewer's Theorem)

**In a distributed system, when a network partition occurs, you must choose between Consistency and Availability.**

```
C — Consistency:          Every read returns the most recent write (linearizable).
A — Availability:         Every request receives a non-error response (may be stale).
P — Partition Tolerance:  System continues despite network splits between nodes.
```

### The real insight
- Network partitions **will happen** (servers crash, cables cut, clouds have outages). You can't choose to not have P.
- So the choice is **CP or AP** during a partition.
- **When there's no partition**, you can have both C and A — that's the normal case.

| | During partition | Examples |
|---|---|---|
| **CP** | Reject writes/reads if unsure (sacrifice availability) | ZooKeeper, etcd, HBase, MongoDB (default), Spanner |
| **AP** | Accept writes/reads everywhere (sacrifice consistency) | Cassandra, DynamoDB, CouchDB, Riak |

### Common misunderstandings (interview traps)
1. CAP is about **network partitions**, not normal operation.
2. Consistency here means **linearizability** specifically — not ACID consistency.
3. You don't "pick 2 of 3" — you pick how to behave during failures.
4. Many real systems let you **tune** the trade‑off (Cassandra: adjust R/W quorum).

---

## 6. PACELC — CAP Extended

CAP only talks about partition behavior. What about **normal operation**?

```
If Partition (P):   choose Availability (A) or Consistency (C)
Else (E):           choose Latency (L) or Consistency (C)
```

Even without a partition, strong consistency **costs latency** (must wait for quorum ack).

| System | P → | E → |
|--------|-----|------|
| DynamoDB | A (available) | L (low latency, eventual) |
| Cassandra | A | L |
| MongoDB (default) | C (rejects uncertain) | C (read from primary) |
| Spanner | C | C (but with TrueTime → lower latency penalty) |
| Postgres (single) | N/A | C |

> **In interviews:** PACELC shows you understand that trade‑offs exist even when nothing is broken.

---

## 7. FLP Impossibility

**Fischer, Lynch, Patterson (1985):**

> In an **asynchronous** distributed system where even **one process can crash**, there is **no deterministic consensus algorithm** that is guaranteed to terminate.

### What this means
- You **cannot** guarantee consensus (agreement on a value) in bounded time if even one node might crash and messages can be delayed arbitrarily.
- This is a **theoretical impossibility result**.

### How real systems work despite FLP
1. **Randomization** — algorithms like Ben‑Or use random coin flips → terminate with probability 1.
2. **Partial synchrony assumption** — assume the network is eventually timely (Raft, Paxos assume this). If the assumption holds, they terminate. If not, they're safe but may not terminate.
3. **Failure detectors** — timeouts act as (imperfect) failure detectors, breaking the pure async assumption.

> **Interview one‑liner:** "FLP says deterministic consensus is impossible in pure async with crash faults. Practical systems like Raft assume partial synchrony and use timeouts to circumvent FLP."

---

## 8. Consistency Models Spectrum

From strongest to weakest:

```
Strongest ───────────────────────────────────── Weakest
    │                                               │
    ▼                                               ▼
Linearizable → Sequential → Causal → RYOW → Monotonic → Eventual
```

Each weaker model allows more concurrency, lower latency, higher availability — but more surprising behavior for clients.

---

## 9. Linearizability (Strong Consistency)

The gold standard.

> Every operation appears to take effect **atomically** at some point between its invocation and completion. All operations form a single global total order consistent with real‑time.

### What it means practically
- If write W completes before read R starts, R **must** see W.
- As if there's a single copy of the data, even across replicas.

### Cost
- Requires coordination (quorum ack, leader‑based writes).
- **Higher latency** — especially cross‑region.

### Where used
- Leader election (ZooKeeper, etcd).
- Distributed locks.
- Financial transactions.
- Google Spanner (using TrueTime).

### Not linearizable ≠ broken
Most apps tolerate eventual consistency for most operations (social feeds, analytics, search).

---

## 10. Sequential Consistency

Weaker than linearizable.

> All operations appear in **some** sequential order that is consistent with the **program order** of each process. But not necessarily consistent with real‑time wall‑clock order.

Difference from linearizable: two clients may disagree on which write came first, as long as both see a consistent ordering.

---

## 11. Causal Consistency

> If operation A **causally precedes** B (A's result influenced B), then everyone sees A before B. Concurrent operations may be seen in any order.

### Example
```
Alice posts: "Anyone free for lunch?"       (event A)
Bob reads Alice's post, replies: "I am!"     (event B, caused by A)

Causal consistency guarantees: everyone sees A before B.
But Carol's independent post "Nice weather" can appear anywhere.
```

### Implementation
- **Vector clocks** or **dependency tracking**.
- Used by: MongoDB causal sessions, COPS, Eiger.

---

## 12. Eventual Consistency

The weakest useful model.

> If no new updates are made, **eventually** all replicas will converge to the same value.

- **No bound on "eventually"** — could be milliseconds, could be minutes.
- Reads may return stale data.
- Writes may conflict → need **conflict resolution** (LWW, merge function, CRDT).

### Used everywhere
- DNS (TTL‑based propagation).
- CDN cache invalidation.
- DynamoDB (default reads).
- Cassandra (default reads).
- Social media like/follower counts.

---

## 13. Read‑Your‑Own‑Writes & Session Guarantees

Weaker than causal but stronger than eventual. Often the **minimum** acceptable for user‑facing apps.

### Read‑Your‑Own‑Writes (RYOW)
After a write, the **same client** always sees its own write (but others may not yet).

**Implementation:**
- Route reads to the same replica that accepted the write (sticky sessions).
- Read from leader for N seconds after a write.
- Track write timestamp; only accept reads from replicas >= that timestamp.

### Monotonic Reads
Once you've read version X, you'll never read an older version.
**Implementation:** always read from the same replica.

### Monotonic Writes
Your writes are applied in the order you submitted them.

### Writes Follow Reads
If you read X and then write Y (influenced by X), Y is ordered after X.

---

## 14. Consensus Problem & Algorithms

### What is consensus?
N nodes must **agree on a single value**, even if some nodes crash.

### Properties of a correct consensus algorithm
1. **Agreement** — all non‑faulty nodes decide the same value.
2. **Validity** — the decided value was proposed by some node.
3. **Termination** — every non‑faulty node eventually decides (FLP says this is impossible in pure async — we assume partial synchrony).

### The Big Three

| Algorithm | Year | Used by | Notes |
|---|---|---|---|
| **Paxos** | 1989 (Lamport) | Google Chubby, Spanner | Famously hard to understand and implement |
| **Raft** | 2013 (Ongaro) | etcd, Consul, CockroachDB, TiKV | Designed for understandability |
| **ZAB** | 2008 | Apache ZooKeeper | Optimized for ZooKeeper's workload |

**In interviews, know Raft. Mention Paxos as historical context.**

---

## 15. Raft — Step by Step

### Roles
- **Leader** — handles all client requests, replicates log entries.
- **Follower** — passive; receives log entries from leader, votes in elections.
- **Candidate** — follower that timed out and starts an election.

### Three sub‑problems

#### 1. Leader Election
```
1. Follower's election timeout fires (no heartbeat from leader).
2. Follower becomes Candidate, increments term, votes for itself.
3. Candidate sends RequestVote RPC to all other nodes.
4. Node votes YES if:
   - Candidate's term ≥ node's current term.
   - Node hasn't voted for someone else in this term.
   - Candidate's log is at least as up-to-date.
5. Candidate with majority of votes → becomes Leader.
6. Leader sends periodic heartbeats (empty AppendEntries) to prevent new elections.
```

**Randomized timeout** (150–300ms) prevents split votes (two candidates simultaneously).

#### 2. Log Replication
```
1. Client sends write to Leader.
2. Leader appends to its log (uncommitted).
3. Leader sends AppendEntries RPC to all Followers with the new entry.
4. Followers append to their logs, respond ACK.
5. Leader receives ACK from majority (quorum) → entry is COMMITTED.
6. Leader applies to state machine, responds to client.
7. Followers learn of commit in next heartbeat → apply locally.
```

**Log matching:** if two logs contain an entry with the same index and term, all preceding entries are identical. This ensures consistency.

#### 3. Safety
- Once a log entry is committed, it will never be lost (it's on a majority of nodes).
- A new leader must have **all committed entries** (ensured by the "up‑to‑date" check in elections).
- **At most one leader per term** (term is a monotonically increasing counter).

### Cluster membership changes
Adding/removing nodes is handled via **joint consensus** or single‑node changes to avoid split brain during reconfiguration.

---

## 16. Leader Election

Beyond Raft — general‑purpose approaches:

| Approach | How | Used by |
|---|---|---|
| **Raft‑based** | Consensus protocol elects leader | etcd, Consul, CockroachDB |
| **ZooKeeper‑based** | Ephemeral node + watch; first creator is leader | Kafka (pre‑KRaft), HBase, Hadoop |
| **etcd lease** | Acquire a lease (TTL lock); holder is leader | K8s controller manager |
| **Redis Redlock** | Acquire lock on N/2+1 Redis nodes | Non‑critical leader election |
| **Bully algorithm** | Highest‑ID node becomes leader | Simple but slow |

### Fencing tokens
When leader A's lease expires and leader B takes over, A might not know yet (network delay). A continues writing → **split brain**.

**Fix:** Each lease issuance includes a monotonically increasing **fencing token**. Storage rejects writes with old tokens.

```
Leader A: token = 5 → writes accepted
Leader B: token = 6 → writes accepted
Leader A (zombie): token = 5 → REJECTED (token too old)
```

---

## 17. Replication Strategies

### Single‑Leader (Primary‑Replica)
- One node (leader) accepts writes; replicas receive copies.
- ✅ Simple, strong consistency possible. ❌ Write bottleneck, failover complexity.
- Used by: PostgreSQL, MySQL, MongoDB, Redis.

### Multi‑Leader
- Multiple nodes accept writes; replicate to each other.
- ✅ Multi‑datacenter writes without cross‑DC latency. ❌ **Conflict resolution** is the hard part.
- Used by: CockroachDB, Cassandra (technically leaderless), DynamoDB Global Tables, Google Docs.

### Leaderless (Dynamo‑style)
- Any node accepts reads and writes.
- Client writes to N replicas; reads from N replicas; quorum decides current value.
- ❌ Conflict resolution, read repair, anti‑entropy.
- Used by: Cassandra, DynamoDB, Riak, Voldemort.

### Synchronous vs Asynchronous Replication

| | Sync | Async | Semi‑sync |
|---|---|---|---|
| Leader waits for | All replicas ACK | No replicas | ≥1 replica ACK |
| Latency | High | Low | Medium |
| Data loss on leader crash | None | Possible (uncommitted entries) | Minimal |
| Use | Financial standby | Read scaling | Compromise |

---

## 18. Quorum Systems

For a system with **N replicas**:

```
W = number of replicas that must ACK a write
R = number of replicas that must respond to a read

If W + R > N → at least one replica overlaps → guaranteed to read latest write
              = STRONG CONSISTENCY

If W + R ≤ N → reads may miss the latest write = EVENTUAL CONSISTENCY
```

### Common configurations (N=3)

| Config | W | R | Behavior | Use |
|--------|---|---|----------|-----|
| Strong | 2 | 2 | W+R=4 > 3 → always read latest | Default for most |
| Write‑heavy | 3 | 1 | W+R=4 > 3 → strong, fast reads | Read‑optimized |
| Read‑heavy | 1 | 3 | W+R=4 > 3 → strong, fast writes but slow reads | Less common |
| Eventual | 1 | 1 | W+R=2 ≤ 3 → may read stale | High availability |

### Read Repair
On a quorum read, if replicas disagree → send the latest value to stale replicas.

### Anti‑Entropy (Merkle Tree repair)
Background process periodically compares replicas and fixes drift (see §32).

---

## 19. Sloppy Quorum & Hinted Handoff

In standard quorum: if `W` of the `N` designated replicas are unreachable, write **fails**. Bad for availability.

### Sloppy Quorum (Dynamo)
- Write to **any W nodes** that are reachable, even if they're not the "home" replicas.
- Temporary nodes hold a **hint**: "this data belongs to node X."
- When X comes back → hinted handoff: temporary node sends the data to X.

- ✅ Writes always succeed (high availability).
- ❌ Reads from the home replicas may miss the data → **no strong consistency guarantee**.
- Used by: DynamoDB, Riak, Cassandra (with `consistency level = ANY`).

---

## 20. Two‑Phase Commit (2PC)

Distributed transaction protocol to make multiple nodes agree on commit/abort.

```
Phase 1 — PREPARE:
  Coordinator → all participants: "Can you commit?"
  Each participant: writes to WAL, locks resources, responds YES/NO.

Phase 2 — COMMIT or ABORT:
  If all YES: Coordinator → "COMMIT"
  If any NO:  Coordinator → "ABORT"
  Participants execute and release locks.
```

### The fatal flaw: coordinator failure
- If coordinator crashes after sending PREPARE but before COMMIT/ABORT → participants are **stuck** holding locks, waiting forever.
- **Blocking protocol** — no progress until coordinator recovers.

### Where used
- Database XA transactions (rarely in microservices).
- Within a single RDBMS engine (internal 2PC between log and data files).
- **Not recommended for microservices** — use Saga instead.

---

## 21. Three‑Phase Commit (3PC)

Adds a **pre‑commit** phase to reduce blocking.

```
Phase 1: PREPARE (same as 2PC)
Phase 2: PRE-COMMIT (coordinator tells everyone "we will commit")
Phase 3: COMMIT
```

- If coordinator dies during pre‑commit, participants can **detect and recover** (timeout → abort or commit based on what they know).
- ❌ Doesn't work with **network partitions** (two halves can make different decisions).
- ❌ Rarely used in practice.

---

## 22. Saga Pattern (vs 2PC)

| | 2PC | Saga |
|---|---|---|
| Consistency | Strong (ACID) | Eventual (ACD — no Isolation) |
| Locking | Holds locks during entire tx | No distributed locks |
| Blocking | YES (coordinator failure) | No |
| Performance | Slow | Fast |
| Rollback | Automatic by protocol | Manual compensating transactions |
| Real‑world use | Within a single DB | Across microservices |

Saga = sequence of local transactions with compensations. See Microservices Patterns doc for full details.

---

## 23. Vector Clocks & Version Vectors

### Vector Clocks
(Covered in §4.) Track causality per node.

### Version Vectors
Like vector clocks but attached to **data items** (not events). Track which replica last wrote which version.

```
Object X:
  version: [A:3, B:2]    # A wrote 3 times, B wrote 2 times

Read by C from replicas:
  Replica 1 returns [A:3, B:2]
  Replica 2 returns [A:3, B:3]  # B wrote once more on this replica

  [A:3, B:2] < [A:3, B:3] → Replica 2 is newer → use it.

But if:
  Replica 1 returns [A:4, B:2]
  Replica 2 returns [A:3, B:3]

  Neither dominates → CONFLICT → app must resolve (merge, LWW, CRDT).
```

---

## 24. CRDTs (Conflict‑free Replicated Data Types)

Data structures that can be **merged without coordination** and always converge.

### Why
In AP systems, concurrent writes to different replicas create conflicts. CRDTs guarantee that merging any two versions always produces a correct, deterministic result — **no conflict resolution logic needed**.

### Types

| CRDT | What | Merge rule | Example |
|---|---|---|---|
| **G‑Counter** | Grow‑only counter | Max per node, sum for total | Page view counter |
| **PN‑Counter** | Increment + decrement | Two G‑Counters (pos, neg); value = pos - neg | Like/dislike count |
| **G‑Set** | Grow‑only set | Union | "Users who visited" |
| **OR‑Set** (Observed‑Remove) | Add + remove | Track add/remove with unique tags | Shopping cart items |
| **LWW‑Register** | Last‑writer‑wins by timestamp | Higher timestamp wins | User profile field |
| **LWW‑Map** | Map of LWW‑Registers | Per‑key LWW | Document fields |
| **RGA / LSEQ** | Ordered list / sequence | Position IDs ensure consistent insertion order | Collaborative text editing (Google Docs, Figma) |

### Trade‑offs
- ✅ Always merge, no coordination, AP‑friendly.
- ❌ Limited set of data types (not arbitrary SQL).
- ❌ Metadata overhead (tombstones, version vectors).
- ❌ Semantics can be surprising ("remove" in OR‑Set requires you've observed the add).

### Used by
Redis (CRDB), Riak, Automerge, Yjs (collaborative editing), SoundCloud (counters), Phoenix (Presence).

---

## 25. Gossip Protocol

Decentralized, epidemic‑style communication.

### How it works
```
Every T seconds:
  1. Node A picks K random peers.
  2. A sends its state (membership table, heartbeat counters, metadata) to those peers.
  3. Each peer merges the received state with its own.
  4. After O(log N) rounds, all N nodes have the information.
```

### Properties
- ✅ No SPOF — fully decentralized.
- ✅ Scales to thousands of nodes.
- ✅ Tolerant to node failures and network partitions.
- ❌ **Eventually consistent** — state propagates in O(log N) rounds, not instantly.
- ❌ Bandwidth cost — every node sends state periodically.

### Use cases
- **Membership / failure detection** (Cassandra, Consul, DynamoDB).
- **Metadata dissemination** (schema changes, config updates).
- **Aggregate computation** (counting, averaging across nodes).

### Protocols
- **SWIM** (Scalable Weakly‑consistent Infection‑style Membership) — used by Consul, Serf.
- **Scuttlebutt** — reconciles state by exchanging digests.

---

## 26. Failure Detection

How to know if a remote node is dead.

### Heartbeat + Timeout
- Node sends periodic "I'm alive" messages.
- If `N` heartbeats missed → mark dead.
- ❌ Binary (alive/dead); sensitive to threshold:
  - Too short → false positives (network blip ≠ dead).
  - Too long → slow detection.

### Phi Accrual Failure Detector (Cassandra)
- Instead of binary alive/dead, outputs a **suspicion level (φ)** — a continuous value.
- Based on **historical heartbeat inter‑arrival times** (models distribution).
- φ = 1 → ~10% chance node is alive. φ = 5 → ~0.001%.
- Threshold is tunable. Adapts automatically to network conditions.

### Lease‑based
- Leader holds a time‑bounded **lease** from a coordinator.
- Must renew before expiry; if not → new leader elected.
- ✅ Bounded uncertainty: if lease is 10s, a dead leader is detected within 10s.

---

## 27. Split Brain & Fencing

### Split Brain
Network partition splits a cluster into two halves. Both halves elect their own leader → two leaders accept writes → **data divergence**.

### Prevention

| Mechanism | How |
|---|---|
| **Majority quorum** | Leader must have votes from > N/2 nodes. Each half has ≤ N/2 → at most one leader. |
| **Fencing tokens** | Each new leader gets a higher token. Storage rejects writes with old tokens (zombie leader). |
| **STONITH** (Shoot The Other Node In The Head) | Hard‑fencing: power off the old leader's machine to ensure it's dead. Used in Pacemaker/Corosync clusters. |
| **Witness node** | A tiebreaker third node in a different AZ breaks the symmetry. |

---

## 28. Byzantine Fault Tolerance

### Crash faults vs Byzantine faults

| | Crash fault | Byzantine fault |
|---|---|---|
| Behavior | Node stops responding | Node sends **arbitrary/malicious** responses |
| Examples | OOM, power loss, kernel panic | Hardware corruption, compromised node, bugs |
| Tolerance | N ≥ 2F+1 nodes (Raft/Paxos) | N ≥ 3F+1 nodes (PBFT) |

### When you need BFT
- **Blockchain / distributed ledger** — untrusted participants.
- **Aerospace / nuclear** — hardware may silently corrupt data.

### When you DON'T
- **Internal datacenter** — trust your nodes, assume crash faults only. BFT is ~10× more expensive.

### Practical BFT
- **PBFT** (Practical Byzantine Fault Tolerance) — 3F+1 nodes, O(N²) messages.
- **Tendermint/HotStuff** — modern variants used in blockchains.

---

## 29. Idempotency in Distributed Systems

In distributed systems, **any message can be delivered more than once** (network retries, at‑least‑once queues). Operations must tolerate this.

### Naturally idempotent
```
SET balance = 500       ← same result regardless of how many times called
DELETE WHERE id = 123   ← deleting again is a no-op
```

### NOT naturally idempotent
```
balance = balance + 50  ← each call adds 50!
INSERT INTO orders ...  ← each call creates a new row
```

### Making non‑idempotent operations safe
1. **Idempotency key** — client generates a UUID per request. Server deduplicates by key.
2. **Database unique constraint** — `INSERT INTO events (event_id, ...) ON CONFLICT DO NOTHING`.
3. **Redis SETNX** — `SETNX idempotency:{key} 1 EX 86400`.
4. **Inbox table** — consumer writes event_id to inbox in same transaction as processing.

---

## 30. Exactly‑Once Delivery — The Myth and Reality

### The myth
"Our system delivers messages exactly once."

### The reality
In a network where messages can be lost, **exactly‑once delivery is impossible**. You can only achieve:
- **At‑most‑once** — fire and forget (may lose messages).
- **At‑least‑once** — retry until ACK (may duplicate).
- **Exactly‑once _semantics_** — at‑least‑once delivery + **idempotent processing** → the **effect** is exactly once.

### How Kafka "exactly‑once" works
1. **Producer idempotency** — each message has `(producerId, sequenceNumber)`. Broker deduplicates. Prevents producer retries from creating duplicates.
2. **Transactions** — producer wraps read‑process‑write in a transaction. Consumer offsets and output messages are committed atomically.
3. **Consumer idempotency** — the consuming application must still handle duplicates from non‑transactional sources.

> **Interview answer:** "There's no exactly‑once delivery; there's exactly‑once semantics = at‑least‑once + idempotent consumer."

---

## 31. Consistent Hashing

See System Design Concepts doc for details. Key points:

- **Why:** In hash‑based sharding, `hash(key) mod N` means adding a node remaps ~100% of keys. Consistent hashing remaps only ~K/N keys.
- **Hash ring:** nodes and keys mapped to positions on a circle. Key goes to the first node clockwise.
- **Virtual nodes:** each physical node has many positions → even distribution.
- **Used by:** DynamoDB, Cassandra, Redis Cluster, Memcached, Chord DHT.

---

## 32. Merkle Trees

A **hash tree** used to efficiently detect differences between datasets.

```
         root = hash(H1 + H2)
        /                   \
    H1 = hash(h1+h2)     H2 = hash(h3+h4)
    /          \          /          \
  h1=hash(D1)  h2=hash(D2)  h3=hash(D3)  h4=hash(D4)
```

### How anti‑entropy works (Cassandra, DynamoDB)
1. Two replicas each build a Merkle tree of their data ranges.
2. Compare root hashes → if different, drill down.
3. Identify **exactly which data blocks differ**.
4. Transfer only the differing blocks.

- ✅ Efficiently syncs replicas with minimal data transfer.
- ❌ Tree must be rebuilt on writes (amortized with background process).

### Also used by
- Git (content‑addressable storage).
- Blockchain (transaction Merkle root in block header).
- BitTorrent (piece verification).
- IPFS.

---

## 33. Bloom Filters

Probabilistic data structure: "Is X in the set?"

- **False positives possible:** "Maybe yes" (with tunable probability).
- **False negatives impossible:** "Definitely no" is always correct.

### How
- Bit array of size `m`, `k` hash functions.
- Add: compute `k` hashes of element → set those bits to 1.
- Query: compute `k` hashes → all bits are 1? → "maybe yes." Any bit is 0? → "definitely no."

### Sizing
- 10 bits per element, k = 7 → ~1% false positive rate.
- 1M elements → ~1.2 MB. vs. storing 1M items: ~50 MB. **40× savings.**

### Used by
- **Cassandra** — skip SSTables that definitely don't contain the key.
- **Google Chrome** — Safe Browsing (check if URL is malicious without sending to Google).
- **HBase** — avoid unnecessary disk reads.
- **Bitcoin** — lightweight clients filter transactions.
- **Cache negative lookups** — don't hit DB for keys that don't exist.

---

## 34. Distributed Snapshots (Chandy‑Lamport)

How to take a **consistent snapshot** of a distributed system's global state without stopping it.

### Algorithm (1985)
1. Initiator records its own state, sends **marker messages** on all outgoing channels.
2. When node receives a marker on channel C:
   - If first marker: record own state, start recording incoming messages on all other channels, send markers on all outgoing channels.
   - If subsequent marker from channel C: stop recording on C; recorded messages = channel state.
3. Snapshot = all node states + all channel states.

### Why it matters
- **Exactly‑once processing in Flink** — periodic Chandy‑Lamport snapshots (checkpoints). On failure, restore from last snapshot and replay.
- **Debugging** — snapshot the entire state of a running system.
- **Garbage collection** — determine which objects are globally unreferenced.

---

## 35. MapReduce & Batch Processing

### MapReduce (Google, 2004)
Process massive datasets in parallel across commodity machines.

```
Input: 10 TB of web page text

Map phase:   Each mapper reads a chunk, emits (word, 1) pairs.
Shuffle:     Framework groups by key → all (word, [1,1,1,...]) together.
Reduce phase: Each reducer sums counts → (word, count).

Output: word frequency table.
```

- ✅ Handles failures automatically (re‑run failed map/reduce tasks).
- ✅ Scales linearly with data.
- ❌ High latency (batch, not real‑time).
- ❌ Rigid two‑phase model.

### Modern successors
- **Apache Spark** — in‑memory, DAG of stages (not just map‑reduce), 10–100× faster.
- **Flink** — true streaming + batch unified.
- **Presto/Trino** — interactive SQL on distributed data.

---

## 36. Stream Processing

Process data **as it arrives**, not in batches.

| Concept | Description |
|---|---|
| **Event** | A single data point (click, sensor reading, transaction) |
| **Stream** | Unbounded sequence of events |
| **Windowing** | Group events by time (tumbling, sliding, session windows) for aggregation |
| **Watermark** | "All events up to time T have arrived" — handles late data |
| **State** | Computations maintain state (counters, joins) across events |
| **Exactly‑once** | Checkpoint + replay (Flink, Kafka Streams) |

### Tools
- **Apache Kafka Streams** — library (no cluster), runs in your app.
- **Apache Flink** — cluster‑based, most powerful (exactly‑once, event‑time, complex windowing).
- **Apache Spark Structured Streaming** — micro‑batch (not true streaming, ~100ms latency).
- **AWS Kinesis Data Analytics** — managed Flink.

### Batch vs Stream

| | Batch | Stream |
|---|---|---|
| Latency | Minutes to hours | Milliseconds to seconds |
| Completeness | Has all data | Deals with late/out‑of‑order data |
| Complexity | Simpler | Windowing, watermarks, state management |
| Use cases | Reports, ML training, ETL | Real‑time dashboards, fraud detection, alerting |

---

## 37. The Exactly‑Once Myth Revisited

### Kafka's "exactly‑once"
- Producer → Broker: **Idempotent producer** (sequence numbers per partition). No duplicate writes.
- Broker → Consumer: **Transactions** — atomically commit consumer offset + produced output. If consumer crashes, reprocesses from last committed offset without duplicating output.
- **Limitation:** only within Kafka's own ecosystem (Kafka → Kafka). If you write to an external DB, that write isn't part of the Kafka transaction → you need an idempotent consumer.

### Flink's exactly‑once
- Chandy‑Lamport checkpoints. On failure, restore state + replay from Kafka offset.
- Writes to external systems use **two‑phase commit sinks** or idempotent writes.

> **Bottom line:** The **broker** can ensure exactly‑once within its own scope. The **end‑to‑end** system achieves exactly‑once semantics only if every component either participates in the transaction or is idempotent.

---

## 38. Real‑World Systems & What They Chose

| System | Model | Consistency | Replication | Consensus | Conflict Resolution |
|--------|-------|-------------|-------------|-----------|---------------------|
| **PostgreSQL** | Single‑leader | Linearizable (single‑node) | Sync/async streaming | N/A (single) | N/A |
| **MySQL (InnoDB)** | Single‑leader | Serializable available | Async/semi‑sync | N/A | N/A |
| **MongoDB** | Single‑leader per shard | Linearizable (majority reads) | Raft‑like | Raft‑like | N/A |
| **Cassandra** | Leaderless | Tunable (quorum) | Gossip + anti‑entropy | None | LWW by default |
| **DynamoDB** | Leaderless | Eventual (default) or strong (consistent reads) | Multi‑AZ sync | Paxos internally | LWW |
| **CockroachDB** | Multi‑leader | Serializable | Raft per range | Raft | N/A (serial) |
| **Google Spanner** | Multi‑leader | Linearizable | Paxos per split | Paxos | N/A (TrueTime) |
| **etcd** | Single‑leader | Linearizable | Raft | Raft | N/A |
| **Redis** | Single‑leader | Eventual (async replica) | Async | Sentinel / Cluster gossip | LWW |
| **Kafka** | Partitioned leader | Linearizable per partition | ISR (in‑sync replicas) | Controller election (KRaft) | N/A (append‑only log) |
| **ZooKeeper** | Single‑leader | Linearizable (writes); sequential (reads) | ZAB | ZAB | N/A |

---

## 39. Interview Questions

### Foundational Theory

1. **What is CAP theorem? Can you pick all three?**
   No. During a network partition (which is inevitable), choose C or A. Without partition, you can have both.

2. **What is PACELC?**
   Extends CAP: even without partitions, you trade off latency vs consistency.

3. **What is FLP impossibility?**
   Deterministic consensus is impossible in async systems with crash faults. Practical systems assume partial synchrony + use timeouts.

4. **What are Lamport clocks? Vector clocks?**
   Lamport: single counter, tracks happened‑before (but can't detect concurrency). Vector: per‑node counters, detects both causality and concurrency.

5. **What is linearizability?**
   Every operation appears to take effect atomically at one instant; all operations form a real‑time‑consistent total order.

6. **Eventual vs strong consistency — when which?**
   Strong for financial transactions, leader election, distributed locks. Eventual for social feeds, caches, analytics, search indexes.

### Consensus & Replication

7. **How does Raft work?** (See §15 — leader election, log replication, safety.)

8. **What happens if the leader crashes in Raft?**
   Election timeout fires on followers → new election → new leader with all committed entries.

9. **What is split brain? How do you prevent it?**
   Two leaders in different partitions. Prevent with majority quorum + fencing tokens.

10. **What is a quorum? What does W+R>N guarantee?**
    W+R>N ensures at least one node has the latest write in every read set → strong consistency.

11. **Explain sloppy quorum and hinted handoff.**
    Write to any W reachable nodes (not just "home" replicas). When home replicas recover, hints are forwarded.

### Distributed Transactions

12. **How does 2PC work? What's its fatal flaw?**
    Coordinator sends PREPARE → all vote → COMMIT/ABORT. Flaw: coordinator crash → participants blocked with locks held.

13. **Why Saga over 2PC for microservices?**
    Sagas are non‑blocking, don't hold distributed locks, and work with eventual consistency. 2PC blocks and is operationally fragile.

14. **What is idempotency? Why is it critical in distributed systems?**
    Same operation applied multiple times has the same effect. Critical because at‑least‑once delivery means duplicates are inevitable.

15. **Is exactly‑once delivery possible?**
    No. Exactly‑once *semantics* = at‑least‑once delivery + idempotent processing.

### Data Structures & Algorithms

16. **What are CRDTs? Give an example.**
    Data types that merge without coordination. Example: PN‑Counter — each node has `pos` and `neg` counters; value = Σpos - Σneg. Merges via max per node.

17. **What is a Merkle tree? Where is it used?**
    Hash tree for efficient diff detection between datasets. Used in anti‑entropy (Cassandra), Git, blockchain.

18. **What is a Bloom filter? Can it give false negatives?**
    Probabilistic set membership test. No false negatives possible; false positives tunable. Used in Cassandra SSTable lookups, Chrome Safe Browsing.

19. **What is consistent hashing?**
    Nodes and keys on a ring; key goes to first node clockwise. Adding a node moves ~K/N keys vs ~100% in naive hashing.

### Failure Handling

20. **What is a gossip protocol?**
    Each node periodically shares state with random peers. State propagates in O(log N) rounds. Used for membership and failure detection.

21. **What is the Phi accrual failure detector?**
    Outputs continuous suspicion level based on heartbeat inter‑arrival distribution, instead of binary alive/dead. Self‑adapting.

22. **What is a fencing token?**
    Monotonically increasing number given to each new leader. Storage rejects writes with old tokens to prevent zombie leaders.

### Architecture

23. **You're designing a global database. How do you choose between CP and AP?**
    Depends on data type. Financial ledger → CP (Spanner). User preferences → AP (DynamoDB). Often both exist in the same system.

24. **How does DynamoDB achieve high availability?**
    Leaderless, sloppy quorum, hinted handoff, anti‑entropy via Merkle trees, LWW conflict resolution.

25. **How does Google Spanner achieve both strong consistency and global distribution?**
    TrueTime API (GPS + atomic clocks) bounds clock uncertainty to ~7ms. Commit wait: pause for uncertainty window → ensures linearizability without full round‑trip consensus for reads.

---

## 40. Cheat Sheet

```
IMPOSSIBILITIES & THEOREMS:
  CAP:    Partition → choose C or A
  PACELC: Even without partition → choose L or C
  FLP:    No guaranteed termination for deterministic consensus in async + crash

CONSISTENCY SPECTRUM:
  Linearizable > Sequential > Causal > RYOW > Monotonic > Eventual

TIME:
  Wall clocks → unreliable (NTP drift)
  Lamport clocks → happened-before only
  Vector clocks → causality + concurrency detection
  TrueTime → bounded uncertainty (Google only)

CONSENSUS:
  Raft (etcd, Consul)     Paxos (Spanner, Chubby)     ZAB (ZooKeeper)
  All require majority quorum: 2F+1 nodes tolerate F failures
  Byzantine: 3F+1 nodes (PBFT) — only for untrusted environments

REPLICATION:
  Single-leader (Postgres/MySQL)   Multi-leader (CockroachDB)   Leaderless (Cassandra/Dynamo)

QUORUM:
  W + R > N → strong consistency
  W + R ≤ N → eventual consistency
  Sloppy quorum → availability over consistency

CONFLICT RESOLUTION:
  LWW (simple, data loss)     App-level merge     CRDT (math-guaranteed merge)

TRANSACTIONS:
  2PC → strong but blocking, fragile
  3PC → less blocking, still broken with partitions
  Saga → eventual, non-blocking, compensating actions

FAILURE DETECTION:
  Heartbeat + timeout (binary)
  Phi accrual (continuous suspicion level)
  Lease-based (time-bounded leadership)

SPLIT BRAIN PREVENTION:
  Majority quorum + fencing tokens + STONITH

DATA STRUCTURES:
  Consistent hashing → minimize key movement on node change
  Merkle trees       → efficient replica diff and sync
  Bloom filters      → probabilistic set membership (no false negatives)
  Vector clocks      → causality tracking per replica

PROCESSING:
  Batch: MapReduce → Spark (in-memory DAG)
  Stream: Kafka Streams (library) → Flink (cluster, exactly-once)
  Exactly-once = at-least-once + idempotent consumer

REAL-WORLD MAPPINGS:
  Linearizable + CP:  etcd, ZooKeeper, Spanner
  Tunable:            Cassandra (W/R quorum), DynamoDB
  Eventual + AP:      DNS, CDN, Redis replicas
  Serializable:       CockroachDB, Spanner, Postgres (SSI)
```

---

*Distributed systems are about trade‑offs. The right answer in an interview is never "use X." It's "use X **because** the constraint is Y, and I'm accepting trade‑off Z."*
