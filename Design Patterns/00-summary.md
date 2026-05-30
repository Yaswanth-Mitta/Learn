# Design Patterns — Quick Reference (1-2 YOE SDE Interview)

## The Big 5

| # | Pattern | Category | Core Idea | One-liner |
|---|---------|----------|-----------|-----------|
| 1 | **Singleton** | Creational | One instance, global access | One class, one instance, forever |
| 2 | **Factory** | Creational | Centralize object creation | Tell me what you need, I'll make it |
| 3 | **Observer** | Behavioral | One-to-many event notification | Subject changes → all observers react |
| 4 | **Strategy** | Behavioral | Swap algorithms at runtime | Same action, different ways |
| 5 | **Decorator** | Structural | Add behavior by wrapping | Wrap objects to stack new behaviors |

---

## When To Use What — Decision Table

| Problem / Situation | Use This Pattern | Why |
|---|---|---|
| Need exactly one shared resource (DB, config, logger) | **Singleton** | Prevents duplicate heavy objects |
| Multiple classes need same config/connection | **Singleton** | One source of truth |
| Need to create objects of different types from one place | **Factory** | Centralizes and decouples creation |
| Adding new types shouldn't break existing code | **Factory** | Open/Closed Principle |
| One event → multiple components must react | **Observer** | Loose one-to-many notification |
| Components should react to state changes without polling | **Observer** | Push-based updates |
| Same operation done in multiple ways (pay, sort, compress) | **Strategy** | Interchangeable algorithms |
| Need to swap behavior at runtime | **Strategy** | Runtime polymorphism |
| Replace giant if/else for behavior selection | **Strategy** | Eliminates conditionals |
| Add features to object without changing its class | **Decorator** | Open/Closed, no subclassing |
| Stack/combine multiple behaviors flexibly | **Decorator** | Composition over inheritance |
| Add cross-cutting concerns (logging, auth, cache) | **Decorator** | Wrapping pipeline |

---

## Comparison: Singleton vs Factory

| | Singleton | Factory |
|---|---|---|
| Purpose | Control instance count | Control object creation |
| Returns | Always same object | New object each time (usually) |
| Used for | Shared state/resources | Varied object types |
| Example | Config, Logger, Pool | NotificationFactory, PaymentFactory |

---

## Comparison: Strategy vs Decorator

| | Strategy | Decorator |
|---|---|---|
| Purpose | Select one algorithm | Add/stack behaviors |
| Swappable? | Yes, one at a time | Yes, layer multiple |
| Interface | Context holds strategy | Wraps same interface |
| Example | PaymentStrategy | Middleware chain, @cache @timer |

---

## Comparison: Observer vs Strategy

| | Observer | Strategy |
|---|---|---|
| Purpose | Event notification | Behavior selection |
| Relationship | 1 subject → N observers | 1 context → 1 strategy |
| Direction | Push updates outward | Inject algorithm inward |
| Example | Order → Email+SMS | Sort → QuickSort or Merge |

---

## All 5 Patterns — SOLID Principles Covered

| Pattern | SOLID Principle |
|---|---|
| Singleton | SRP (manages own lifecycle) |
| Factory | OCP — add types without changing client |
| Observer | OCP — add observers without changing subject |
| Strategy | OCP + DIP — depend on abstraction, swap implementation |
| Decorator | OCP + SRP — extend without modification |

---

## Real-World Mapping

| Pattern | Real System | Where |
|---|---|---|
| Singleton | DB Connection Pool | Backend apps everywhere |
| Factory | Payment Processor | Stripe + PayPal + Razorpay |
| Observer | Order Notification | Email + SMS + Push on order |
| Strategy | Auth Methods | JWT / OAuth / Session |
| Decorator | API Middleware | Auth → Log → Rate-limit → Handler |

---

## Common Interview Questions Mapped

| Interview Question | Pattern to Use |
|---|---|
| "How do you ensure only one DB connection?" | Singleton |
| "How do you add a new payment method without breaking existing code?" | Factory + Strategy |
| "How do you notify multiple services when order is placed?" | Observer |
| "How do you add logging/auth to routes without modifying handlers?" | Decorator |
| "How do you avoid if/else for choosing sorting algorithm?" | Strategy |
| "How would you design a notification system?" | Observer + Factory |
| "How to add caching/rate-limiting without changing business logic?" | Decorator |

---

## Anti-Patterns to Mention

| Pattern | What NOT to do |
|---|---|
| Singleton | Don't use for everything — kills testability |
| Factory | Don't over-engineer — if you have 1 type, just `new` it |
| Observer | Don't forget to unsubscribe — causes memory leaks |
| Strategy | Don't use if behavior never changes |
| Decorator | Don't stack so many layers that debugging becomes impossible |

---

## Pattern Category Summary

```
CREATIONAL (How objects are made)
├── Singleton   → One and only one
└── Factory     → Create without knowing exact class

STRUCTURAL (How objects are composed)
└── Decorator   → Wrap to extend behavior

BEHAVIORAL (How objects communicate)
├── Observer    → React to state changes
└── Strategy    → Pick the right algorithm
```

---

## Files Reference

| File | Pattern |
|---|---|
| [01-singleton.md](01-singleton.md) | Singleton — one instance, global access |
| [02-factory.md](02-factory.md) | Factory — centralized object creation |
| [03-observer.md](03-observer.md) | Observer — one-to-many notifications |
| [04-strategy.md](04-strategy.md) | Strategy — swappable algorithms |
| [05-decorator.md](05-decorator.md) | Decorator — stack behaviors via wrapping |
