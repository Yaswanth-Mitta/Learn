# Factory Pattern

## What is it?
Defines an **interface for creating objects** but lets **subclasses/logic decide** which class to instantiate. Decouples object creation from usage.

> Two flavors:
> - **Factory Method** — subclass decides what to create.
> - **Abstract Factory** — family of related objects (more advanced).

---

## Why Use It?
- You don't know at compile time **which exact class** to instantiate.
- You want to **centralize and standardize** object creation.
- Avoids `if/else` or `switch` scattered across codebase.

---

## When to Use?
| Scenario | Example |
|---|---|
| Multiple object types from one entry point | `NotificationFactory("email")` |
| Plugin/driver systems | DB driver selection (MySQL, Postgres) |
| Payment processors | Stripe, PayPal, Razorpay |
| UI component creation | OS-specific button (Win, Mac) |
| Logging handlers | File, Console, Remote logger |

---

## Advantages
- **Open/Closed Principle** — add new types without changing existing code.
- **Single Responsibility** — creation logic isolated in one place.
- **Loose coupling** — client doesn't know/care about concrete classes.
- Easy to extend/swap implementations.

## Disadvantages
- Can lead to **many small subclasses**.
- Adds **complexity** for simple object creation.
- Over-engineering if you only ever have one type.

---

## Code Snippet (Python)

### Simple Factory (Most asked in interviews)
```python
class Dog:
    def speak(self): return "Woof!"

class Cat:
    def speak(self): return "Meow!"

class AnimalFactory:
    @staticmethod
    def create(animal_type: str):
        animals = {"dog": Dog, "cat": Cat}
        cls = animals.get(animal_type.lower())
        if not cls:
            raise ValueError(f"Unknown animal: {animal_type}")
        return cls()

animal = AnimalFactory.create("dog")
print(animal.speak())  # Woof!
```

### Factory Method Pattern (OOP Style)
```python
from abc import ABC, abstractmethod

class Notification(ABC):
    @abstractmethod
    def send(self, msg: str): pass

class EmailNotification(Notification):
    def send(self, msg): print(f"Email: {msg}")

class SMSNotification(Notification):
    def send(self, msg): print(f"SMS: {msg}")

class NotificationFactory:
    @staticmethod
    def create(channel: str) -> Notification:
        mapping = {
            "email": EmailNotification,
            "sms": SMSNotification,
        }
        cls = mapping.get(channel)
        if not cls:
            raise ValueError(f"Unsupported channel: {channel}")
        return cls()

# Client code — doesn't know EmailNotification exists
notif = NotificationFactory.create("email")
notif.send("Your order shipped!")  # Email: Your order shipped!
```

### Real-World: Payment Processor
```python
class StripePayment:
    def pay(self, amount): print(f"Stripe: Charging ${amount}")

class PayPalPayment:
    def pay(self, amount): print(f"PayPal: Charging ${amount}")

class PaymentFactory:
    @staticmethod
    def get_processor(provider: str):
        processors = {"stripe": StripePayment, "paypal": PayPalPayment}
        cls = processors.get(provider)
        if not cls:
            raise ValueError(f"Unknown provider: {provider}")
        return cls()

processor = PaymentFactory.get_processor("stripe")
processor.pay(100)  # Stripe: Charging $100
```

---

## Interview Tips
- Interviewers often ask: *"How would you add a new payment provider?"* — Answer: add a new class + register in factory, zero changes to client.
- Know the difference between **Simple Factory**, **Factory Method**, and **Abstract Factory**.
- Simple Factory = static helper. Factory Method = polymorphism via subclassing.
- Mention **Open/Closed Principle** as the driving reason.

---

## Quick Recall
> "When you need to create objects without tying your code to a specific class — use a factory. Add new types by adding new classes, not editing existing ones."
