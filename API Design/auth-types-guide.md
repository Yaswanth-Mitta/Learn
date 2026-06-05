# The Complete Authentication Guide
### For SDE 1 Backend Interviews and Real-World System Design

> **Instructor's Note:** This guide is written as if I am teaching you in a classroom. Read it end to end once, then come back to the tables, diagrams, and interview questions for revision. If you understand this file well, you can answer most SDE 1 backend interview questions on authentication with clarity and confidence.

---

## Table of Contents

1. [What Is Authentication?](#1-what-is-authentication)
2. [Authentication vs Authorization](#2-authentication-vs-authorization)
3. [Why Authentication Matters in Backend Systems](#3-why-authentication-matters-in-backend-systems)
4. [The Main Authentication Types You Must Know](#4-the-main-authentication-types-you-must-know)
5. [Session-Based Authentication](#5-session-based-authentication)
6. [Token-Based Authentication](#6-token-based-authentication)
7. [JWT Authentication](#7-jwt-authentication)
8. [Opaque Token Authentication](#8-opaque-token-authentication)
9. [API Key Authentication](#9-api-key-authentication)
10. [Basic Authentication](#10-basic-authentication)
11. [OAuth 2.0](#11-oauth-20)
12. [OpenID Connect (OIDC)](#12-openid-connect-oidc)
13. [Single Sign-On (SSO)](#13-single-sign-on-sso)
14. [Multi-Factor Authentication (MFA)](#14-multi-factor-authentication-mfa)
15. [Passwordless Authentication](#15-passwordless-authentication)
16. [Service-to-Service Authentication](#16-service-to-service-authentication)
17. [Authentication in Microservices](#17-authentication-in-microservices)
18. [Cookies, Headers, and Storage Choices](#18-cookies-headers-and-storage-choices)
19. [How Passwords Should Be Stored](#19-how-passwords-should-be-stored)
20. [Common Authentication Flows](#20-common-authentication-flows)
21. [When To Use What](#21-when-to-use-what)
22. [Security Risks and Best Practices](#22-security-risks-and-best-practices)
23. [Most Asked SDE 1 Interview Questions and Answers](#23-most-asked-sde-1-interview-questions-and-answers)
24. [Quick Revision Cheat Sheet](#24-quick-revision-cheat-sheet)
25. [Authentication Types Summary Table](#25-authentication-types-summary-table)
26. [Differences Table](#26-differences-table)

---

## 1. What Is Authentication?

**Authentication** means verifying **who the user or system is**.

It answers this question:

> "Are you really the user, service, or application you claim to be?"

Examples:

- A user enters email and password to log in.
- A mobile app sends a bearer token with each API request.
- One microservice proves its identity to another using mutual TLS or a signed token.

Authentication happens **before** a system decides what actions are allowed.

---

## 2. Authentication vs Authorization

This is the most commonly asked confusion point in interviews.

| Concept | Meaning | Question It Answers | Example |
|---|---|---|---|
| Authentication | Verifying identity | Who are you? | Login with password or token |
| Authorization | Verifying permissions | What can you do? | Can this user delete orders? |

### Simple Analogy

- **Authentication**: Showing your company ID card at the office gate.
- **Authorization**: Whether you can enter only the lobby, or also the server room.

### Interview-Ready Line

> Authentication establishes identity. Authorization establishes access level.

---

## 3. Why Authentication Matters in Backend Systems

Authentication is not just login UI logic. In backend systems it protects:

- user accounts
- payments and wallet operations
- internal admin APIs
- service-to-service calls
- data privacy and compliance
- auditability and accountability

If authentication is weak, the rest of the system is already compromised.

---

## 4. The Main Authentication Types You Must Know

For SDE 1 backend interviews, these are the core types you should know well:

1. Session-based authentication
2. Token-based authentication
3. JWT authentication
4. Opaque token authentication
5. API key authentication
6. Basic authentication
7. OAuth 2.0
8. OpenID Connect (OIDC)
9. Single Sign-On (SSO)
10. Multi-Factor Authentication (MFA)
11. Passwordless authentication
12. Service-to-service authentication

You do not need to memorize every RFC. You do need to understand:

- how each method works
- where it is used
- trade-offs
- common failures
- which one to choose in real systems

---

## 5. Session-Based Authentication

Session-based authentication is the traditional web approach.

### How It Works

1. User logs in with username and password.
2. Server validates credentials.
3. Server creates a **session** in server-side storage.
4. Server sends a **session ID** back to the client, usually in a cookie.
5. On later requests, the client sends the session ID.
6. Server looks up the session and identifies the user.

### Mermaid Flow

```mermaid
%%{init: {'theme':'dark', 'themeVariables': { 'primaryTextColor':'#fff', 'primaryBorderColor':'#fff'}}}%%
sequenceDiagram
  participant U as User Browser
  participant A as App Server
  participant S as Session Store

  U->>A: POST /login (email, password)
  A->>A: Validate credentials
  A->>S: Create session
  S-->>A: session_id
  A-->>U: Set-Cookie: session_id=abc123
  U->>A: GET /profile + Cookie(session_id)
  A->>S: Lookup session_id
  S-->>A: user_id
  A-->>U: Return profile
```

### Example

```http
POST /login
Content-Type: application/json

{
  "email": "alice@example.com",
  "password": "StrongPassword123"
}
```

Response:

```http
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax
```

### Pros

- easy to understand
- server can revoke sessions immediately
- good fit for traditional web apps
- session data can store user context centrally

### Cons

- server must store session state
- scaling requires shared session store like Redis
- not as clean for distributed stateless APIs

### When To Use

- server-rendered web applications
- admin dashboards
- systems where immediate logout and revocation matter

### Interview Tip

If asked how sessions scale horizontally, say: use a shared session store such as Redis, or use sticky sessions with caution.

---

## 6. Token-Based Authentication

In token-based authentication, the client receives a token after login and sends it with each request.

Usually the token is sent in the Authorization header.

```http
Authorization: Bearer <token>
```

### General Flow

1. User logs in.
2. Server issues a token.
3. Client stores the token.
4. Client sends token with each request.
5. Server validates token and serves the request.

### Pros

- good for stateless APIs
- works well for mobile apps and SPAs
- easy to use across distributed systems

### Cons

- token revocation can be harder than sessions
- token leakage is dangerous
- storage choice on client matters a lot

### When To Use

- REST APIs
- mobile applications
- frontend SPA with backend APIs
- microservices with gateway-based auth

---

## 7. JWT Authentication

JWT stands for **JSON Web Token**. It is a self-contained token format.

### Structure

A JWT has 3 parts:

1. Header
2. Payload
3. Signature

```text
xxxxx.yyyyy.zzzzz
```

### Example Payload

```json
{
  "sub": "user_123",
  "role": "admin",
  "iat": 1710000000,
  "exp": 1710003600
}
```

### How It Works

- server signs the token
- client stores the token
- client sends it on every request
- server verifies signature and checks claims like `exp`

### Mermaid Flow

```mermaid
%%{init: {'theme':'dark', 'themeVariables': { 'primaryTextColor':'#fff', 'primaryBorderColor':'#fff'}}}%%
flowchart LR
  A[User logs in] --> B[Server validates credentials]
  B --> C[Server creates signed JWT]
  C --> D[Client stores JWT]
  D --> E[Client sends JWT in Authorization header]
  E --> F[Server verifies signature and claims]
  F --> G[Access granted or denied]
```

### Pros

- stateless validation
- no session lookup needed for every request
- good for distributed APIs
- useful when claims are needed across services

### Cons

- revocation is difficult without extra mechanisms
- token can become large
- developers sometimes put sensitive data in payload, which is a mistake
- expiry and refresh logic must be designed carefully

### Important Clarification

JWT is a **token format**, not a complete authentication system by itself.

### What Not To Store in JWT Payload

- passwords
- OTPs
- secrets
- highly sensitive personal data

JWT is signed, not necessarily encrypted.

### Access Token and Refresh Token Pattern

Common design:

- short-lived **access token** for API access
- long-lived **refresh token** to obtain a new access token

### Example

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### When To Use

- stateless backend APIs
- mobile apps
- distributed systems where central session lookup should be avoided

### When Not To Use Blindly

- if you need instant revocation with no extra infrastructure
- if your team cannot manage token expiry, rotation, blacklist, and signing key hygiene properly

---

## 8. Opaque Token Authentication

An opaque token is a random string with no meaning to the client.

Example:

```text
7f92b17a-5fa2-4fdb-a0b2-2f0d0b8f1234
```

Unlike JWT, the token itself does not carry readable claims. The server must look it up in storage or call an authorization server.

### Pros

- easy revocation
- less risk of leaking business data in token payload
- simple security model

### Cons

- requires storage or introspection call
- adds latency compared to local JWT verification

### When To Use

- enterprise auth systems
- high-control environments
- systems prioritizing revocation and central control

### JWT vs Opaque Token

| Point | JWT | Opaque Token |
|---|---|---|
| Validation | Local signature check | Server lookup or introspection |
| Revocation | Harder | Easier |
| Performance | Faster at runtime | More lookup cost |
| Payload visibility | Claims visible if decoded | No readable claims |

---

## 9. API Key Authentication

API keys identify the calling application or client, not always the end user.

### Example

```http
GET /v1/weather
X-API-Key: sk_live_abc123
```

or

```http
Authorization: ApiKey sk_live_abc123
```

### Common Uses

- public developer APIs
- internal tools
- third-party integrations
- low-complexity machine access

### Pros

- simple to implement
- easy for external developers to use
- good for rate limiting and client identification

### Cons

- weaker than user-centric auth methods
- usually no user identity
- if leaked, attacker can use it directly
- often needs IP restriction, quotas, or secret rotation

### When To Use

- server-to-server or app-to-API identification
- external API onboarding
- non-user-specific access patterns

### When Not To Use

- for high-value user sessions
- as the only protection for sensitive personal data

---

## 10. Basic Authentication

Basic authentication sends username and password in base64-encoded form.

### Example

```http
Authorization: Basic YWxpY2U6cGFzc3dvcmQ=
```

This is **not encryption**. It is only encoding.

### Pros

- extremely simple
- supported by many tools and protocols

### Cons

- credentials are repeatedly sent
- dangerous without HTTPS
- poor fit for modern applications

### When To Use

- internal tools over HTTPS
- temporary testing setups
- legacy integrations

```

### Important Clarification

Base64 is **not encryption**. It is only encoding.

### When It Is Acceptable

- internal tools over HTTPS
- temporary scripts
- legacy systems

### Why It Is Usually Avoided

- credentials sent every request
- poor user experience for modern clients
- weak credential hygiene compared to tokens or sessions

### Interview Line

> Basic auth should only be considered over HTTPS, and even then it is mostly for simple or legacy integrations, not modern user authentication.

---

## 13. OAuth 2.0

### What It Is

OAuth 2.0 is an **authorization framework**, not authentication by itself.

It allows one application to obtain limited access to a user's resources without sharing the user's password.

Classic example:

- You click "Login with Google"
- Your app does not see the user's Google password
- Google authorizes access and issues tokens

### Main Actors

| Actor | Role |
|---|---|
| Resource Owner | Usually the user |
| Client | The app requesting access |
| Authorization Server | Issues tokens |
| Resource Server | Hosts protected resources |

### Common Grant Types You Should Know

| Grant Type | Use Case |
|---|---|
| Authorization Code | Web/mobile apps via backend or PKCE |
| Client Credentials | Service-to-service access |
| Refresh Token | Renewing short-lived access tokens |

### High-Level Flow

```mermaid
%%{init: {'theme':'dark', 'themeVariables': { 'primaryTextColor':'#fff', 'primaryBorderColor':'#fff'}}}%%
sequenceDiagram
  participant U as User
  participant C as Client App
  participant O as OAuth Provider
  participant R as Resource Server

  U->>C: Click login with provider
  C->>O: Redirect for consent
  O-->>U: Ask for consent/login
  O-->>C: Return authorization code
  C->>O: Exchange code for tokens
  O-->>C: Access token / refresh token
  C->>R: Call API with access token
  R-->>C: Protected data
```

### Why OAuth Matters in Interviews

Because many candidates incorrectly say OAuth is authentication. Better answer:

> OAuth is mainly for delegated authorization. If you want identity information like who the user is, you typically use OpenID Connect on top of OAuth 2.0.

---

## 14. OpenID Connect (OIDC)

### What It Is

OIDC is an identity layer built on top of OAuth 2.0. It adds authentication and user identity information.

### What It Adds

- ID token
- standard user identity claims
- standard login/userinfo flows

Example ID token claims:

```json
{
	"sub": "248289761001",
	"email": "alice@example.com",
	"name": "Alice"
}
```

### When to Use

- social login
- enterprise login with Google, Microsoft, Okta, Auth0
- SSO systems

### Interview Line

> OAuth gives delegated access; OIDC adds identity so the client can know which user authenticated.

---

## 15. Single Sign-On (SSO)

### What It Is

SSO lets a user authenticate once and then access multiple applications without logging in again for each one.

Typical protocols:

- OIDC
- SAML

### Example

An employee logs into Okta once and can then access Jira, Slack, internal dashboard, and admin portal.

### Benefits

- better user experience
- centralized identity management
- centralized policy enforcement

### Trade-Offs

- dependency on identity provider
- outage blast radius if IdP fails
- configuration complexity

---

## 16. Multi-Factor Authentication (MFA)

### What It Is

MFA requires two or more proofs from different categories.

Examples:

- password + OTP
- password + authenticator app
- password + hardware security key

### Why It Matters

Even if a password leaks, account takeover becomes harder.

### Common MFA Methods

| Method | Security | Notes |
|---|---|---|
| SMS OTP | Medium | Better than password only, but SIM-swap risk |
| Authenticator app | High | Common practical choice |
| Push approval | High | Convenient but needs anti-fatigue controls |
| Hardware key | Very high | Best for sensitive accounts |

### When to Use

- admin accounts
- finance/payment features
- enterprise logins
- suspicious login or risk-based flows

---

## 17. Passwordless Authentication

### What It Is

User authenticates without a traditional password.

Examples:

- magic link via email
- OTP login
- passkeys/WebAuthn

### Why It Is Growing

- improves user experience
- removes password reuse problem
- reduces phishing risk with strong mechanisms like passkeys

### Interview Insight

Passwordless is not one single protocol. It is a category of approaches.

---

## 18. Service-to-Service Authentication

Backend interviews increasingly expect you to discuss this.

### Common Methods

1. OAuth client credentials
2. Mutual TLS (mTLS)
3. Signed JWT between services
4. Cloud workload identity such as IAM roles/service accounts

### Mutual TLS (mTLS)

Both client and server present certificates.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': { 'primaryTextColor':'#fff', 'primaryBorderColor':'#fff'}}}%%
flowchart LR
  A[Service A] -->|Client cert| B[Service B]
  B -->|Server cert| A
  B --> C[Trust established]
```

### When to Use mTLS

- internal zero-trust networks
- highly sensitive service communication
- regulated environments

### Client Credentials Flow

Best for non-user machine identity.

```text
Service A authenticates itself as a client and gets an access token to call Service B.
```

---

## 19. Authentication for Microservices

In microservices, authentication is not only at login. It is also about identity propagation and trust boundaries.

### Common Pattern

- user logs in through auth service
- API gateway validates token
- gateway forwards identity context to downstream services
- internal services either trust gateway headers carefully or revalidate token

```mermaid
%%{init: {'theme':'dark', 'themeVariables': { 'primaryTextColor':'#fff', 'primaryBorderColor':'#fff'}}}%%
flowchart LR
  U[User] --> G[API Gateway]
  G --> A[Auth Service]
  G --> O[Order Service]
  G --> P[Payment Service]
  G --> N[Notification Service]
```

### Key Design Questions

- Does every service validate token itself?
- Do services trust only the gateway?
- How is token revocation handled across services?
- How are service identities managed internally?

### Strong Interview Answer

For an SDE 1 backend interview, say:

> At the edge, I would validate the user token at the API gateway. For sensitive downstream services, I would either propagate signed user context or allow services to verify the token independently, depending on latency, trust boundary, and operational simplicity.

---

## 20. How Passwords Should Be Stored

Never store plain text passwords.

### Correct Approach

- hash password with strong password hashing algorithm
- add salt
- compare hashes during login

Common choices:

- bcrypt
- scrypt
- Argon2

### Why Not SHA-256 Alone?

Fast hashes are bad for password storage because attackers can brute force them quickly.

### Login Example

```text
User password -> password hashing function + salt -> stored hash
```

### Interview Line

> Passwords should be stored using adaptive password-hashing algorithms like bcrypt or Argon2, not plain hashing algorithms such as SHA-256 alone.

---

## 21. Refresh Tokens, Rotation, and Revocation

### Access Token vs Refresh Token

| Token | Lifetime | Purpose |
|---|---|---|
| Access token | Short | Call APIs |
| Refresh token | Longer | Obtain new access token |

### Recommended Pattern

- short-lived access token
- long-lived refresh token
- refresh token stored more securely
- rotate refresh token on use

### Why Rotation Matters

If a stolen refresh token is reused after rotation, you can detect suspicious replay and invalidate the session chain.

### Revocation Strategies

| Strategy | How It Works |
|---|---|
| Session deletion | Delete server-side session |
| Token blacklist | Store revoked token IDs |
| Short expiry | Limit damage window |
| Versioning | Invalidate all old tokens after credential change |
| Introspection | Central server decides token validity |

---

## 22. Common Backend Authentication APIs

Typical endpoints:

```http
POST /auth/register
POST /auth/login
POST /auth/logout
POST /auth/refresh
POST /auth/forgot-password
POST /auth/reset-password
POST /auth/verify-email
POST /auth/mfa/verify
GET  /me
```

### Example Login Response

```json
{
	"accessToken": "eyJhbGciOi...",
	"refreshToken": "rt_123456",
	"expiresIn": 900,
	"user": {
		"id": "user_42",
		"email": "alice@example.com",
		"role": "user"
	}
}
```

### Backend Checks on Protected Request

1. extract session or token
2. validate signature or lookup state
3. verify expiry
4. verify revocation
5. map principal to request context
6. enforce authorization

---

## 23. Security Risks and Best Practices

### Common Risks

| Risk | Explanation |
|---|---|
| Credential stuffing | Attackers use leaked passwords from other sites |
| Brute force | Repeated guessing of passwords or OTPs |
| Token theft | Access token or session cookie gets stolen |
| CSRF | Browser sends authenticated cookie automatically |
| XSS | Malicious script steals tokens/data |
| Session fixation | Attacker forces victim to use known session ID |
| Replay attacks | Reusing intercepted credentials/tokens |

### Best Practices

- use HTTPS everywhere
- hash passwords with bcrypt, scrypt, or Argon2
- keep access tokens short-lived
- store cookies with `HttpOnly`, `Secure`, and appropriate `SameSite`
- implement rate limiting on login and OTP endpoints
- support MFA for sensitive accounts
- rotate refresh tokens
- audit login, logout, password reset, and suspicious activity
- avoid putting secrets in URLs
- do not store sensitive tokens insecurely in frontend-accessible storage without understanding the XSS trade-off

### Cookies vs Local Storage Interview Angle

Say this carefully:

> If using browser clients, `HttpOnly` secure cookies reduce JavaScript access and help against token theft via XSS, but cookie-based auth needs CSRF protections. Storing bearer tokens in local storage avoids CSRF by default but increases XSS exposure risk.

---

## 24. When to Use What

This is one of the most useful sections for interviews.

| Situation | Best Fit | Why |
|---|---|---|
| Traditional web app | Session auth | Easy cookie flow and revocation |
| Public REST API | Bearer token or JWT | Good API interoperability |
| Enterprise identity | OIDC + SSO | Standard user identity and centralized login |
| Third-party delegated access | OAuth 2.0 | User can grant limited access without sharing password |
| Internal machine-to-machine APIs | Client credentials / mTLS | Strong non-user identity |
| Simple partner integration | API key | Lightweight client identification |
| High-security admin access | Session or OIDC + MFA | Better control and stronger security |
| Multi-service distributed backend | JWT or opaque token with gateway | Easier propagation and service validation |

### Decision Rule

- Need browser-friendly web login with strong logout control: choose sessions.
- Need scalable API auth for distributed clients: choose access tokens.
- Need delegated access to another platform: choose OAuth 2.0.
- Need identity from external provider: choose OIDC.
- Need service identity: choose client credentials, workload identity, or mTLS.

---

## 25. End-to-End Interview Example

### Problem

Design authentication for an e-commerce backend with:

- web app
- mobile app
- admin panel
- internal microservices

### Practical Design

#### For customer web app

- OIDC or app-managed login
- short-lived access token in secure cookie or session-based auth
- refresh token rotation

#### For mobile app

- token-based auth
- short-lived access token
- refresh token stored securely in mobile secure storage

#### For admin panel

- session or OIDC login
- mandatory MFA
- strict audit logging

#### For internal services

- service accounts or client credentials
- optionally mTLS between critical services

#### For API gateway

- validate user token at edge
- attach identity context for downstream use

### Good Interview Explanation

> I would separate human authentication from service authentication. Human users would log in through an auth system issuing short-lived access tokens and rotating refresh tokens. Admins would require MFA. Internal services would not reuse user credentials; they would use service identities such as client credentials or mTLS. For browser clients, I would prefer secure cookies or session-based auth depending on revocation and UX needs.

---

## 26. Most Asked Interview Q&A

### 1. What is the difference between authentication and authorization?

Authentication verifies identity. Authorization verifies permissions after identity is known.

### 2. What is the difference between session-based and token-based authentication?

Session-based auth stores state on the server and usually sends a session ID in a cookie. Token-based auth sends a token on each request, often as a bearer token.

### 3. Is JWT stateful or stateless?

JWT validation can be stateless if the server only verifies signature and expiry locally. In practice, many JWT systems still introduce state for refresh tokens, revocation, device tracking, or logout control.

### 4. Why should access tokens be short-lived?

To reduce damage if stolen. Smaller validity window means lower attacker opportunity.

### 5. Why do we need refresh tokens?

They let the system issue new short-lived access tokens without forcing the user to log in repeatedly.

### 6. What is OAuth 2.0?

An authorization framework that allows delegated access without exposing the user's password to the client app.

### 7. Is OAuth the same as authentication?

No. OAuth is for authorization. OIDC extends OAuth to include authentication and identity.

### 8. What is OpenID Connect?

An identity layer on top of OAuth 2.0 that adds ID tokens and user identity claims.

### 9. When would you use API keys?

For identifying calling applications or simple machine integrations, usually not for end-user login.

### 10. Why is Basic auth weak?

Because credentials are sent in every request. Even though it can be protected by HTTPS, it lacks the flexibility and safety of modern token/session systems.

### 11. How do you implement logout with JWT?

Possible approaches:

- use short-lived access tokens
- revoke refresh tokens
- maintain blacklist for sensitive use cases
- version tokens per user/session

### 12. How do you secure cookies?

Use `HttpOnly`, `Secure`, and suitable `SameSite`; also protect against CSRF where needed.

### 13. How should passwords be stored?

Using bcrypt, scrypt, or Argon2 with salt. Never plain text. Never fast general-purpose hashing alone.

### 14. What is MFA and why is it important?

MFA requires multiple proof factors, reducing account takeover risk if one factor is compromised.

### 15. How would you authenticate microservices?

Use service identity, not user password reuse. Typical options are client credentials, mTLS, signed service tokens, or cloud workload identity.

### 16. Cookies vs local storage for tokens?

Cookies with `HttpOnly` reduce token access from JavaScript but need CSRF protection. Local storage avoids browser automatic sending but increases XSS exposure.

### 17. What does a `401` vs `403` mean?

| Status | Meaning |
|---|---|
| `401 Unauthorized` | Authentication missing or invalid |
| `403 Forbidden` | Authenticated, but not allowed |

### 18. What is token revocation?

Invalidating a token before it naturally expires.

### 19. Why not store too much data in JWT claims?

Because tokens become large, expose unnecessary information, and make change propagation harder.

### 20. What would you choose for an SDE 1 backend interview answer if the interviewer asks broadly?

Start with sessions, bearer tokens, JWT, OAuth, OIDC, MFA, and service-to-service auth. Then explain trade-offs and when each fits.

---

## 27. Authentication Cheat Sheet

| Topic | One-Line Summary |
|---|---|
| Authentication | Confirms identity |
| Authorization | Confirms permissions |
| Session auth | Server stores login state |
| JWT | Self-contained signed token |
| Opaque token | Token validated via central lookup |
| API key | Static app/client identifier |
| OAuth 2.0 | Delegated authorization |
| OIDC | Authentication + identity on top of OAuth |
| MFA | Multiple factors for higher security |
| mTLS | Mutual certificate-based service identity |

---

## 28. Summary Tables and Differences

### 28.1 Authentication Methods Comparison

| Method | Stateful | Best For | Main Strength | Main Weakness |
|---|---|---|---|---|
| Session-based | Yes | Web apps, admin panels | Easy revocation/logout | Needs server-side storage |
| JWT | Mostly stateless at access-token layer | APIs, mobile, distributed systems | Fast local validation | Revocation is harder |
| Opaque token | Yes or centrally managed | Enterprise APIs | Strong central control | Extra lookup/introspection |
| API key | Usually no session state | Partner and app integrations | Very simple | Weak for user auth |
| Basic auth | No | Legacy/internal use | Extremely simple | Sends credentials every request |
| OAuth 2.0 | Depends on implementation | Third-party delegated access | Standard delegation model | Conceptually more complex |
| OIDC | Depends on implementation | SSO and identity federation | Standard identity layer | More moving parts |
| mTLS | Certificate-based | Service-to-service security | Strong mutual trust | Operational complexity |

### 28.2 Session vs JWT

| Area | Session | JWT |
|---|---|---|
| State location | Server | Client carries token |
| Revocation | Easy | Harder |
| Scalability | Needs shared session store | Easier horizontal validation |
| Logout | Immediate when session deleted | Usually delayed unless revocation added |
| Best for | Web apps | APIs and distributed clients |

### 28.3 OAuth vs OIDC

| Area | OAuth 2.0 | OIDC |
|---|---|---|
| Primary purpose | Authorization | Authentication + identity |
| User identity info | Not guaranteed | Yes |
| ID token | No | Yes |
| Typical usage | Delegated access | Login with Google/Microsoft/Okta |

### 28.4 API Key vs OAuth vs JWT

| Area | API Key | OAuth 2.0 | JWT |
|---|---|---|---|
| Main use | App identification | Delegated authorization | Access token format/auth style |
| User context | Usually none | Can support user-delegated access | Often contains user/service claims |
| Revocation | Manual rotation | Managed by auth platform | Depends on implementation |
| Complexity | Low | High | Medium |

### 28.5 What to Say in an Interview

| Interview Question | Strong Short Answer |
|---|---|
| Which auth type should I use for a web app? | Session-based auth or secure cookie-based token flow, depending on scaling and revocation needs |
| Which auth type should I use for a mobile app/API? | Short-lived bearer access token with refresh token rotation |
| How do I integrate Google login? | Use OIDC over OAuth 2.0 |
| How do services authenticate internally? | Use client credentials, workload identity, signed service tokens, or mTLS |
| How do I secure admin access? | Add MFA, short sessions, audit logs, and stricter revocation |

---

## Final Takeaway

If you remember only one thing, remember this:

- **Sessions** are simpler for controlled web environments.
- **JWT/tokens** are common for APIs and distributed systems.
- **OAuth 2.0** is for delegated authorization.
- **OIDC** is for authentication with identity.
- **MFA** is a security layer, not a replacement for authentication architecture.
- **Service-to-service auth** must be treated separately from user login.

For SDE 1 backend interviews, the winning answer is rarely naming one method. The winning answer is explaining:

1. what the method is
2. why it fits the use case
3. what trade-offs it introduces
4. how you secure it in production

That is what interviewers want to hear.
