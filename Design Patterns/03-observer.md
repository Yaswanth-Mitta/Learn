# Observer Pattern

## What is it?
Defines a **one-to-many dependency** between objects. When one object (Subject/Publisher) changes state, **all its dependents (Observers/Subscribers) are notified automatically**.

> Also called: **Pub-Sub** (Publish-Subscribe) pattern.

---

## Why Use It?
- Multiple components need to react to a **single event/state change**.
- You want **loose coupling** — subject doesn't know who is listening.
- Avoid polling — let observers get **pushed** updates.

---

## When to Use?
| Scenario | Example |
|---|---|
| Event systems | Button click → multiple handlers |
| UI state updates | MVC: Model change → View refresh |
| Notifications | Order placed → email + SMS + push |
| Real-time feeds | Stock price update → all subscribers |
| Message brokers | Kafka, RabbitMQ concept at code level |

---

## Advantages
- **Loose coupling** — subject doesn't know observer internals.
- **Open/Closed** — add observers without changing the subject.
- **Dynamic subscriptions** — attach/detach observers at runtime.
- Supports **broadcast communication**.

## Disadvantages
- **Unpredictable order** of notification (if order matters, it's tricky).
- **Memory leaks** — forgotten observers keep subjects alive.
- **Cascade updates** — one change can trigger a chain of reactions.
- Hard to debug — hard to trace what triggered what.

---

## Code Snippet (Python)

### Core Implementation
```python
from abc import ABC, abstractmethod

class Observer(ABC):
    @abstractmethod
    def update(self, event: str, data): pass

class Subject:
    def __init__(self):
        self._observers: list[Observer] = []

    def subscribe(self, observer: Observer):
        self._observers.append(observer)

    def unsubscribe(self, observer: Observer):
        self._observers.remove(observer)

    def notify(self, event: str, data=None):
        for observer in self._observers:
            observer.update(event, data)
```

### Real-World: Order Notification System
```python
class EmailService(Observer):
    def update(self, event, data):
        print(f"Email sent: Order #{data['id']} — {event}")

class SMSService(Observer):
    def update(self, event, data):
        print(f"SMS sent: Order #{data['id']} — {event}")

class InventoryService(Observer):
    def update(self, event, data):
        print(f"Inventory updated for Order #{data['id']}")

class OrderService(Subject):
    def place_order(self, order_id: int):
        print(f"Order {order_id} placed.")
        self.notify("ORDER_PLACED", {"id": order_id})

# Wire it up
order_svc = OrderService()
order_svc.subscribe(EmailService())
order_svc.subscribe(SMSService())
order_svc.subscribe(InventoryService())

order_svc.place_order(42)
# Order 42 placed.
# Email sent: Order #42 — ORDER_PLACED
# SMS sent: Order #42 — ORDER_PLACED
# Inventory updated for Order #42
```

### Python Built-in Style (using callbacks)
```python
class EventEmitter:
    def __init__(self):
        self._handlers = {}

    def on(self, event, handler):
        self._handlers.setdefault(event, []).append(handler)

    def emit(self, event, data=None):
        for handler in self._handlers.get(event, []):
            handler(data)

emitter = EventEmitter()
emitter.on("login", lambda d: print(f"Welcome, {d['user']}"))
emitter.on("login", lambda d: print(f"Audit: {d['user']} logged in"))

emitter.emit("login", {"user": "alice"})
# Welcome, alice
# Audit: alice logged in
```

---

## Observer vs Pub-Sub
| | Observer | Pub-Sub |
|---|---|---|
| Coupling | Subject knows observers | No direct knowledge (via broker) |
| Broker | No | Yes (message queue) |
| Example | In-process events | Kafka, RabbitMQ |
| Use case | Same process | Distributed systems |

---

## Interview Tips
- *"How is Observer different from Pub-Sub?"* — Observer is direct; Pub-Sub uses a broker in between.
- *"How do you prevent memory leaks?"* — Weak references or explicit `unsubscribe`.
- Relates to: **event-driven architecture**, **reactive programming**.
- Used in: Django signals, Node.js EventEmitter, RxJS Observables.

---

## Quick Recall
> "One thing changes → many things react. Subject broadcasts, observers listen. No tight coupling between them."
