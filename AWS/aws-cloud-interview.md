# AWS & Cloud Interview Preparation for Visa

## Overview

AWS is critical infrastructure for payment systems. This guide covers AWS services, cloud architecture patterns, and real-world scenarios you'll encounter at Visa.

---

## **Section 1: Core AWS Services**

### **Q1: What are the main AWS compute services? When would you use each?**

**EC2 (Elastic Compute Cloud)**
- Virtual machines on demand
- Full OS control
- Use for: Applications needing custom configurations, legacy systems
- Visa use: Payment processing servers, background job processors
- Cost model: Pay per hour/second

**Lambda**
- Serverless compute
- Run code without managing servers
- Use for: Short-running tasks, event handlers
- Visa use: Webhook handlers, fraud detection triggers, scheduled reconciliation
- Cost model: Pay per invocation + memory-seconds
- Limits: 15 min max execution time

**ECS (Elastic Container Service)**
- Docker container orchestration
- Visa use: Payment service microservices, settlement services
- Managed by AWS or self-managed (EC2)

**EKS (Elastic Kubernetes Service)**
- Managed Kubernetes
- Visa use: High-scale distributed payment processing
- Benefits: Kubernetes ecosystem, multi-cloud capable

**Fargate**
- Serverless containers (ECS/EKS)
- No EC2 instances to manage
- Use for: Container workloads without infrastructure management

**Choice for Visa:**
- **Compute:** EKS for payment services (scale + reliability)
- **Background jobs:** Lambda (cost-efficient)
- **Legacy systems:** EC2 (full control)

---

### **Q2: Explain RDS vs DynamoDB. Which for Visa?**

**RDS (Relational Database Service)**
```
- SQL databases: PostgreSQL, MySQL, Oracle, SQL Server
- ACID transactions (critical for payments!)
- Strong consistency
- Complex queries with JOINs
- Visa use: Transaction ledger, settlement records, customer accounts

Strengths:
✅ ACID guarantees
✅ Complex queries
✅ Schema flexibility
✅ Data integrity

Weaknesses:
❌ Scaling (vertical mostly)
❌ Cost at massive scale
❌ Eventual consistency replicas lag
```

**DynamoDB (NoSQL)**
```
- Key-value + document database
- Eventual consistency (tunable)
- Unlimited scale
- Pay per request or provisioned capacity
- Visa use: Session cache, fraud signals, rate limiting

Strengths:
✅ Unlimited scalability
✅ Millisecond latency
✅ Serverless

Weaknesses:
❌ Limited query flexibility
❌ No ACID (version 2019: Added transactions with limits)
❌ Eventual consistency default
```

**Visa Architecture:**

```
Payment Transaction Processing:
├─ RDS (PostgreSQL)
│  └─ Transactions table (ACID critical)
│  └─ Settlements table (ledger)
│  └─ Customers table
│
└─ DynamoDB
   └─ Session cache
   └─ Fraud signals (recent transactions)
   └─ Rate limiting counters
   └─ Real-time dashboards
```

---

### **Q3: How does S3 work? What are storage classes?**

**S3 (Simple Storage Service)**
```
- Object storage (not file system)
- Bucket: Container for objects
- Object: File + metadata
- Unlimited storage
- Regional by default
- High durability: 99.999999999% (11 nines)

Visa use cases:
- Backup transactions
- Audit logs archival
- Settlement reports
- PCI compliance documentation
```

**Storage Classes (Cost vs Access Speed):**

```
S3 Standard: $0.023/GB
├─ Immediate access
├─ Millisecond retrieval
└─ Visa use: Recent transactions, current month data

S3-IA (Infrequent Access): $0.0125/GB
├─ Accessed < 1x/month
├─ Retrieval cost: $0.01/GB
└─ Visa use: Previous months data

S3 Intelligent-Tiering: $0.0125/GB
├─ Auto-moves to IA after 30 days
├─ No retrieval fees
└─ Visa use: When access patterns unknown

S3 Glacier: $0.004/GB
├─ Accessed < 1x/year
├─ Retrieval time: 1-5 minutes
├─ Retrieval cost: $0.03/GB
└─ Visa use: Compliance archival (7+ year retention)

S3 Glacier Deep Archive: $0.00099/GB
├─ Accessed < 1x/year
├─ Retrieval time: 12 hours
└─ Visa use: Long-term legal holds
```

**S3 Lifecycle Policy Example:**

```json
{
  "Rules": [
    {
      "Id": "archive-old-transactions",
      "Status": "Enabled",
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "INTELLIGENT_TIERING"
        },
        {
          "Days": 90,
          "StorageClass": "GLACIER"
        },
        {
          "Days": 2555,  // 7 years
          "StorageClass": "DEEP_ARCHIVE"
        }
      ],
      "Expiration": {
        "Days": 2920  // 8 years
      }
    }
  ]
}
```

---

### **Q4: How does ElastiCache (Redis/Memcached) help?**

**Redis (ElastiCache for Redis)**
```
In-memory data store
- Key-value cache
- Data structures (lists, sets, hashes, sorted sets)
- Pub/sub messaging
- Transactions (MULTI/EXEC)
- Persistence (RDB/AOF)
- Replication + failover

Visa use cases:
- Session cache: User authentication state
- Rate limiting: Sliding window counter
- Fraud signals: Recent transactions in memory
- Real-time analytics: Counters, leaderboards
- Lock service: Distributed locks (SETNX)
```

**Memcached**
```
Simple key-value cache
- No data structures
- No persistence
- No Pub/Sub
- Multi-threaded (Redis single-threaded)

Less commonly used now (Redis superior)
```

**Latency Improvement:**

```
Without cache:
User request → Query PostgreSQL (100ms) → Return

With Redis cache:
User request → Check Redis (1ms) → Return
              Hit: 1ms response
              Miss: Query DB (100ms), store in Redis

Typical Redis hit rate: 95%
Average latency: 1ms × 0.95 + 100ms × 0.05 = 5.95ms
90x improvement!
```

---

### **Q5: What's SQS vs SNS vs EventBridge?**

**SQS (Simple Queue Service)**
```
Point-to-point messaging
Producer → Queue → Consumer

Visa use: Settlement batch jobs
- Payment processing → Queue settlement transactions
- Settlement service → Consumes from queue
- Guarantees processing (with retries)

Pull model: Consumer polls for messages
```

**SNS (Simple Notification Service)**
```
Publish-subscribe messaging
Producer → Topic → Multiple Subscribers

Visa use: Real-time notifications
- Payment processed → Publish to "payment-processed" topic
- Email service → Notifies customer
- SMS service → Sends receipt
- Analytics → Logs transaction

Push model: Subscribers get messages
```

**EventBridge**
```
Event routing engine
Event source → Rule → Target

Visa use: Complex event routing
- Payment failed event
- Rule: If amount > $10K, send to fraud team
- Rule: If retry_count > 3, escalate
- Rule: Always log to CloudWatch

More powerful than SNS/SQS
```

**Visa Architecture:**

```
Payment Processing Flow:
Payment API
  │
  ├─ Save to RDS (ACID)
  │
  ├─ Publish to SNS: "payment.authorized"
  │  ├─ Email service → Send receipt
  │  ├─ Analytics → Real-time dashboard
  │  └─ Fraud detector → Check signals
  │
  └─ Send to SQS: Settlement queue
     └─ Settlement service (async)
        ├─ Batch process (hourly)
        └─ Send to EventBridge: "settlement.completed"
           ├─ Reconciliation service
           ├─ Accounting system
           └─ Audit logger
```

---

## **Section 2: Cloud Architecture Patterns**

### **Q6: How do you design for high availability?**

**Single Region Issues:**
```
Problem: Data center failure → All services down
Risk: 99% of AWS outages are single-region

Solution: Multi-AZ (Availability Zone)
AWS region (e.g., us-east-1) has 3+ AZs
Place services in multiple AZs

For RDS:
- Primary in AZ-1
- Standby replica in AZ-2
- Automatic failover (60-120 seconds)
- No manual intervention needed

For EC2/EKS:
- Load balancer distributes across AZs
- If AZ-1 fails → Traffic goes to AZ-2 and AZ-3
- Auto Scaling Group respins instances in healthy AZ
```

**Multi-Region Issues:**
```
Problem: Entire region fails (rare but possible)
Solution: Multi-region replication

Data replication:
RDS → Read replica in different region
S3 → Cross-region replication
DynamoDB → Global tables

Traffic routing:
Route 53 (DNS) → Route to closest healthy region
If us-east-1 fails → Redirect to eu-west-1

Cost: 2x expense for redundancy
Visa: Worth it for payment critical systems
```

**Disaster Recovery Strategies:**

```
RPO (Recovery Point Objective): How much data can you lose?
RTO (Recovery Time Objective): How long outage acceptable?

Visa requirements:
RPO: 5 minutes (max data loss)
RTO: 1 minute (must recover quickly)

Strategy options:

1. Pilot Light (Warm standby)
   - Minimal resources running in backup region
   - Failover faster than cold start
   - Cost: 20% of primary

2. Warm Standby
   - Full infrastructure running (scaled down)
   - Failover takes minutes
   - Cost: 50% of primary

3. Hot Standby (Active-Active)
   - Full infrastructure running
   - Immediate failover
   - Cost: 100% of primary (2x total)

Visa choice: Hot Standby for payment processing
- Zero downtime during failover
- Real-time data synchronization
```

---

### **Q7: How do you design for scalability?**

**Vertical Scaling (Scale Up)**
```
Increase instance size
- t3.medium → t3.xlarge
- More CPU, RAM, network
- Downtime required (restart instance)
- Limits: Max instance size

Problem for Visa: Can't scale infinitely
Solution: Use horizontal scaling
```

**Horizontal Scaling (Scale Out)**
```
Add more instances
- 10 servers → 100 servers
- Requires load balancer
- Stateless services (no sticky data)

AWS Auto Scaling Group:
- Min instances: 10 (baseline)
- Max instances: 1000 (peak)
- Target: 70% CPU usage
- Rule: Scale up when > 80% CPU
- Rule: Scale down when < 40% CPU

Visa architecture:
- Payment API: 100-1000 instances
- Settlement service: 10-100 instances
- Fraud detector: 50-500 instances
```

**Database Scaling:**

```
Vertical: RDS instance type change (downtime)

Horizontal: Read replicas
RDS Primary (write)
├─ Read Replica 1 (US-east)
├─ Read Replica 2 (EU-west)
└─ Read Replica 3 (APAC)

All reads go to replicas
Only critical writes hit primary

Sharding (for unlimited scale):
Shard 1: Customers A-G
Shard 2: Customers H-O
Shard 3: Customers P-Z

Each shard: Independent RDS instance
No single bottleneck
```

---

### **Q8: How do you implement caching strategy?**

**Cache Layers:**

```
L1: CDN (CloudFront)
- Edge locations worldwide
- Cache: Static assets, API responses
- TTL: 1 hour typical
- Visa use: Settlement reports, compliance docs

L2: ElastiCache (Redis)
- In-memory cache in region
- Cache: Session, user profile, fraud signals
- TTL: Minutes to hours
- Visa use: Real-time fraud checking

L3: Database
- Authoritative source
- Slowest access
- Always consistent
```

**Cache Patterns:**

```
1. Cache-Aside (Lazy Loading)
   Request:
     GET user:123 from Redis
     if not found:
       GET from DB
       STORE in Redis (TTL: 1 hour)
     return user
   
   Problem: Cold start (first request slow)

2. Write-Through
   Update:
     UPDATE user in DB
     INVALIDATE Redis
     SET new value in Redis
   
   Benefit: Cache always fresh
   Problem: Double write latency

3. Write-Behind (Write-Back)
   Update:
     QUEUE update to Redis
     return immediately to user
     Background job: Writes to DB
   
   Benefit: Fast response
   Problem: Potential data loss

Visa choice: Write-Through for payments
- Cannot afford to lose data
- Immediate consistency required
```

**Cache Invalidation:**

```
Problem: Update database, but cache has old value

Solutions:

1. TTL (Time-to-Live)
   Cache expires after N seconds
   Problem: Stale data until expiry

2. Manual Invalidation
   Update DB → DELETE from cache
   Problem: Forgot to invalidate = bugs

3. Event-Driven
   Update DB → Publish event
   Event handler → Invalidate cache
   
   Visa use: Payment updated → Invalidate cache

4. Cache Aside with Versioning
   user:123:v1 (old data)
   user:123:v2 (new data)
   
   Always fetch latest version
```

---

## **Section 3: Security & Compliance**

### **Q9: How do you implement security in AWS?**

**Network Security:**

```
VPC (Virtual Private Cloud)
- Isolated network
- Default: Private (not internet-accessible)
- Subnets: Public (IGW attached) vs Private

Visa architecture:
VPC (10.0.0.0/16)
├─ Public Subnet (10.0.1.0/24)
│  ├─ NAT Gateway (for private traffic)
│  └─ Load Balancer (exposed to internet)
│
├─ Private Subnet (10.0.2.0/24)
│  ├─ Payment API servers (no internet access)
│  └─ RDS database
│
└─ Private Subnet (10.0.3.0/24)
   └─ Settlement service

Security Groups (Stateful firewall):
├─ ALB: Allow 443 from internet
├─ API server: Allow 8080 from ALB only
└─ RDS: Allow 5432 from API server only

Result: Least privilege access
```

**Encryption:**

```
In Transit (TLS/SSL):
- HTTPS everywhere
- Certificate from ACM (AWS Certificate Manager)
- TLS 1.2 minimum
- Visa requirement: Mandatory

At Rest:
- RDS: AES-256 encryption
- S3: Server-side encryption (SSE-S3 or SSE-KMS)
- Secrets Manager: Encrypted keys

KMS (Key Management Service):
- Customer Master Keys (CMK)
- Encrypt/decrypt data
- Audit trail of all access
- Visa requirement: All sensitive data encrypted
```

**IAM (Identity & Access Management):**

```
Principle: Least Privilege

Service roles:
├─ Payment service
│  ├─ Access: RDS, SNS, CloudWatch
│  ├─ Deny: S3, DynamoDB, EC2 list
│  └─ Policy:
│     {
│       "Effect": "Allow",
│       "Action": [
│         "rds-db:connect",
│         "sns:Publish"
│       ],
│       "Resource": "arn:aws:rds:..."
│     }
│
├─ Settlement service
│  ├─ Access: RDS, SQS, S3
│  └─ Deny: SNS, DynamoDB
│
└─ Admin user
   ├─ MFA required
   ├─ Limited to operations team
   └─ All access logged

Visa compliance:
- Every service: Minimum required permissions only
- Regular permission audit (quarterly)
- Remove unused permissions immediately
```

---

### **Q10: What about PCI-DSS in AWS?**

**PCI-DSS Compliance:**

```
Rule: Never store full card data in plain text

AWS Solutions:

1. Tokenization Service
   - Customer → PaymentTokens (3rd party) → Token
   - Our system: Never sees card
   - AWS role: PCI-compliant token storage

2. Encryption at Rest
   - RDS: AES-256 encryption
   - KMS: Customer-managed keys
   - Visa: Keys in HSM (Hardware Security Module)

3. Encryption in Transit
   - TLS 1.2+ everywhere
   - Certificate pinning
   - VPC endpoints (private connection to AWS services)

4. Network Isolation
   - Payment service in private subnet
   - No internet access
   - Bastion host for admin access

5. Logging & Monitoring
   - CloudTrail: All API calls logged
   - CloudWatch: Application logs
   - VPC Flow Logs: Network traffic
   - Guardduty: Threat detection

6. Access Control
   - IAM roles: Principle of least privilege
   - MFA: Multi-factor authentication
   - VPN: Encrypted access

AWS certifications:
✅ PCI-DSS Level 1
✅ SOC2 Type II
✅ ISO 27001
✅ FedRAMP (government)

Visa + AWS = Full compliance possible
```

---

## **Section 4: Cost Optimization**

### **Q11: How do you optimize AWS costs?**

**EC2 Instances:**

```
On-Demand: Full price
- m5.xlarge: $0.192/hour
- Annual: $1,682

Reserved Instances (1 year):
- Upfront: $1,489
- Hourly: $0.076
- Annual: $1,154
- Savings: 31%

Reserved Instances (3 years):
- Upfront: $2,185
- Hourly: $0.048
- Annual: $774
- Savings: 54%

Spot Instances:
- Up to 90% discount
- Can be terminated anytime
- Visa use: Batch jobs, non-critical workloads

Strategy:
- Critical services: Reserved instances (discounted)
- Variable load: On-demand + auto-scaling
- Batch jobs: Spot instances
- Cost savings: 40-50%
```

**RDS Instances:**

```
Multi-AZ: 2x cost
- Primary + Standby replica
- Automatic failover

Single-AZ: 1x cost
- No failover
- Manual recovery on failure

Visa choice: Multi-AZ for payment (essential)
Alternative: Read replicas for scale
- Replica doesn't add to Multi-AZ cost
- Horizontal scaling instead
```

**Storage Cost Optimization:**

```
S3 Standard (Hot): $0.023/GB
├─ Monthly: 100GB × $0.023 = $2.30
├─ Annual: ~$27.60
└─ Use: Recent transactions

S3 Intelligent-Tiering: $0.0125/GB
├─ Monthly: 100GB × $0.0125 = $1.25
├─ Auto-archive to IA after 30 days
├─ Annual: ~$15
└─ Use: Access patterns unknown

S3 Glacier: $0.004/GB
├─ Monthly: 100GB × $0.004 = $0.40
├─ Annual: ~$4.80
└─ Use: Archival (7+ years for Visa)

1 year of transactions:
- Standard: $27.60 × 12 = $331
- Intelligent: $15 × 12 = $180
- With lifecycle: $331 + $180 + $4.80 = $515
- Savings: 34%

Data transfer cost:
- Outbound from AWS: $0.09/GB
- Between regions: $0.02/GB
- Visa: Minimize cross-region transfers
```

**Cost Monitoring:**

```
AWS Cost Explorer:
- Track spending by service
- Identify cost spikes
- Set budgets

CloudWatch Alarms:
- Alert if monthly bill exceeds budget
- Daily cost tracking

Right-sizing:
- Unused instances → Terminate
- Over-provisioned → Downsize
- Under-utilized → Consolidate

Visa cost targets:
- Payment processing: $0.001 per transaction
- Settlement batch: $100/run (hourly)
- Monitoring: $500/month
```

---

## **Section 5: Common Visa Interview Questions**

### **Q12: Design a payment transaction flow using AWS**

**Answer:**

```
Requirements:
- 10K TPS peak
- < 100ms authorization latency
- 99.99% availability
- PCI-DSS compliance
- Zero data loss

Architecture:

┌─────────────────────────────────────────┐
│ API Gateway (rate limiting, auth)       │
└──────────────┬──────────────────────────┘
               │
        ┌──────┴──────┐
        │             │
        ▼             ▼
    ALB-1         ALB-2
    (us-east-1a) (us-east-1b)
        │             │
        └──────┬──────┘
               │
        ┌──────▼──────────────────┐
        │ ECS Fargate Cluster     │
        │ (Payment service)       │
        │ Min: 100 tasks         │
        │ Max: 1000 tasks        │
        └──────┬──────────────────┘
               │
    ┌──────────┼──────────────┐
    │          │              │
    ▼          ▼              ▼
  RDS      ElastiCache    SNS Topic
  (Primary) (Redis)       (Notifications)
   AZ-1     (Replica)
   │        AZ-2
   │
  RDS RR   SQS Queue
  (Replica) (Settlement)
   AZ-2     │
            ▼
        Settlement Service
        (ECS + RDS replica)


Step 1: Auth request arrives
- API Gateway: Rate limit check (prevent abuse)
- ALB: Route to payment service

Step 2: Payment service processes
- Check fraud signals (ElastiCache): 1ms
- Call RDS: Insert transaction + auth: 10ms
- Call tokenization (PCI-DSS): 50ms
- Return auth code: Total 61ms

Step 3: Post-processing
- Publish to SNS: "payment.authorized" (async)
- Send to SQS: Settlement queue
- Log to CloudWatch

Step 4: Settlement (async, hourly)
- Settlement service: Reads from SQS
- Batch process: 10K transactions → 1 settlement record
- Update RDS: Mark settled
- Upload to S3: Settlement report
- Reconcile: Compare vs processor

Result:
✅ < 100ms latency (auth response)
✅ Exactly-once processing (SQS)
✅ PCI-compliant (no card data stored)
✅ 99.99% uptime (multi-AZ failover)
✅ Scalable (auto-scaling group)
```

---

### **Q13: How do you handle database failover?**

**Answer:**

```
RDS Multi-AZ Architecture:

Deployment:
┌─────────────────────────────────────┐
│ RDS Instance (Primary)              │
│ - AZ: us-east-1a                    │
│ - Endpoint: payment-db.xyz.com      │
│ - Role: Read/Write                  │
└──────────────────┬──────────────────┘
                   │ Synchronous replication
                   ▼
┌─────────────────────────────────────┐
│ RDS Instance (Standby)              │
│ - AZ: us-east-1b                    │
│ - NOT accessible directly           │
│ - Role: Failover only               │
└─────────────────────────────────────┘

Normal Operation:
- All writes: Primary
- Reads: Primary (or read replicas)
- Standby: Passive, synced continuously

Failure Scenario: Primary fails

Detection (within 60 seconds):
- RDS health check fails
- Automated failover initiated

Failover Process:
1. Promote Standby to Primary
2. Update DNS: payment-db.xyz.com → New Primary IP
3. New Primary: Accepts read/write
4. Old Primary: Marked failed
5. New Standby: Created in different AZ

Total downtime: 60-120 seconds

Application handling:
- Connection pooling: Auto-reconnect
- Retry logic: Exponential backoff
- For users: Mostly transparent

Visa testing:
- Monthly failover tests (chaos engineering)
- Verify recovery < 2 minutes
- Monitor impact on payment traffic
```

---

### **Q14: Explain cost of $1M transaction at scale**

**Answer:**

```
Scenario: Process 1M transactions in a day

Transaction breakdown:

1. API Gateway
   - 1M requests × $3.50 per million: $3.50
   
2. ALB (Application Load Balancer)
   - 1M requests × $0.0075 per LB hour × 24h: $180
   - Actually: $180/24h = $7.50 per run
   - Assuming per-request: $0.0000072 each: ~$7

3. ECS Fargate (Compute)
   - 100 baseline tasks
   - 100 vCPU × 0.0424 $/hour: $4.24/hour
   - 100 GB × 0.0044 $/hour: $0.44/hour
   - Daily: ($4.24 + $0.44) × 24 = $111.36
   - Per transaction: $111.36 / 1M = $0.000111

4. RDS (Database)
   - db.r5.2xlarge: $1.092/hour
   - Daily: $1.092 × 24 = $26.21
   - Per transaction: $26.21 / 1M = $0.000026

5. ElastiCache (Redis)
   - cache.r6g.large: $0.179/hour
   - Daily: $0.179 × 24 = $4.30
   - Per transaction: $4.30 / 1M = $0.0000043

6. SNS (Notifications)
   - 1M messages × $0.50 per million: $0.50

7. SQS (Queue)
   - 1M messages × $0.40 per million: $0.40

8. CloudWatch (Logging)
   - Logs: ~1KB per transaction = 1TB
   - Log ingestion: $0.50 per GB: $500
   - Log storage: $0.03 per GB per month: $30
   - Daily: ($500 + $30) / 30 = $17.67

9. Data Transfer
   - Outbound: 1M × 1KB × $0.09 per GB: $90

Total daily cost: $7 + $111 + $26 + $4 + $0.50 + $0.40 + $18 + $90 = $257

Cost per transaction: $257 / 1M = $0.000257

Cost sensitivity:
- At this scale, compute (ECS) dominates
- Optimization: Reserved instances save 40%
  - New cost: $257 × 0.60 = $154
  - Per transaction: $0.000154

Visa scale (315B transactions/year):
- Current: $257/day × 365 = $93,805/year
- Actually: (315B / 1M) × $257 = $80,955,000/year
- With reserved instances: $48,573,000/year
```

---

### **Q15: How would you migrate a payment system to AWS?**

**Answer:**

```
Migration Strategy (Lift & Shift vs Refactor):

Current State:
- On-premise data center
- Custom payment processing system
- Oracle database (large, expensive)
- Manual operations

Option 1: Lift & Shift (Quick)
Time: 3-6 months
Cost: Moderate
Risk: High

Steps:
1. Set up AWS infrastructure (identical)
2. Migrate data: Oracle → RDS (Oracle)
3. Move application: Recompile, no changes
4. Dual-run: Test parallel processing
5. Cutover: Switch traffic to AWS

Problem: Not optimized for cloud
- Oracle expensive on AWS
- No auto-scaling
- Manual operations

Option 2: Refactor (Better, longer)
Time: 12-18 months
Cost: High
Risk: Medium

Steps:
1. Redesign: Oracle → PostgreSQL
2. Refactor: Monolith → Microservices
3. Replatform: Custom → ECS/EKS
4. Reoptimize: Manual ops → Automation

Benefits:
- 40-50% lower costs
- Better scalability
- Faster operations
- Cloud-native

Visa choice: Phased approach

Phase 1 (Months 1-3): Lift & shift
- Establish presence in AWS
- Parallel run with on-prem
- Low-risk, quick wins

Phase 2 (Months 4-12): Optimize
- Migrate to PostgreSQL
- Implement auto-scaling
- Build monitoring

Phase 3 (Months 13-18): Modernize
- Refactor to microservices
- Implement IaC (Terraform)
- Cloud-native operations

Risk mitigation:
- Dual-run: Both systems processing simultaneously
- Reconciliation: Compare results hourly
- Rollback plan: Quick switch to on-prem
- Monitoring: Real-time alerts

Cost analysis:
- Year 1: $2M (setup, dual-run)
- Year 2: $1.5M (AWS only, reduced on-prem)
- Year 3+: $1.2M annually (fully optimized)
- 5-year ROI: Break-even, then savings
```

---

## **Section 6: Tricky AWS Questions**

### **Q16: What happens if RDS primary fails during failover?**

```
Edge case: What if standby also fails during failover?

Timeline:
T+0s: Primary fails
T+60s: Failover detected
T+61s: Standby promoted (but standby also fails before promotion?)

Scenarios:

Scenario A: Both fail simultaneously
- Both AZ-1 and AZ-2 fail
- No standby available
- RDS cannot failover automatically

Recovery:
1. Last automated backup (5 min old)
2. Restore from backup: 15 minutes
3. Possible data loss: 5 minutes worth

Prevention:
- Read replicas in 3rd AZ
- Promote replica to primary
- Total time: 2-3 minutes
- Data loss: Replicas may lag

Visa approach:
- Multi-AZ + Read replicas in 3rd AZ
- RTO: 2-3 minutes
- RPO: 1-2 minutes (acceptable for payments)

Visa testing:
- Simulate primary failure
- Verify failover works
- Monthly chaos engineering tests
```

---

### **Q17: Lambda cold starts - issue for payments?**

```
Lambda cold start: Function takes 1-5 seconds to initialize on first invocation

Problem for Visa:
- Payment auth needs < 100ms
- Lambda cold start: 1-5 seconds
- NOT suitable for critical path

Use cases for Lambda at Visa:

✅ Asynchronous (acceptable cold start):
- Fraud detection (can be slow)
- Settlement processing
- Notification sending
- Report generation

❌ Synchronous (NOT acceptable):
- Payment authorization (< 100ms required)
- Fraud checks (real-time)
- Transaction lookups

Solution: Provisioned Concurrency
- Keep N Lambda instances warm
- Cost: $$$ (but predictable)
- Better: Use ECS/EKS for critical paths

Visa architecture:
├─ ECS: Payment authorization (consistent < 100ms)
├─ Lambda: Settlement processing (OK with cold starts)
└─ Lambda: Notifications (OK with cold starts)
```

---

### **Q18: How do you handle compliance audits?**

```
Visa compliance requirements:
- PCI-DSS Level 1
- SOC2 Type II
- Audit every 2 years
- Prepare for regulators

AWS tools:

1. CloudTrail
   - Every API call logged
   - Who, what, when, where
   - Immutable log
   - Searchable (Athena integration)

2. Config
   - Track configuration changes
   - Alert if resources modified
   - Compliance rules (e.g., "all RDS encrypted")

3. GuardDuty
   - Threat detection
   - Suspicious activity alerts
   - Automated response

4. Audit Manager
   - Pre-built compliance frameworks
   - Evidence collection
   - Audit reports auto-generated

5. Secrets Manager
   - Encrypted secret storage
   - Rotation tracking
   - Access logs

Audit preparation:

Pre-audit (1 month):
- Export CloudTrail logs
- Config compliance reports
- Access logs review
- Encryption verification

During audit:
- Provide CloudTrail exports
- Demonstrate monitoring
- Show incident response
- Review backup/recovery

Post-audit:
- Address findings
- Close exceptions
- Update documentation
- Schedule next audit
```

---

## **Section 7: Real-World Scenarios**

### **Q19: RDS free tier expired - bill shock!**

```
Story:
- Startup company
- Started with free tier RDS
- 12 months free tier ends
- Bill: $1,500/month (shock!)

What happened:
- db.t3.micro (free): ~$0/month
- db.t3.micro (paid): ~$40/month
- Multi-AZ enabled accidentally: 2x cost = $80/month
- Actually: was db.r5.2xlarge from month 8!

Prevention:
1. Set budget alerts: $200/month limit
2. CloudWatch alarms: Bill > $500
3. Code review: Verify instance types
4. Auto-scaling: Not too aggressive

Solution:
- Downsize to t3.small: $35/month
- Single AZ (acceptable for non-prod)
- Cost: $35 (from $1,500)
- Lesson: Monitor bills weekly
```

---

### **Q20: S3 data transfer bill $50K - unexpected!**

```
Story:
- Data analytics team
- Query 100TB data from S3
- Cross-region transfer
- Bill: $50,000!

What happened:
- Outbound data transfer: $0.09/GB
- 100TB = 100,000 GB
- 100,000 × $0.09 = $9,000
- But: Cross-region transfer: $0.02/GB × 100,000 = $2,000
- Actually: 500TB transferred (5x more than expected!)
- Total: $45,000

Root cause:
- Inefficient Athena queries
- Full table scans instead of partitioned queries
- No caching of results

Prevention:
1. Partition data: Year/Month/Day
2. Projections: Select only needed columns
3. Query cache: CloudFront in front of S3
4. Data locality: Keep compute in same region
5. Budget alert: $500/month data transfer

Solution:
- Optimize queries: 20% of original
- Partition data
- Add result caching
- New monthly cost: $1,800

Lesson: Data transfer costs hidden!
```

---

## **Interview Checklist**

### **Before Interview:**

- [ ] Understand AWS service pricing (T-shirt sizing)
- [ ] Know multi-AZ vs multi-region tradeoffs
- [ ] Practice drawing AWS architectures
- [ ] Understand RDS failover process
- [ ] Know how to estimate costs
- [ ] Be comfortable with security (VPC, IAM, encryption)
- [ ] Understand PCI-DSS basics
- [ ] Know what you'd use Lambda for vs EC2

### **During Interview:**

- [ ] Ask clarifying questions (scale, latency, consistency)
- [ ] Draw on whiteboard (not code!)
- [ ] Justify architectural choices
- [ ] Discuss trade-offs explicitly
- [ ] Mention monitoring & logging
- [ ] Consider disaster recovery
- [ ] Talk about cost optimization
- [ ] Explain failure scenarios

### **Red Flags to Avoid:**

- ❌ Storing passwords in environment variables
- ❌ No backups/disaster recovery
- ❌ Single availability zone
- ❌ No monitoring
- ❌ No encryption
- ❌ Ignoring costs
- ❌ PCI-DSS non-compliance
- ❌ No auto-scaling

---

## **Key Takeaways**

```
AWS for Visa:
✅ Multi-AZ mandatory (availability)
✅ RDS for transactions (ACID)
✅ DynamoDB for real-time (scalability)
✅ ElastiCache for fraud signals (latency)
✅ ECS/EKS for services (reliability)
✅ SNS/SQS for async (scalability)
✅ S3 for archival (compliance)
✅ Encryption everywhere (security)
✅ Monitor everything (alerting)
✅ Cost optimize continuously (budget)

Visa cares about:
1. Reliability (99.99% uptime)
2. Security (PCI-DSS compliant)
3. Scalability (handle 10K TPS)
4. Compliance (audit trails)
5. Cost (efficiency at scale)

Study these patterns and you'll ace the AWS portions!
```

Good luck! 🚀
