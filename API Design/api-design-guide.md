# The Complete API Design Guide
### From Fundamentals to Production-Grade Scalable APIs

> **Instructor's Note:** This guide is written as a classroom walkthrough. Read every section in order — each builds on the last. By the end, you will be able to design, build, and defend any API in a technical interview or production system.

---

## Table of Contents

1. [What is an API?](#1-what-is-an-api)
2. [API Paradigms — REST, GraphQL, gRPC, WebSockets](#2-api-paradigms)
3. [REST API Design Principles](#3-rest-api-design-principles)
4. [URL & Resource Naming](#4-url--resource-naming)
5. [HTTP Methods & Idempotency](#5-http-methods--idempotency)
6. [HTTP Status Codes](#6-http-status-codes)
7. [Request & Response Design](#7-request--response-design)
8. [Versioning Strategies](#8-versioning-strategies)
9. [Authentication & Authorization](#9-authentication--authorization)
10. [Rate Limiting & Throttling](#10-rate-limiting--throttling)
11. [Pagination, Filtering & Sorting](#11-pagination-filtering--sorting)
12. [Error Handling](#12-error-handling)
13. [Caching Strategies](#13-caching-strategies)
14. [API Gateway & Reverse Proxy](#14-api-gateway--reverse-proxy)
15. [Scalability Patterns](#15-scalability-patterns)
16. [API Security (OWASP Top 10 for APIs)](#16-api-security)
17. [API Documentation](#17-api-documentation)
18. [End-to-End Example: Designing a Payment API](#18-end-to-end-example-payment-api)
19. [Interview Cheat Sheet](#19-interview-cheat-sheet)

---

## 1. What is an API?

An **API (Application Programming Interface)** is a contract between two systems. It defines:

- **What** operations are available
- **How** to call them (input format)
- **What** to expect back (output format)
- **What** happens when something goes wrong

```
Client ──── Request ────► Server
       ◄─── Response ────
```

Think of it like a restaurant menu. The menu (API) tells you what dishes (endpoints) are available, what ingredients you can choose (parameters), and what you'll receive (response). You don't need to know how the kitchen (backend) works.

### Why Does API Design Matter?

- A **bad API** is nearly impossible to fix after release without breaking clients
- A **good API** reduces onboarding time, bugs, and support tickets
- In interviews, API design is a proxy for **systems thinking**

---

## 2. API Paradigms

### 2.1 REST (Representational State Transfer)

The most widely used style. Operates over HTTP using standard methods.

| Trait | Detail |
|---|---|
| Protocol | HTTP/HTTPS |
| Data Format | JSON (primarily), XML |
| State | Stateless |
| Coupling | Loose |
| Best For | Public APIs, CRUD-heavy services, microservices |

### 2.2 GraphQL

A query language for APIs. The client specifies exactly what data it needs.

```graphql
query {
  user(id: "123") {
    name
    email
    orders {
      id
      total
    }
  }
}
```

**When to choose GraphQL:**
- Multiple clients (mobile, web) with different data needs
- Avoiding over-fetching / under-fetching
- Rapid product iteration

**Drawback:** Complex caching, harder to rate-limit per-field.

### 2.3 gRPC (Google Remote Procedure Call)

Binary protocol using Protocol Buffers. Extremely fast and type-safe.

```proto
service UserService {
  rpc GetUser (UserRequest) returns (UserResponse);
}

message UserRequest {
  string user_id = 1;
}
```

**When to choose gRPC:**
- Internal microservice communication
- High-throughput, low-latency requirements
- Strongly typed contracts between services

### 2.4 WebSockets

Persistent, bi-directional communication channel.

```
Client ──── HTTP Upgrade ────► Server
       ◄──── Full-Duplex ─────►
```

**Use cases:** Chat apps, live dashboards, multiplayer games, stock tickers.

### Paradigm Comparison

| Feature | REST | GraphQL | gRPC | WebSocket |
|---|---|---|---|---|
| Protocol | HTTP | HTTP | HTTP/2 | TCP |
| Format | JSON | JSON | Protobuf | Any |
| Latency | Medium | Medium | Low | Very Low |
| Caching | Easy | Hard | Hard | N/A |
| Browser Support | Native | Native | Limited | Native |
| Use Case | Public APIs | Flexible queries | Internal services | Real-time |

> **Interview Tip:** When asked "REST vs GraphQL vs gRPC", talk about **trade-offs**, not which is "better". Show you understand the problem space first.

---

## 3. REST API Design Principles

REST is built on 6 architectural constraints. Know them by heart.

### Constraint 1: Uniform Interface

Every resource is identified by a URI. The interface doesn't change per client.

```
GET /users/123          ← consistent, predictable
GET /getUser?id=123     ← NOT RESTful (verb in URL)
```

### Constraint 2: Statelessness

Every request must contain all information needed to process it. The server stores **no session state**.

```
❌ Bad: Server stores session token in memory
✅ Good: Client sends JWT in every request header
```

### Constraint 3: Client-Server Separation

The UI and data storage are decoupled. Either can change independently.

### Constraint 4: Cacheability

Responses must declare whether they can be cached.

```http
Cache-Control: max-age=3600
Cache-Control: no-store
```

### Constraint 5: Layered System

The client doesn't know if it's talking to a load balancer, gateway, or actual server.

### Constraint 6: Code on Demand (Optional)

Server can send executable code (JavaScript) to the client.

---

## 4. URL & Resource Naming

### The Golden Rule: Resources are **Nouns**, not Verbs

```
❌ Bad                          ✅ Good
/getUsers                       /users
/createOrder                    /orders
/deleteProduct/5                /products/5
/getUserOrders/123              /users/123/orders
```

### Hierarchy & Nesting

Use nesting to express relationships, but **limit to 2 levels deep**.

```
/users/{userId}/orders                   ← Get all orders for a user
/users/{userId}/orders/{orderId}         ← Get a specific order
/users/{userId}/orders/{orderId}/items   ← Items in that order (max nesting)
```

> **Avoid deep nesting** like `/users/123/orders/456/items/789/reviews`. Instead, expose `/reviews/{reviewId}` as its own resource.

### Naming Conventions

| Rule | Example |
|---|---|
| Use lowercase | `/users`, not `/Users` |
| Use hyphens for multi-word | `/product-categories`, not `/productCategories` |
| Use plural nouns for collections | `/orders`, not `/order` |
| Use singular for singletons | `/users/me/profile` |

### Query Parameters vs Path Parameters

```
Path params  → identify a resource
             → /users/123

Query params → filter, sort, paginate a collection
             → /users?role=admin&sort=name&page=2
```

---

## 5. HTTP Methods & Idempotency

### The Methods

| Method | Purpose | Request Body | Idempotent | Safe |
|---|---|---|---|---|
| `GET` | Read a resource | No | ✅ Yes | ✅ Yes |
| `POST` | Create a resource | Yes | ❌ No | ❌ No |
| `PUT` | Replace a resource fully | Yes | ✅ Yes | ❌ No |
| `PATCH` | Partially update a resource | Yes | ❌ No* | ❌ No |
| `DELETE` | Remove a resource | No | ✅ Yes | ❌ No |
| `HEAD` | Like GET, but no body | No | ✅ Yes | ✅ Yes |
| `OPTIONS` | Describe available methods | No | ✅ Yes | ✅ Yes |

### Idempotency Explained

> **Idempotent:** Calling the same operation N times produces the same result as calling it once.

```
DELETE /users/123   → First call: deletes user, returns 204
DELETE /users/123   → Second call: user gone, returns 404 (or 204)
                                   ← Both are acceptable, result is the same

POST /orders        → First call: creates order #1
POST /orders        → Second call: creates order #2  ← NOT idempotent
```

### PUT vs PATCH

```json
// Existing resource
{ "name": "Alice", "email": "alice@example.com", "role": "user" }

// PUT — send the FULL resource
PUT /users/123
{ "name": "Alice", "email": "new@example.com", "role": "admin" }
// Result: All 3 fields replaced

// PATCH — send ONLY what changes
PATCH /users/123
{ "email": "new@example.com" }
// Result: Only email updated, name and role unchanged
```

> **Interview Tip:** Always mention idempotency when discussing API design. It's critical for distributed systems where retries are common.

---

## 6. HTTP Status Codes

### The 5 Categories

| Range | Meaning |
|---|---|
| `1xx` | Informational |
| `2xx` | Success |
| `3xx` | Redirection |
| `4xx` | Client Error (your fault) |
| `5xx` | Server Error (our fault) |

### The Codes You Must Know

```
200 OK               → GET/PUT/PATCH success
201 Created          → POST success (resource created)
204 No Content       → DELETE success, or PUT with no response body
206 Partial Content  → Paginated or range responses

301 Moved Permanently → Redirect (cached by browser)
304 Not Modified      → Cached response is still valid

400 Bad Request        → Invalid input / malformed JSON
401 Unauthorized       → Not authenticated (no/bad token)
403 Forbidden          → Authenticated but not permitted
404 Not Found          → Resource doesn't exist
405 Method Not Allowed → Wrong HTTP verb used
409 Conflict           → Duplicate resource / version conflict
410 Gone               → Resource permanently deleted
422 Unprocessable      → Valid JSON, but business rule violation
429 Too Many Requests  → Rate limit exceeded

500 Internal Server Error → Unexpected crash
502 Bad Gateway           → Upstream service error
503 Service Unavailable   → Server overloaded / maintenance
504 Gateway Timeout       → Upstream service timed out
```

> **Common Mistake:** Using `200` for everything and putting the real status in the body. This breaks clients, monitoring tools, and caches.

```json
// ❌ NEVER do this
HTTP/1.1 200 OK
{ "status": "error", "message": "User not found" }

// ✅ Do this
HTTP/1.1 404 Not Found
{ "error": "USER_NOT_FOUND", "message": "User with id 123 does not exist" }
```

---

## 7. Request & Response Design

### Request Headers

```http
POST /orders HTTP/1.1
Host: api.example.com
Content-Type: application/json
Accept: application/json
Authorization: Bearer eyJhbGciOiJSUzI1NiJ9...
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
X-Request-ID: req_abc123
```

| Header | Purpose |
|---|---|
| `Content-Type` | Format of the request body |
| `Accept` | Format the client wants back |
| `Authorization` | Auth token |
| `Idempotency-Key` | Prevent duplicate operations (payments!) |
| `X-Request-ID` | Trace requests through distributed systems |

### Response Body Design

Keep responses **consistent** and **predictable**.

```json
// ✅ Single resource response
{
  "data": {
    "id": "usr_123",
    "name": "Alice",
    "email": "alice@example.com",
    "created_at": "2024-01-15T10:30:00Z"
  }
}

// ✅ Collection response
{
  "data": [
    { "id": "usr_123", "name": "Alice" },
    { "id": "usr_124", "name": "Bob" }
  ],
  "pagination": {
    "page": 1,
    "per_page": 20,
    "total": 150,
    "next_cursor": "eyJpZCI6InVzcl8xMjQifQ=="
  }
}
```

### Consistent Field Naming

```json
// ✅ Pick one convention and NEVER mix
snake_case:   "created_at", "user_id", "order_total"
camelCase:    "createdAt",  "userId",  "orderTotal"

// ❌ Never mix
{ "userId": 1, "created_at": "2024-01-15", "orderTotal": 99.99 }
```

### Use ISO 8601 for Dates

```json
"created_at": "2024-01-15T10:30:00Z"      ← UTC
"created_at": "2024-01-15T10:30:00+05:30" ← With timezone offset
```

### IDs: Use Strings, Not Integers

```json
// ❌ Integer IDs leak information and cause overflow
{ "id": 1234567 }

// ✅ Opaque string IDs
{ "id": "usr_k8j2h9xm" }    // prefixed
{ "id": "550e8400-e29b-41d4-a716-446655440000" }  // UUID
```

---

## 8. Versioning Strategies

APIs must evolve without breaking existing clients. Versioning is your safety net.

### Strategy 1: URL Path Versioning (Most Common)

```
https://api.example.com/v1/users
https://api.example.com/v2/users
```

**Pros:** Obvious, easy to test in browser, easy to route  
**Cons:** URL is supposed to identify a resource, not a version

### Strategy 2: Header Versioning

```http
GET /users
Accept: application/vnd.example.v2+json
```

**Pros:** Clean URLs, RESTfully correct  
**Cons:** Hard to test in browser, less discoverable

### Strategy 3: Query Parameter Versioning

```
GET /users?version=2
```

**Pros:** Easy to implement  
**Cons:** Pollutes query string, easy to forget

### Industry Recommendation

Use **URL path versioning** for public APIs. It's explicit and developer-friendly.

### Breaking vs Non-Breaking Changes

```
✅ Non-breaking (safe to deploy):
  - Adding new optional fields to response
  - Adding new optional request parameters
  - Adding new endpoints
  - Adding new enum values (be careful!)

❌ Breaking changes (need new version):
  - Removing or renaming fields
  - Changing field types (string → integer)
  - Changing authentication scheme
  - Removing endpoints
  - Changing HTTP method for an endpoint
```

> **Interview Tip:** When asked "how do you evolve an API?", mention Postel's Law: *"Be conservative in what you send, be liberal in what you accept."*

---

## 9. Authentication & Authorization

### The Difference

```
Authentication → Who are you?       (Identity)
Authorization  → What can you do?   (Permissions)
```

### 9.1 API Keys

Simple, long-lived tokens passed in the header.

```http
GET /data
X-API-Key: sk_live_abc123xyz789
```

**Use for:** Server-to-server, internal tools  
**Don't use for:** User-facing, browser apps (can't keep secret)

### 9.2 Basic Auth

Base64-encoded `username:password` in every request.

```http
Authorization: Basic dXNlcjpwYXNzd29yZA==
```

**Only acceptable over HTTPS. Never in production APIs.**

### 9.3 OAuth 2.0

The industry standard for delegated authorization.

```
User ──► "Login with Google" ──► Google Auth Server
         Returns authorization code
         ↓
Client exchanges code for access_token + refresh_token
         ↓
Client uses access_token in API requests
         ↓
When expired, use refresh_token to get new access_token
```

**Grant Types:**

| Grant Type | Use Case |
|---|---|
| Authorization Code | Web apps with backend |
| Authorization Code + PKCE | Mobile / SPA apps |
| Client Credentials | Machine-to-machine (no user) |
| Device Flow | Smart TVs, CLI tools |

### 9.4 JWT (JSON Web Tokens)

Self-contained tokens. The server doesn't need to look up a database to validate.

```
Header.Payload.Signature
eyJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJ1c3JfMTIzIn0.signature
```

**Payload (decoded):**
```json
{
  "sub": "usr_123",
  "email": "alice@example.com",
  "roles": ["user", "admin"],
  "iat": 1705312200,
  "exp": 1705315800
}
```

**Validation checklist:**
- [ ] Verify `exp` (expiry) is not in the past
- [ ] Verify `iss` (issuer) is trusted
- [ ] Verify `aud` (audience) matches your service
- [ ] Validate signature using the public key
- [ ] **NEVER decode without verifying signature**

### 9.5 Role-Based Access Control (RBAC)

```
Roles:   admin, editor, viewer
User → has Role → Role has Permissions

admin  → create, read, update, delete
editor → create, read, update
viewer → read

// Middleware example (pseudocode)
function authorize(requiredRole) {
  return (req, res, next) => {
    if (!req.user.roles.includes(requiredRole)) {
      return res.status(403).json({ error: "FORBIDDEN" });
    }
    next();
  };
}
```

### 9.6 Scopes in OAuth

Fine-grained permissions attached to tokens.

```
scope: "read:users write:orders"
scope: "email profile"

// Tokens only allow what the scope permits
```

---

## 10. Rate Limiting & Throttling

Protect your API from abuse, DDoS, and runaway clients.

### Algorithms

#### Token Bucket (Most Common)
- Bucket holds N tokens
- Each request consumes 1 token
- Tokens refill at a constant rate
- Allows short bursts

```
Bucket capacity: 100 tokens
Refill rate: 10 tokens/second

Burst of 100 requests → all succeed (bucket empties)
Next request → wait for refill
```

#### Leaky Bucket
- Requests queue up and are processed at a fixed rate
- Smooths out traffic
- Excess requests are dropped

#### Fixed Window Counter
- Count requests in a time window (e.g., 1 minute)
- Simple but suffers from boundary spikes

#### Sliding Window Log
- Track timestamp of each request
- Most accurate, but memory-intensive

### Rate Limit Headers

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 742
X-RateLimit-Reset: 1705315800
Retry-After: 60
```

When rate limit exceeded:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
{
  "error": "RATE_LIMIT_EXCEEDED",
  "message": "Too many requests. Try again in 60 seconds."
}
```

### Rate Limit Strategies

```
Per API key          → Different limits per client tier
Per IP               → Protects unauthenticated endpoints
Per user             → Fair usage across shared keys
Per endpoint         → Expensive endpoints get tighter limits
```

---

## 11. Pagination, Filtering & Sorting

### Pagination Strategies

#### Offset/Limit (Simple, but has problems)

```
GET /orders?limit=20&offset=40   ← Skip 40, return next 20
```

**Problem:** If a new record is inserted during pagination, you skip or duplicate records.

```
Page 1: records 1-20        ← Client reads this
New record inserted at position 1
Page 2: records 21-40       ← Record #20 now pushed to page 2, skipped!
```

#### Cursor-Based Pagination (Recommended)

```
GET /orders?limit=20&after=cursor_abc123
```

The cursor is an opaque pointer to the last seen item (usually a base64-encoded ID or timestamp).

```json
{
  "data": [...],
  "pagination": {
    "next_cursor": "eyJpZCI6Im9yZF81MDAifQ==",
    "prev_cursor": "eyJpZCI6Im9yZF80ODAifQ==",
    "has_more": true
  }
}
```

**Advantages:**
- Stable as data changes
- Works with real-time data
- Used by Twitter, Facebook, Stripe

#### Page-Based Pagination

```
GET /orders?page=3&per_page=20
```

Simplest for the client but has same consistency issues as offset.

### Filtering

```
GET /orders?status=pending
GET /orders?status=pending,shipped          ← Multiple values
GET /orders?created_after=2024-01-01
GET /orders?total_gte=100&total_lte=500     ← Range filter
GET /users?q=alice                          ← Full-text search
```

### Sorting

```
GET /orders?sort=created_at                 ← Ascending (default)
GET /orders?sort=-created_at               ← Descending (leading minus)
GET /orders?sort=-created_at,total         ← Multi-field sort
```

### Sparse Fieldsets (Reduce Payload)

```
GET /users?fields=id,name,email            ← Return only these fields
```

---

## 12. Error Handling

Errors are part of your API's contract. Design them deliberately.

### The Error Response Schema

Always return a consistent error structure:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid fields.",
    "details": [
      {
        "field": "email",
        "issue": "Must be a valid email address",
        "provided_value": "not-an-email"
      },
      {
        "field": "age",
        "issue": "Must be a positive integer",
        "provided_value": -1
      }
    ],
    "request_id": "req_abc123xyz",
    "docs_url": "https://docs.example.com/errors/VALIDATION_ERROR"
  }
}
```

### Error Code Conventions

Use **machine-readable** codes (not just human messages):

```
VALIDATION_ERROR          → Input failed validation
AUTHENTICATION_REQUIRED   → No/invalid token
PERMISSION_DENIED         → Token valid, but no access
RESOURCE_NOT_FOUND        → 404
RESOURCE_ALREADY_EXISTS   → 409 duplicate
RATE_LIMIT_EXCEEDED       → 429
PAYMENT_REQUIRED          → 402
INTERNAL_ERROR            → 500 (never leak stack traces!)
SERVICE_UNAVAILABLE       → 503
```

### What NOT to Expose in Errors

```json
// ❌ Security risk — exposes internals
{
  "error": "NullPointerException at UserService.java:142",
  "stack": "java.lang.NullPointerException\n  at com.example..."
}

// ✅ Safe error
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An unexpected error occurred.",
    "request_id": "req_abc123"
  }
}
```

---

## 13. Caching Strategies

### HTTP Caching Headers

```http
// Tell the client/CDN how long to cache
Cache-Control: max-age=3600, public

// Conditional GET — client sends last ETag
If-None-Match: "abc123etag"
→ Server returns 304 Not Modified if unchanged (saves bandwidth)

// Conditional GET — client sends last modified time
If-Modified-Since: Wed, 15 Jan 2024 10:30:00 GMT
→ Server returns 304 if unchanged
```

### Cache-Control Directives

| Directive | Meaning |
|---|---|
| `public` | Can be cached by CDN and browser |
| `private` | Only browser can cache (user-specific data) |
| `no-cache` | Must revalidate before using cached version |
| `no-store` | Never cache (sensitive data) |
| `max-age=N` | Cache for N seconds |
| `s-maxage=N` | CDN cache duration (overrides max-age) |
| `must-revalidate` | Don't use stale cache |

### ETags

```
Server generates a hash of the resource content → ETag: "abc123"

Client stores it. On next request:
GET /users/123
If-None-Match: "abc123"

If resource unchanged → 304 Not Modified (no body, saves bandwidth)
If resource changed   → 200 OK with new ETag: "xyz789"
```

### Server-Side Caching Layers

```
Request Flow:
Client → CDN → API Gateway → Cache (Redis) → Database

CDN Cache    → Static assets, public API responses
Redis Cache  → User sessions, computed results, frequently read data
DB Cache     → Query result cache (e.g., PostgreSQL's shared_buffers)
```

### What to Cache vs Not

```
✅ Cache:
  - GET /products          (product catalog, changes rarely)
  - GET /categories        (rarely changes)
  - GET /users/me/profile  (private, cache per user)

❌ Don't Cache:
  - POST /orders           (mutation)
  - GET /users/me/feed     (real-time, personalized)
  - Authentication endpoints
```

---

## 14. API Gateway & Reverse Proxy

An API Gateway sits in front of your services and handles cross-cutting concerns.

```
                    ┌─────────────────────────────────┐
Client ────────────►│         API GATEWAY              │
                    │  - Authentication                │
                    │  - Rate Limiting                 │
                    │  - Request Routing               │
                    │  - SSL Termination               │
                    │  - Load Balancing                │
                    │  - Logging & Tracing             │
                    │  - Request/Response Transform    │
                    └──────────────┬──────────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              ▼                    ▼                     ▼
       User Service         Order Service         Payment Service
```

### Benefits

- Single entry point for all clients
- Centralized auth (no duplication across services)
- A/B testing and canary deployments
- API composition (aggregate multiple service calls)

### Common API Gateways

| Tool | Use Case |
|---|---|
| AWS API Gateway | Managed, serverless-friendly |
| Kong | Open-source, self-hosted, plugin ecosystem |
| NGINX | Reverse proxy + simple routing |
| Traefik | Kubernetes-native, dynamic config |
| Envoy | Service mesh integration, L7 proxy |

---

## 15. Scalability Patterns

### Horizontal Scaling

Run multiple instances behind a load balancer. Since REST is stateless, this works perfectly.

```
             Load Balancer
            /      |      \
      API-1    API-2    API-3
           \     |     /
            Database Cluster
```

### Asynchronous Processing

Don't make the client wait for slow operations.

```
// ❌ Synchronous — client waits 30 seconds
POST /reports/generate
→ 202 Accepted immediately (don't return 200, not done yet!)

// ✅ Asynchronous pattern
POST /reports
← 202 Accepted { "job_id": "job_abc123", "status_url": "/jobs/job_abc123" }

GET /jobs/job_abc123
← 200 { "status": "processing", "progress": 45 }

GET /jobs/job_abc123
← 200 { "status": "completed", "download_url": "/reports/rep_xyz" }
```

### CQRS (Command Query Responsibility Segregation)

Separate read and write operations:

```
Write Path:  POST/PUT/PATCH/DELETE → Write DB (strong consistency)
Read Path:   GET                   → Read Replica (eventual consistency)
```

### Circuit Breaker

Prevent cascading failures when a downstream service is down.

```
States:
CLOSED    → Normal operation, requests pass through
OPEN      → Service is down, fail fast (no requests sent)
HALF-OPEN → Test if service recovered (let a few requests through)

Transitions:
CLOSED → OPEN     when failure rate exceeds threshold (e.g., 50% in 60s)
OPEN   → HALF-OPEN after timeout (e.g., 30 seconds)
HALF-OPEN → CLOSED if test requests succeed
HALF-OPEN → OPEN   if test requests fail
```

### Idempotency Keys for Safe Retries

```http
POST /payments
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000

{
  "amount": 9999,
  "currency": "USD",
  "card_token": "tok_abc123"
}
```

Server stores the key and result. If the same key is sent again:
- If still processing → return `409 Conflict` or `202 Accepted`
- If completed → return the **original response** (no duplicate charge!)

---

## 16. API Security

### OWASP API Security Top 10

#### 1. Broken Object Level Authorization (BOLA/IDOR)
The most common API vulnerability.

```
// ❌ Vulnerable
GET /orders/12345   ← User A can access User B's orders by guessing ID

// ✅ Fixed — always validate ownership
GET /orders/12345
→ Check: orders.user_id == authenticated_user.id
→ If not, return 403 Forbidden
```

#### 2. Broken Authentication

```
❌ Storing passwords in plain text
❌ Accepting tokens in query string: /api?token=abc (logged in server logs!)
❌ No token expiry
✅ Always use HTTPS
✅ Short-lived access tokens (15 min) + refresh tokens
✅ Tokens in Authorization header only
```

#### 3. Excessive Data Exposure

```json
// ❌ Returning full user object to everyone
{
  "id": "usr_123",
  "name": "Alice",
  "email": "alice@example.com",
  "password_hash": "$2b$10$...",         ← NEVER
  "ssn": "123-45-6789",                  ← NEVER
  "internal_notes": "VIP customer"
}

// ✅ Return only what's needed
{
  "id": "usr_123",
  "name": "Alice",
  "email": "alice@example.com"
}
```

#### 4. Rate Limiting (Covered in Section 10)

#### 5. Broken Function Level Authorization

```
// Endpoint is accessible but shouldn't be
DELETE /users/123            ← Any user can delete any user

// ✅ Check both authentication AND authorization
→ Is the user authenticated? (401 if not)
→ Does the user have permission? (403 if not)
→ Does the user own this resource? (403 if not)
```

#### 6. Mass Assignment

```json
// ❌ Passing all request fields directly to the model
User.update(request.body)   ← Attacker can set: { "role": "admin" }

// ✅ Explicitly allowlist fields
User.update({
  name: request.body.name,
  email: request.body.email
  // role is NOT here — can't be mass-assigned
})
```

#### 7. Security Misconfiguration

```
❌ Debug endpoints exposed in production (/debug, /actuator/env)
❌ Default admin passwords
❌ CORS set to * for authenticated endpoints
❌ Verbose error messages with stack traces
✅ Audit your exposed endpoints regularly
```

#### 8. Injection

```
❌ SQL Injection
SELECT * FROM users WHERE id = '{userId}'   ← Attacker passes: 1' OR '1'='1

✅ Use parameterized queries
SELECT * FROM users WHERE id = $1   ← [userId]
```

#### 9. Improper Assets Management

```
❌ Old API versions still live: /v1/users (forgotten, unpatched)
✅ Deprecate and remove old versions
✅ Document all active endpoints
```

#### 10. Insufficient Logging & Monitoring

```
Must log:
- Authentication events (success and failure)
- Authorization failures
- Input validation failures
- All 4xx and 5xx responses
- Rate limit hits

Don't log:
- Passwords, tokens, card numbers, PII
```

### HTTPS & CORS

```
// HTTPS — Always, no exceptions
// Redirect HTTP → HTTPS

// CORS — Be restrictive
Access-Control-Allow-Origin: https://app.example.com    ← Specific origin
Access-Control-Allow-Origin: *                          ← OK only for public read-only APIs

// For authenticated APIs, NEVER use wildcard with credentials
Access-Control-Allow-Credentials: true
Access-Control-Allow-Origin: *                          ← INVALID! Browser will block this
```

---

## 17. API Documentation

### What Good Documentation Includes

1. **Getting Started** — Auth setup, first API call in 5 minutes
2. **Authentication Guide** — How to get tokens, refresh them
3. **Endpoint Reference** — Every endpoint, method, params, response
4. **Error Reference** — All error codes and what they mean
5. **Code Examples** — In multiple languages (curl, Python, JavaScript, Go)
6. **Changelog** — What changed in each version
7. **SDKs** — If your API is public-facing

### OpenAPI / Swagger Specification

The industry standard for API documentation. Write it as YAML or JSON:

```yaml
openapi: "3.0.0"
info:
  title: "User Service API"
  version: "1.0.0"

paths:
  /users/{userId}:
    get:
      summary: "Get a user by ID"
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: string
      responses:
        "200":
          description: "User found"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/User"
        "404":
          description: "User not found"

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: string
          example: "usr_123"
        name:
          type: string
          example: "Alice"
        email:
          type: string
          format: email
```

---

## 18. End-to-End Example: Payment API

Let's design a **Payment API** from scratch, applying everything we've learned.

### Step 1: Define the Resources

```
/payments           → Payment transactions
/refunds            → Refund requests
/payment-methods    → Stored cards/bank accounts
/webhooks           → Event subscriptions
```

### Step 2: Define the Endpoints

```
POST   /payments                      → Initiate a payment
GET    /payments/{paymentId}          → Get payment status
GET    /payments?user_id=x&status=y  → List/filter payments
POST   /payments/{paymentId}/capture  → Capture an authorized payment
POST   /refunds                       → Issue a refund

POST   /payment-methods               → Save a card
GET    /payment-methods               → List saved methods
DELETE /payment-methods/{methodId}    → Remove saved card

POST   /webhooks                      → Register a webhook URL
GET    /webhooks                      → List registered webhooks
DELETE /webhooks/{webhookId}          → Unregister
```

### Step 3: Request & Response Examples

#### Create a Payment

```http
POST /v1/payments
Authorization: Bearer eyJhbGciOiJSUzI1NiJ9...
Content-Type: application/json
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000

{
  "amount": 9999,
  "currency": "USD",
  "payment_method_id": "pm_card_123",
  "description": "Order #ORD-789 at ShopName",
  "metadata": {
    "order_id": "ORD-789",
    "customer_id": "cust_456"
  },
  "capture_method": "automatic"
}
```

```http
HTTP/1.1 201 Created
Location: /v1/payments/pay_abc123

{
  "data": {
    "id": "pay_abc123",
    "status": "succeeded",
    "amount": 9999,
    "currency": "USD",
    "payment_method": {
      "id": "pm_card_123",
      "type": "card",
      "last4": "4242",
      "brand": "visa"
    },
    "description": "Order #ORD-789 at ShopName",
    "metadata": {
      "order_id": "ORD-789",
      "customer_id": "cust_456"
    },
    "created_at": "2024-01-15T10:30:00Z",
    "idempotency_key": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

#### Payment Failed

```http
HTTP/1.1 402 Payment Required

{
  "error": {
    "code": "CARD_DECLINED",
    "message": "Your card was declined.",
    "decline_code": "insufficient_funds",
    "payment_id": "pay_abc123",
    "request_id": "req_xyz789",
    "docs_url": "https://docs.example.com/errors/CARD_DECLINED"
  }
}
```

### Step 4: Security Considerations

```
✅ HTTPS only
✅ Idempotency keys on all POST /payments requests
✅ Store card tokens, never raw card numbers (PCI-DSS compliance)
✅ Validate ownership: payment.user_id == authenticated user
✅ Webhook signature verification (HMAC-SHA256)
✅ Rate limit: 100 payments/minute per API key
✅ Log all payment events (not card numbers)
✅ Audit log for every payment state change
```

### Step 5: Webhook Design

Push events to clients instead of making them poll.

```
Event Types:
payment.succeeded
payment.failed
payment.refunded
payment.disputed

Payload:
{
  "id": "evt_abc123",
  "type": "payment.succeeded",
  "created_at": "2024-01-15T10:30:05Z",
  "data": {
    "payment_id": "pay_abc123",
    "amount": 9999,
    "currency": "USD"
  }
}

Delivery:
- POST to registered webhook URL
- Include Stripe-Signature header (HMAC-SHA256)
- Retry with exponential backoff: 5s, 30s, 5m, 1h, 24h
- Client must return 200 within 5 seconds
```

### Step 6: Scalability Design

```
Architecture:
  Client → CDN → API Gateway (rate limiting, auth)
               → Payment Service (stateless, N replicas)
               → Message Queue (Kafka) → Payment Processor
                                       → Notification Service
               → PostgreSQL (payments, idempotency keys)
               → Redis (rate limiting counters, sessions)

Idempotency Key Storage:
  Redis: idempotency:{key} → { status, response } TTL 24h

Payment State Machine:
  PENDING → PROCESSING → SUCCEEDED
                      → FAILED
          → AUTHORIZED → CAPTURED
                       → VOIDED
  SUCCEEDED → REFUNDED
```

---

## 19. Interview Cheat Sheet

### The 10 Questions Every Interviewer Asks

#### Q1: "Design an API for [feature X]"

**Framework to answer:**
1. Clarify requirements (users, scale, SLAs)
2. Define resources (nouns)
3. Define operations (CRUD + custom actions)
4. Define request/response schemas
5. Discuss versioning
6. Discuss auth
7. Discuss rate limiting
8. Discuss error handling
9. Discuss scalability (async, caching, idempotency)
10. Discuss security

---

#### Q2: "REST vs GraphQL vs gRPC — when do you use each?"

```
REST   → Public APIs, simple CRUD, when clients are diverse
GraphQL → Multiple clients with different data needs, avoid over-fetching
gRPC   → Internal microservices, high throughput, strongly-typed contracts
```

---

#### Q3: "How do you handle versioning?"

> "I prefer URL path versioning (`/v1/`, `/v2/`) for public APIs because it's explicit. I distinguish between breaking and non-breaking changes — for non-breaking changes I can add fields to existing versions. For breaking changes I create a new version and give clients a deprecation window, typically 6-12 months."

---

#### Q4: "How do you prevent duplicate payments?"

> "Idempotency keys. The client generates a UUID and sends it with every payment request as `Idempotency-Key`. We store the key and result in Redis with a 24-hour TTL. If the same key arrives again (due to retry), we return the original response without processing again."

---

#### Q5: "How do you rate limit an API?"

> "Token bucket algorithm in Redis. Each API key has a token bucket. A background process refills at a fixed rate. Each request atomically decrements the bucket using `DECR`. If bucket is empty, return 429 with `Retry-After` header. Different tiers get different bucket sizes."

---

#### Q6: "How do you handle breaking changes?"

> "API versioning. Non-breaking changes go into the existing version. Breaking changes (removing fields, changing types, removing endpoints) go into a new version. Old version gets deprecated with a sunset header and removal date announced 6+ months in advance."

---

#### Q7: "How do you secure an API?"

> "Defense in depth: HTTPS everywhere. JWT with short expiry (15 min). RBAC for authorization. Always validate ownership (BOLA prevention). Input validation on all fields. Rate limiting. Parameterized queries. Never expose internals in errors. Audit logs for sensitive operations."

---

#### Q8: "What's the difference between 401 and 403?"

```
401 Unauthorized → You haven't proven who you are (no token, invalid token)
403 Forbidden    → I know who you are, but you're not allowed to do this
```

---

#### Q9: "How do you design pagination for a large dataset?"

> "Cursor-based pagination. Rather than offset/limit which has consistency issues when data changes between pages, I use an opaque cursor (base64-encoded last-seen ID or timestamp). The client sends `?after=cursor_abc` and gets back the next page plus a new cursor. This is stable even when rows are inserted or deleted."

---

#### Q10: "How would you make your API scalable to 10 million requests/day?"

> "Start stateless — no server-side session. Horizontal scaling behind a load balancer. CDN for GET responses that don't change often. Redis caching for hot data. Async processing for heavy operations (job queue + polling or webhooks). Database read replicas for read-heavy traffic. Circuit breakers to prevent cascade failures. Rate limiting to prevent abuse."

---

### Quick Reference Card

```
Resource Naming   → Nouns, plural, lowercase, hyphens
HTTP Methods      → GET(read) POST(create) PUT(replace) PATCH(update) DELETE(remove)
Idempotent        → GET, PUT, DELETE (not POST, not PATCH)
Status Codes      → 200 201 204 | 400 401 403 404 409 422 429 | 500 502 503
Versioning        → URL path (/v1/), breaking vs non-breaking
Auth              → OAuth2 + JWT, scopes, RBAC
Rate Limit        → Token bucket, 429 + Retry-After
Pagination        → Cursor-based > offset-based
Errors            → Machine-readable codes, no stack traces, request_id
Caching           → Cache-Control, ETag, CDN for public, Redis for private
Security          → BOLA, mass assignment, input validation, no data exposure
Idempotency       → Idempotency-Key header for POST mutations (payments!)
```

---

## Further Reading

| Topic | Resource |
|---|---|
| REST Constraints | Roy Fielding's Dissertation (Chapter 5) |
| OpenAPI Spec | [openapi.org](https://www.openapis.org/) |
| OWASP API Security | [owasp.org/API-Security](https://owasp.org/www-project-api-security/) |
| OAuth 2.0 | [oauth.net/2](https://oauth.net/2/) |
| JWT | [jwt.io](https://jwt.io/) |
| HTTP Semantics | RFC 9110 |
| Stripe API (best in class) | [stripe.com/docs/api](https://stripe.com/docs/api) |
| GitHub API (best in class) | [docs.github.com/rest](https://docs.github.com/en/rest) |

---

*Master the concepts, not just the rules. Every design decision is a trade-off — know what you're trading and why.*
