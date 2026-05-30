# Stripe — Payment System Design
### End-to-End System Design Interview

> **Problem Statement:** Design a payment processing platform like Stripe. It must support online payment acceptance, merchant dashboards, fraud detection, payouts, and webhooks.

---

## Table of Contents

1. [Step 1 — Requirements Clarification](#1-step-1--requirements-clarification)
2. [Step 2 — Capacity Estimation](#2-step-2--capacity-estimation)
3. [Step 3 — Core API Design](#3-step-3--core-api-design)
4. [Step 4 — High-Level Design (HLD)](#4-step-4--high-level-design-hld)
5. [Step 5 — Component Deep Dive](#5-step-5--component-deep-dive)
   - [5.1 Payment Processing Flow](#51-payment-processing-flow)
   - [5.2 Idempotency Engine](#52-idempotency-engine)
   - [5.3 Ledger & Double-Entry Accounting](#53-ledger--double-entry-accounting)
   - [5.4 Fraud Detection](#54-fraud-detection)
   - [5.5 Webhook Delivery System](#55-webhook-delivery-system)
   - [5.6 Payout System](#56-payout-system)
6. [Step 6 — Database Design](#6-step-6--database-design)
7. [Step 7 — Scalability & Reliability](#7-step-7--scalability--reliability)
8. [Step 8 — Security Design](#8-step-8--security-design)
9. [Step 9 — Trade-offs & Alternatives](#9-step-9--trade-offs--alternatives)
10. [Interview Q&A](#10-interview-qa)

---

## 1. Step 1 — Requirements Clarification

### Functional Requirements

```
Core:
  ✅ Accept payments (card, bank transfer, wallets)
  ✅ Create and manage payment intents
  ✅ Handle payment methods (tokenize cards, save for reuse)
  ✅ Process refunds (full and partial)
  ✅ Maintain financial ledger per merchant
  ✅ Deliver webhooks on payment events
  ✅ Fraud detection and risk scoring

Out of scope for this design:
  ❌ Tax calculation
  ❌ Subscription billing engine (separate system)
  ❌ Full KYC/AML onboarding (assume it exists)
  ❌ Currency exchange rates
```

### Non-Functional Requirements

```
Availability:   99.99%+ (payments = revenue, any downtime is catastrophic)
Durability:     Zero data loss (financial data — RPO = 0)
Consistency:    Strong consistency for payment state (money must not appear twice)
Latency:        p99 < 3 seconds for payment authorization
Throughput:     1M+ transactions/day at peak (~ 12 TPS average, 100 TPS peak)
Idempotency:    Retried payments must never double-charge
Auditability:   Every state change must be logged with immutable record
Compliance:     PCI-DSS Level 1 (card data must be isolated)
```

---

## 2. Step 2 — Capacity Estimation

```
Traffic:
  1M transactions/day
  Avg. TPS = 1M / 86,400  ≈  12 TPS
  Peak TPS (5x) ≈ 60 TPS
  (Stripe actual: ~250 million/day → ~3,000 TPS, design scales the same way)

Storage (per transaction ~2 KB):
  1M × 2KB = 2 GB/day
  2 GB × 365 = 730 GB/year for raw payments

Event/Audit log (per event ~500B, ~5 events per payment):
  5M events/day × 500B = 2.5 GB/day

Webhooks:
  1M payments → 3 events each → 3M webhook deliveries/day

API Requests (beyond payments — dashboard, refunds, queries):
  ~10x transactions = ~10M API calls/day → 120 RPS average, 600 RPS peak
```

---

## 3. Step 3 — Core API Design

```
POST   /v1/payment_intents          → Create payment intent (initiates the flow)
POST   /v1/payment_intents/:id/confirm → Confirm (apply payment method, charge)
GET    /v1/payment_intents/:id      → Get payment intent status
POST   /v1/payment_intents/:id/cancel → Cancel a payment intent
POST   /v1/refunds                  → Issue a refund
GET    /v1/refunds/:id              → Get refund status

POST   /v1/payment_methods          → Tokenize and save a card
GET    /v1/payment_methods/:id      → Get payment method
DELETE /v1/payment_methods/:id      → Delete saved method

POST   /v1/webhooks                 → Register a webhook endpoint
GET    /v1/webhooks                 → List webhooks
DELETE /v1/webhooks/:id             → Unregister

GET    /v1/balance                  → Merchant balance
GET    /v1/balance/transactions     → Ledger entries
POST   /v1/payouts                  → Initiate payout to bank account
```

### Key Request: Create and Confirm Payment

```http
POST /v1/payment_intents
Authorization: Bearer sk_live_abc123
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
Content-Type: application/json

{
  "amount": 9999,
  "currency": "usd",
  "payment_method": "pm_1OlQXt2eZvKYlo2CbMRXkB5W",
  "customer": "cus_abc123",
  "confirm": true,
  "description": "Subscription - Pro Plan",
  "metadata": { "order_id": "ORD-789" },
  "return_url": "https://merchant.com/payment/complete"
}
```

```http
HTTP/1.1 201 Created

{
  "id": "pi_3OlQXt2eZvKYlo2C0YXxBz4T",
  "object": "payment_intent",
  "amount": 9999,
  "currency": "usd",
  "status": "succeeded",
  "payment_method": "pm_1OlQXt2eZvKYlo2CbMRXkB5W",
  "charges": {
    "data": [{
      "id": "ch_3OlQXt2eZvKYlo2C0ZXZ1234",
      "amount": 9999,
      "status": "succeeded",
      "outcome": { "risk_level": "normal", "risk_score": 14 }
    }]
  },
  "created": 1705312200,
  "idempotency_key": "550e8400-e29b-41d4-a716-446655440000"
}
```

---

## 4. Step 4 — High-Level Design (HLD)

```mermaid
graph TD
    Merchant["🏪 Merchant\n(Web / Mobile / Server)"]
    GW["🚪 API Gateway\n(Auth, Rate Limit, TLS)"]

    subgraph "Core Payment Services"
        PI["💳 Payment Intent Service"]
        FM["🔍 Fraud & Risk Service"]
        PP["⚙️ Payment Processor\n(card networks)"]
        Ledger["📒 Ledger Service\n(double-entry)"]
        Idem["🔑 Idempotency Service"]
    end

    subgraph "External Networks"
        Visa["VISA / Mastercard\n(Card Networks)"]
        Acquirer["Acquiring Bank"]
        Issuer["Issuing Bank\n(cardholder's bank)"]
    end

    subgraph "Async / Background"
        MQ["📨 Kafka\n(Event Bus)"]
        WH["📡 Webhook Delivery\nService"]
        Payout["💸 Payout Service"]
        Risk["🤖 Risk ML Service\n(async scoring)"]
    end

    subgraph "Data Layer"
        PayDB["🗄️ PaymentDB\n(PostgreSQL - sharded)"]
        LedgerDB["🗄️ LedgerDB\n(append-only PostgreSQL)"]
        Cache["⚡ Redis\n(idempotency, sessions)"]
        Vault["🔒 Card Vault\n(PCI isolated)"]
    end

    Merchant --> GW
    GW --> PI
    PI --> Idem
    Idem --> Cache
    PI --> FM
    FM --> PP
    PP --> Visa
    Visa --> Acquirer
    Acquirer --> Issuer
    Issuer --> Acquirer
    Acquirer --> Visa
    Visa --> PP
    PP --> Ledger
    Ledger --> LedgerDB
    PI --> PayDB
    PI --> MQ
    MQ --> WH
    MQ --> Risk
    MQ --> Payout
    WH --> Merchant
    PP --> Vault
```

### Data Flow — Happy Path

```mermaid
sequenceDiagram
    participant Merchant
    participant Gateway as API Gateway
    participant PI as Payment Intent Svc
    participant Fraud as Fraud Service
    participant Processor as Payment Processor
    participant Card as Card Network (Visa)
    participant Ledger as Ledger Service
    participant Kafka

    Merchant->>Gateway: POST /payment_intents (Idempotency-Key: xyz)
    Gateway->>PI: validate token, route
    PI->>PI: check idempotency key (Redis) → new
    PI->>PI: create PaymentIntent (status=pending) → DB
    PI->>Fraud: risk_score(card, amount, merchant, IP)
    Fraud-->>PI: score=14, level=normal → proceed
    PI->>Processor: authorize(card_token, amount)
    Processor->>Card: authorization request (ISO 8583)
    Card-->>Processor: approved, auth_code=ABC123
    Processor->>Card: capture request
    Card-->>Processor: captured
    Processor-->>PI: payment_succeeded
    PI->>Ledger: debit(merchant_payable, +$97.01)\n(after Stripe fee $2.99 = $9999 - $299)
    PI->>PI: update PaymentIntent (status=succeeded) → DB
    PI->>Kafka: publish(payment.succeeded, pi_id)
    Kafka-->>Merchant: webhook: payment_intent.succeeded (async)
    PI-->>Gateway: 201 Created { status: succeeded }
    Gateway-->>Merchant: response
```

---

## 5. Step 5 — Component Deep Dive

### 5.1 Payment Processing Flow

#### Payment Intent State Machine

```mermaid
stateDiagram-v2
    [*] --> requires_payment_method : created
    requires_payment_method --> requires_confirmation : attach PM
    requires_confirmation --> processing : confirm()
    processing --> succeeded : authorization + capture OK
    processing --> requires_action : 3DS challenge needed
    requires_action --> processing : 3DS completed
    processing --> payment_failed : declined / error
    requires_payment_method --> canceled : cancel()
    requires_confirmation --> canceled : cancel()
    succeeded --> [*]
    payment_failed --> [*]
    canceled --> [*]
```

#### Authorization vs Capture

```
Two-step payment flow (important for fraud mitigation):

Step 1 - AUTHORIZE:
  → Verify card is valid and has funds
  → Reserve (hold) the amount on cardholder's card
  → No money moves yet
  → Authorization hold lasts 7-30 days

Step 2 - CAPTURE:
  → Actually move the money
  → Can capture partial amount (e.g., hotel pre-auth)

Use cases for auth-only:
  → Hotel reservation (authorize on booking, capture on checkout)
  → Rental car (authorize large amount, capture actual damage)
  → Restaurant tip adjustment
```

#### Card Network Communication (ISO 8583 Message)

```
Payment Processor <→ Card Network (Visa/MC) <→ Acquiring Bank <→ Issuing Bank

Key fields in ISO 8583:
  MTI (Message Type Indicator): 0100 = auth request, 0110 = auth response
  PAN: Primary Account Number (card number) — must be encrypted
  Amount: Transaction amount
  Response code: 00=approved, 05=declined, 51=insufficient funds
  Authorization code: Bank-issued code on approval
```

### 5.2 Idempotency Engine

The most critical correctness mechanism in a payment system.

```mermaid
flowchart TD
    Req["Incoming Request\n+ Idempotency-Key: uuid-abc"]
    Check{"Key exists\nin Redis/DB?"}
    Process["Process Payment\n(atomic DB write)"]
    Store["Store result:\nRedis: key → {response, status}\nTTL: 24h"]
    Return1["Return stored\noriginal response"]
    Return2["Return new response"]

    Req --> Check
    Check -- "YES" --> Return1
    Check -- "NO" --> Process
    Process --> Store
    Store --> Return2
```

```
Implementation:
  Key:   idempotency:{api_key}:{idempotency_key}
  Value: { status, response_body, created_at }
  TTL:   24 hours

  Storage: Redis (fast) + DB (durable backup)

  Race condition protection:
    Use Redis SET NX (set if not exists) — atomic check-and-set
    SETNX idempotency:sk_abc:uuid-xyz "processing"
    If SETNX returns 0 → key exists → return stored response
    If SETNX returns 1 → new key → process payment

  Status transitions:
    processing → succeeded | failed
    Concurrent requests with same key wait for processing to complete
```

### 5.3 Ledger & Double-Entry Accounting

Every payment involves **two ledger entries** that must balance. This is non-negotiable for financial systems.

```
Double-Entry Accounting Rule:
  Every transaction has a DEBIT and a CREDIT
  Total debits must ALWAYS equal total credits
  If they don't → something is wrong (find the bug!)

For a $100 payment to merchant (Stripe takes 2.9% + $0.30 = $3.20 fee):

  DEBIT:  Customer's payment   $100.00
  CREDIT: Merchant's balance    $96.80
  CREDIT: Stripe's fee income    $3.20
  --------------------------------
  Total Credits = $100.00 ✅ Balanced
```

```sql
-- Ledger table (append-only — NEVER update or delete)
CREATE TABLE ledger_entries (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    account_id  UUID NOT NULL,
    amount      BIGINT NOT NULL,          -- in cents, positive or negative
    currency    CHAR(3) NOT NULL,
    type        TEXT NOT NULL,            -- 'payment', 'fee', 'refund', 'payout'
    direction   TEXT NOT NULL,            -- 'debit' or 'credit'
    reference_id UUID NOT NULL,           -- payment_intent_id or refund_id
    description TEXT
);

-- Balance is COMPUTED, never stored (computed from ledger)
SELECT SUM(CASE WHEN direction='credit' THEN amount ELSE -amount END) as balance
FROM ledger_entries
WHERE account_id = 'merchant_123' AND currency = 'usd';
```

**Why append-only?**
- Immutable audit trail
- Reconstruct balance at any point in time
- Detect errors by rebalancing
- Regulatory requirement (SOX, PCI-DSS)

### 5.4 Fraud Detection

```mermaid
graph LR
    Payment["Payment Request"]
    Rules["⚡ Rule Engine\n(synchronous, <10ms)"]
    ML["🤖 ML Scoring\n(synchronous, <50ms)"]
    Decision{"Risk Decision"}
    Allow["Allow Payment"]
    Block["Block Payment"]
    Review["Flag for Review\n(3DS challenge)"]

    Payment --> Rules
    Rules --> ML
    ML --> Decision
    Decision --> |"score < 30"| Allow
    Decision --> |"score > 80"| Block
    Decision --> |"30-80"| Review
```

```
Signals used for risk scoring:
  Card-based:
    → Card country vs billing address country mismatch
    → Card velocity (how many txns in last hour from this card)
    → Card tested with small amounts before large purchase
    → Card on known stolen card list (Bloom Filter lookup)

  Behavioral:
    → IP address / ASN reputation
    → Device fingerprint
    → Typing patterns, mouse movement (behavioral biometrics)
    → Browser timezone vs billing address timezone

  Merchant-based:
    → Transaction amount vs merchant average
    → Time of day vs merchant typical hours
    → Customer's history with merchant

  Network intelligence:
    → Similar card used across many merchants recently (card testing attack)
    → Coordinated attack from same IP subnet

Rule Engine (real-time, <10ms):
  → Hard blocks: stolen cards, blocked countries, velocity limits
  → Simple rules in Redis / in-memory, no DB lookup

ML Model (real-time, <50ms):
  → Gradient Boosted Trees / Neural Network
  → Outputs risk score 0-100
  → Model updated daily with new fraud signals
```

### 5.5 Webhook Delivery System

Merchants register HTTP endpoints. Stripe must reliably deliver events to them.

```mermaid
sequenceDiagram
    participant Kafka
    participant Worker as Webhook Worker
    participant Redis as Redis\n(delivery state)
    participant Merchant as Merchant Server

    Kafka->>Worker: event: payment.succeeded
    Worker->>Redis: check delivery_state(event_id, endpoint_id) → pending
    Worker->>Merchant: POST /webhook { event, signature }
    alt Success (2xx response)
        Merchant-->>Worker: 200 OK
        Worker->>Redis: mark delivered
    else Failure (non-2xx or timeout)
        Merchant-->>Worker: 500 or timeout
        Worker->>Redis: schedule retry (exponential backoff)
        Note over Worker: Retry: 5s, 30s, 5m, 30m, 2h, 5h, 10h, 24h
        Note over Worker: Max 72 hours of retries
    end
```

```
Reliability guarantees:
  At-least-once delivery (may deliver same event twice on retry)
  → Merchant endpoints MUST be idempotent (check event.id before processing)

Signature verification (security):
  Stripe signs each webhook payload:
    timestamp = current Unix timestamp
    payload = timestamp + "." + JSON body
    signature = HMAC-SHA256(payload, webhook_secret)
    Header: Stripe-Signature: t=1705312200,v1=sha256_signature

  Merchant validates:
    1. Compute expected signature
    2. Compare to header signature
    3. Reject if timestamp is > 5 minutes old (replay attack prevention)

Retry strategy (exponential backoff):
  attempt 1: immediately
  attempt 2: 5 seconds
  attempt 3: 30 seconds
  attempt 4: 5 minutes
  attempt 5: 30 minutes
  attempt 6: 2 hours
  ...up to 72 hours total

DLQ: After 72 hours of failed delivery → move to DLQ, alert merchant
```

### 5.6 Payout System

Merchants' accumulated balances are paid out to their bank accounts.

```mermaid
sequenceDiagram
    participant Scheduler
    participant Payout as Payout Service
    participant LedgerDB as Ledger DB
    participant ACH as ACH / Wire Network
    participant BankAccount as Merchant Bank

    Scheduler->>Payout: trigger daily payout (t+2 days)
    Payout->>LedgerDB: compute available balance
    LedgerDB-->>Payout: $4,523.12 available
    Payout->>Payout: create payout record (status=pending)
    Payout->>ACH: initiate transfer $4,523.12 to routing/account
    ACH-->>Payout: batch_id: ACH20240115_001
    Payout->>LedgerDB: debit(merchant_balance, $4,523.12)\ncredit(payout_payable, $4,523.12)
    Note over ACH: T+1 / T+2 days processing
    ACH->>Payout: payout_settled callback
    Payout->>LedgerDB: debit(payout_payable)\ncredit(bank_account)
    Payout-->>BankAccount: funds received
```

---

## 6. Step 6 — Database Design

### Schema Design

```sql
-- Merchants
CREATE TABLE merchants (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        TEXT NOT NULL,
    email       TEXT UNIQUE NOT NULL,
    api_key     TEXT UNIQUE NOT NULL,          -- hashed in DB, prefix shown to merchant
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    risk_level  TEXT DEFAULT 'standard',
    status      TEXT DEFAULT 'active'
);

-- Payment Intents
CREATE TABLE payment_intents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id     UUID NOT NULL REFERENCES merchants(id),
    amount          BIGINT NOT NULL,                      -- in cents
    currency        CHAR(3) NOT NULL,
    status          TEXT NOT NULL DEFAULT 'requires_payment_method',
    payment_method_id UUID,
    customer_id     UUID,
    idempotency_key TEXT,
    description     TEXT,
    metadata        JSONB,
    risk_score      INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT status_check CHECK (status IN (
        'requires_payment_method', 'requires_confirmation', 'processing',
        'requires_action', 'succeeded', 'payment_failed', 'canceled'
    ))
);
CREATE INDEX idx_pi_merchant ON payment_intents(merchant_id, created_at DESC);
CREATE INDEX idx_pi_status ON payment_intents(status) WHERE status NOT IN ('succeeded', 'canceled');
CREATE UNIQUE INDEX idx_pi_idempotency ON payment_intents(merchant_id, idempotency_key);

-- Charges (each payment intent can have multiple charge attempts)
CREATE TABLE charges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_intent_id UUID NOT NULL REFERENCES payment_intents(id),
    merchant_id     UUID NOT NULL,
    amount          BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL,
    status          TEXT NOT NULL,              -- pending, succeeded, failed
    auth_code       TEXT,                       -- from card network
    network_txn_id  TEXT,                       -- card network transaction ID
    decline_code    TEXT,                       -- if failed
    risk_score      INTEGER,
    processor_fee   BIGINT,                     -- in cents
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Payment Methods (tokenized cards — no raw PAN stored here)
CREATE TABLE payment_methods (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id     UUID NOT NULL,
    customer_id     UUID,
    type            TEXT NOT NULL,              -- 'card', 'bank_account', 'wallet'
    card_vault_token TEXT NOT NULL,             -- reference to PCI-isolated vault
    card_brand      TEXT,                       -- 'visa', 'mastercard', etc.
    card_last4      CHAR(4),
    card_exp_month  SMALLINT,
    card_exp_year   SMALLINT,
    billing_zip     TEXT,
    billing_country CHAR(2),
    fingerprint     TEXT,                       -- unique per physical card
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Refunds
CREATE TABLE refunds (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    charge_id       UUID NOT NULL REFERENCES charges(id),
    merchant_id     UUID NOT NULL,
    amount          BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending',
    reason          TEXT,
    idempotency_key TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Ledger (append-only, immutable)
CREATE TABLE ledger_entries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    account_id      UUID NOT NULL,              -- merchant, stripe, etc.
    amount          BIGINT NOT NULL,            -- always positive
    currency        CHAR(3) NOT NULL,
    direction       TEXT NOT NULL,              -- 'debit' | 'credit'
    entry_type      TEXT NOT NULL,              -- 'payment', 'fee', 'refund', 'payout'
    reference_id    UUID NOT NULL,
    description     TEXT
);
-- No UPDATE or DELETE permissions on this table — enforced by DB role
CREATE INDEX idx_ledger_account ON ledger_entries(account_id, currency, created_at DESC);

-- Webhooks
CREATE TABLE webhook_endpoints (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id UUID NOT NULL REFERENCES merchants(id),
    url         TEXT NOT NULL,
    secret      TEXT NOT NULL,                  -- HMAC signing secret
    events      TEXT[] NOT NULL,                -- ['payment.succeeded', 'refund.created']
    status      TEXT DEFAULT 'enabled',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE webhook_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id     UUID NOT NULL,
    endpoint_id     UUID NOT NULL REFERENCES webhook_endpoints(id),
    event_type      TEXT NOT NULL,
    payload         JSONB NOT NULL,
    status          TEXT DEFAULT 'pending',     -- pending, delivered, failed
    attempts        INTEGER DEFAULT 0,
    next_retry_at   TIMESTAMPTZ,
    last_attempt_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_we_retry ON webhook_events(next_retry_at) WHERE status = 'pending';
```

### Sharding Strategy

```
Shard key: merchant_id
  → Most queries are scoped to a merchant
  → Balance, charges, refunds all filtered by merchant_id
  → Hot merchants (large Stripe customers) get dedicated shards

Shard count: 256 logical shards → distributed across physical DB nodes
  → Adding nodes: move shards, don't rehash everything

Ledger sharding:
  → Append-only, shard by account_id (= merchant_id)
  → Historical data tiered to columnar storage (Redshift) after 1 year

Card Vault:
  → Separate, PCI-isolated database cluster
  → Different network segment, different access controls
  → Only accessible from Payment Processor service
```

---

## 7. Step 7 — Scalability & Reliability

### Architecture for Reliability

```mermaid
graph TD
    subgraph "Region US-East"
        LB1["Load Balancer\n(active)"]
        PI1["Payment Svc\n(3 instances)"]
        Redis1["Redis Cluster\n(primary)"]
        DB1["PostgreSQL\n(primary shard set)"]
    end

    subgraph "Region US-West (DR)"
        LB2["Load Balancer\n(active-passive)"]
        PI2["Payment Svc\n(standby)"]
        Redis2["Redis Cluster\n(replica)"]
        DB2["PostgreSQL\n(replica shard set)"]
    end

    DB1 -- "async replication" --> DB2
    Redis1 -- "replication" --> Redis2

    subgraph "Global"
        DNS["Route 53 / DNS Failover"]
        CDN["CloudFront\n(API docs, static)"]
    end

    DNS --> LB1
    DNS -.-> |"failover"| LB2
```

### Handling Card Network Failures

```
Card network is an external dependency — it WILL have outages.
Strategy:
  1. Timeout: 30 seconds max wait for card network response
  2. Circuit breaker: If >20% of auth requests timeout in 60s → open circuit
  3. Queuing: Non-captured authorizations queued for retry
  4. Decline gracefully: Return clear error to merchant
  5. Operations runbook: Pre-defined steps for network-down scenario
```

### Payment Processing Reliability

```
Every payment operation must be:
  1. Durable: Written to DB before external call
  2. Idempotent: Safe to retry
  3. Observable: Full state captured in audit log

Database write order:
  1. Write PaymentIntent to DB (status=processing)
  2. Call card network (may fail)
  3. If success: Update PaymentIntent (status=succeeded) + write Ledger
  4. If failure: Update PaymentIntent (status=payment_failed)
  5. Publish to Kafka (for webhooks, analytics)

Why write first?
  → If we call card network before saving, crash means we don't know if it was charged
  → Write first → if crash after write but before network call → retry (idempotent with card network token)
```

---

## 8. Step 8 — Security Design

### PCI-DSS Compliance Architecture

```mermaid
graph TD
    subgraph "PCI-Isolated Zone (CDE — Cardholder Data Environment)"
        Vault["Card Vault Service"]
        VaultDB["Vault Database\n(encrypted, separate cluster)"]
        Vault --> VaultDB
    end

    subgraph "Internal Network"
        PaySvc["Payment Service"]
        ProcSvc["Processor Service"]
    end

    subgraph "DMZ"
        GW["API Gateway"]
    end

    Merchant["Merchant SDK"] -- "sends raw card data" --> Vault
    Vault -- "returns token" --> PaySvc
    PaySvc -- "uses token only" --> ProcSvc
    ProcSvc -- "token → raw PAN (only when needed)" --> Vault
    GW --> PaySvc

    note1["⚠️ Raw card numbers NEVER touch\nPayment Service or API Gateway"]
```

```
Key security controls:
  Card number never stored (tokenized immediately upon receipt)
  Card Vault: AES-256 encryption at rest, TLS 1.3 in transit
  Separate network segment for PCI zone
  Annual PCI-DSS Level 1 audit
  No card data in logs EVER

API Security:
  API keys: sk_live_ prefix (live), sk_test_ prefix (test)
  Keys stored as bcrypt hash in DB, prefix shown to merchant
  Restricted keys: can scope to specific operations
  TLS 1.2 minimum, 1.3 preferred

Fraud Controls:
  Rate limiting per card, per merchant, per IP
  Block known bad actors via velocity rules
  3D Secure (3DS2) for high-risk transactions
  SCA (Strong Customer Authentication) compliance for EU (PSD2)

Data Protection:
  PII encrypted at rest
  GDPR: Right to deletion (soft-delete + key destruction)
  Log scrubbing: Card numbers and tokens redacted from all logs
```

---

## 9. Step 9 — Trade-offs & Alternatives

| Decision | Chosen | Alternative | Why |
|---|---|---|---|
| DB for payments | PostgreSQL (sharded) | Cassandra | ACID transactions critical for ledger; eventual consistency unacceptable |
| Consistency model | Strong consistency | Eventual consistency | Duplicate charges worse than higher latency |
| Auth flow | Authorization + Capture (2-step) | Direct charge (1-step) | Merchant flexibility, reduces chargeback risk |
| Webhook delivery | At-least-once | Exactly-once | Simpler; merchants must handle idempotency anyway |
| Fraud scoring | Synchronous (<50ms) | Async (post-processing) | Must block bad payments before they execute |
| Ledger model | Append-only double-entry | Update-in-place balance | Auditability, replay, correctness |
| Payout settlement | T+2 (ACH batch) | Instant (push to debit card) | Regulatory norm; instant adds cost |
| Payment intents | Stateful (persist in DB) | Stateless token | Multiple step flow needs state tracking |

---

## 10. Interview Q&A

**Q: How do you prevent double charging?**
> Idempotency keys. Client generates UUID, server stores `(merchant_api_key, idempotency_key) → response` in Redis with 24h TTL. Any retry with same key returns the original response. At the DB level, a `UNIQUE INDEX` on `(merchant_id, idempotency_key)` provides an additional hard guarantee even if Redis fails.

**Q: How do you handle a payment that gets stuck in "processing"?**
> The payment processor must respond within 30s (timeout). If timeout: circuit breaker, return error to client. A background job scans for payments stuck in `processing` state for > 5 minutes and queries the card network using the network transaction ID to determine the true outcome (either complete or cancel).

**Q: How does the ledger ensure it's always balanced?**
> Every transaction writes exactly 2+ entries in a single DB transaction. A reconciliation job runs daily to SUM all debits and credits — they must equal. If they don't, it triggers a P1 incident. The ledger is append-only, enforced by DB permissions (no UPDATE/DELETE grants on the table).

**Q: How would you scale to 10x the current load?**
> Horizontal scale of stateless payment services behind a load balancer. Redis Cluster for idempotency (already distributed). Increase DB shard count (currently 256 logical shards, easily redistributed). Add read replicas for dashboard queries. Add more Kafka partitions for event throughput. CDN for API documentation and static assets.

**Q: How do you handle a card network outage?**
> Circuit breaker opens after error threshold. All new payment requests immediately get a clear error (503 with retry guidance). Outstanding authorizations that haven't captured yet are queued in Kafka — when network recovers, the capture jobs resume. Merchants are notified via webhook `charge.network_error` event.

**Q: Why not use a NoSQL DB for payments?**
> Payments require ACID guarantees. Consider: we deduct inventory AND charge the card AND update the ledger — if any step fails, all must roll back. Eventual consistency here means potential financial loss. PostgreSQL with proper sharding is extremely scalable and battle-tested for financial workloads. Cassandra/DynamoDB are appropriate for the event log/analytics read side.

---

## Summary

```
Key Design Decisions:
  1. Idempotency keys → prevent duplicate charges (Redis + DB unique constraint)
  2. Two-phase auth/capture → merchant flexibility + fraud window
  3. Append-only ledger with double-entry → correctness + auditability
  4. PCI-isolated card vault → compliance, tokenization
  5. Synchronous fraud scoring → block bad payments before execution
  6. Kafka for async fan-out → webhooks, analytics, payouts decoupled
  7. Strong consistency (PostgreSQL) → financial data correctness non-negotiable
  8. Circuit breakers → survive card network outages gracefully

Scale targets:
  60 TPS peak → 10 stateless payment service instances
  PostgreSQL sharded by merchant_id (256 shards)
  Redis Cluster for idempotency & rate limiting
  99.99% availability → multi-region active-passive
```
