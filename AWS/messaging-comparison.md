# Messaging & Streaming Services Comparison

## Quick Comparison Table

| Feature | SQS | SNS | Kafka | EventBridge | Kinesis |
|---------|-----|-----|-------|-------------|---------|
| **Pattern** | Point-to-Point | Pub/Sub | Event Streaming | Event Routing | Real-time Streaming |
| **Delivery Model** | Pull (polling) | Push | Pull/Push | Push | Pull |
| **Throughput** | 10K msg/sec | 1M msg/sec | Millions/sec | 1M+ events/sec | 1K-4K records/sec (per shard) |
| **Latency** | 100-200ms | 50-100ms | 10ms | 50-100ms | 25-50ms |
| **Retention** | 4-14 days (default 4) | No storage | Configurable (days/GB) | No storage | 24h (extendable to 365d) |
| **Ordering** | Per queue | No ordering | Per partition | No guarantees | Per shard |
| **Scaling** | Automatic | Automatic | Manual (add shards) | Automatic | Manual (add shards) |
| **Use Case** | Task queues | Notifications | Event streaming | Workflow routing | Real-time analytics |
| **Complexity** | Simple | Simple | Medium | Medium | Medium |
| **Cost** | Low | Low | High | Low | Medium |

---

## When to Use Each Service

### **SQS (Simple Queue Service)**
```
USE WHEN:
✅ Point-to-point messaging
✅ Background job processing
✅ Decoupling services
✅ Order not critical
✅ Simple queuing

EXAMPLE:
- Payment API → SQS → Settlement service (batch process)
- Email queue: 1 producer, 1 consumer
- Rate limiting: Queue burst traffic

VISA USE: Settlement batch jobs
```

### **SNS (Simple Notification Service)**
```
USE WHEN:
✅ Pub/Sub messaging
✅ Multiple subscribers needed
✅ Notifications to many services
✅ Fan-out pattern
✅ Fire-and-forget

EXAMPLE:
- Payment processed → SNS topic
  ├─ Email service (notifies customer)
  ├─ Analytics (logs transaction)
  ├─ Fraud detector (checks patterns)
  └─ Dashboard (real-time update)

VISA USE: Payment notifications to multiple services
```

### **Kafka (Apache)**
```
USE WHEN:
✅ High-throughput event streaming
✅ Order matters (per partition)
✅ Long-term event archive
✅ Complex event processing
✅ Multi-datacenter replication

EXAMPLE:
- Payment events log (immutable)
- User activity stream
- Fraud signal enrichment
- Real-time analytics

VISA USE: Event streaming platform, audit trail
```

### **EventBridge**
```
USE WHEN:
✅ Event routing with rules
✅ Complex conditional logic
✅ Multiple AWS services integration
✅ Scheduled events
✅ Third-party SaaS webhooks

EXAMPLE:
- Payment failed → Rule: if amount > $10K → escalate to fraud team
- Payment failed → Rule: if retry_count > 3 → email customer
- Settlement completed → Reconciliation check

VISA USE: Complex event workflows
```

### **Kinesis (Amazon)**
```
USE WHEN:
✅ Real-time data ingestion
✅ High-frequency updates
✅ Analytics on streaming data
✅ Per-shard ordering required
✅ Millisecond latency needed

EXAMPLE:
- IoT sensors: 1000s/sec readings
- Real-time fraud detection
- Clickstream analytics
- Stock price updates

VISA USE: Real-time fraud signals, merchant activity
```

---

## Decision Matrix

```
┌─────────────────────────────────────────────────────────┐
│ Do you need multiple subscribers?                       │
│                                                         │
│ NO → SQS (simple queue)                                 │
│ YES ↓                                                   │
├─────────────────────────────────────────────────────────┤
│ Is high throughput + ordering critical?                 │
│                                                         │
│ YES → Kafka (streaming platform)                        │
│ NO ↓                                                    │
├─────────────────────────────────────────────────────────┤
│ Need complex routing/conditions?                        │
│                                                         │
│ YES → EventBridge (rules-based)                         │
│ NO → SNS (simple pub/sub)                               │
└─────────────────────────────────────────────────────────┘

Special case: Real-time analytics?
→ Kinesis (streaming + immediate processing)
```

---

## Real-World Visa Architecture

```
Payment Processing Pipeline:

Payment Request
    │
    ├─→ SQS Queue (batch settlement)
    │
    ├─→ SNS Topic: "payment.authorized"
    │   ├─ Email service
    │   ├─ Analytics dashboard
    │   └─ Fraud detector
    │
    ├─→ Kafka Topic: "payment_events" (archive)
    │   ├─ Event log (immutable)
    │   ├─ Real-time analytics
    │   └─ Compliance audit trail
    │
    └─→ EventBridge (rules)
        ├─ IF amount > $100K → escalate
        ├─ IF 3 failures → cancel
        └─ EVERY hour → reconciliation
```

---

## Feature Comparison Simplified

| Need | Service |
|------|---------|
| **Simple task queue** | SQS |
| **Broadcast to N services** | SNS |
| **High-frequency streaming** | Kafka or Kinesis |
| **Event routing with logic** | EventBridge |
| **Real-time analytics** | Kinesis |
| **Reliable ordering** | Kafka (partition) or Kinesis (shard) |
| **Cost-sensitive** | SQS or SNS |
| **AWS-native preferred** | EventBridge |

---

## Quick Cheat Sheet

```
🔵 SQS       → "Work queue"          (Worker pool pattern)
🔴 SNS       → "Broadcast"           (Fan-out pattern)
⚫ Kafka     → "Event log"           (Streaming platform)
🟠 EventBridge → "If-then router"   (Rules engine)
🟡 Kinesis  → "Data pipeline"       (Real-time analytics)
```

Good luck! 🚀
