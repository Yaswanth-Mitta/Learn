# Decorator Pattern

## What is it?
**Attaches additional responsibilities to an object dynamically** by wrapping it. Decorators provide a flexible alternative to subclassing for extending functionality.

> Key idea: **wrap an object inside another object** that adds behavior, while keeping the same interface.

---

## Why Use It?
- You need to add features to an object **without modifying its class**.
- Subclassing causes a **class explosion** (too many combinations).
- You want to **stack/combine** behaviors at runtime.

---

## When to Use?
| Scenario | Example |
|---|---|
| Middleware/pipeline | HTTP request: Auth → Logging → Rate-limit |
| I/O streams | Java BufferedReader wrapping FileReader |
| Logging wrappers | Add timing/logging around any function |
| Caching | Wrap service call with cache decorator |
| Access control | Add auth check to any handler |
| UI components | Add border/scroll/shadow to widget |

---

## Advantages
- **Open/Closed Principle** — extend behavior without changing original.
- **Compose behaviors** — stack multiple decorators freely.
- **Single Responsibility** — each decorator does one thing.
- More flexible than subclassing.

## Disadvantages
- **Hard to debug** — many nested wrappers = confusing stack traces.
- **Order matters** — decorators applied in wrong order cause bugs.
- **Interface must match** — all decorators must implement same interface.
- Can be overkill for simple one-time additions.

---

## Code Snippet (Python)

### Core Structure
```python
from abc import ABC, abstractmethod

class Coffee(ABC):
    @abstractmethod
    def cost(self) -> float: pass

    @abstractmethod
    def description(self) -> str: pass

class SimpleCoffee(Coffee):
    def cost(self): return 1.0
    def description(self): return "Simple Coffee"

# Base Decorator
class CoffeeDecorator(Coffee):
    def __init__(self, coffee: Coffee):
        self._coffee = coffee

    def cost(self): return self._coffee.cost()
    def description(self): return self._coffee.description()

class Milk(CoffeeDecorator):
    def cost(self): return self._coffee.cost() + 0.25
    def description(self): return self._coffee.description() + ", Milk"

class Sugar(CoffeeDecorator):
    def cost(self): return self._coffee.cost() + 0.10
    def description(self): return self._coffee.description() + ", Sugar"

class Whip(CoffeeDecorator):
    def cost(self): return self._coffee.cost() + 0.50
    def description(self): return self._coffee.description() + ", Whip"

# Stack decorators
coffee = SimpleCoffee()
coffee = Milk(coffee)
coffee = Sugar(coffee)
coffee = Whip(coffee)

print(coffee.description())  # Simple Coffee, Milk, Sugar, Whip
print(coffee.cost())         # 1.85
```

### Real-World: HTTP Middleware Chain
```python
from typing import Callable

RequestHandler = Callable[[dict], dict]

def logging_decorator(handler: RequestHandler) -> RequestHandler:
    def wrapper(request: dict) -> dict:
        print(f"[LOG] Request: {request['path']}")
        response = handler(request)
        print(f"[LOG] Response status: {response['status']}")
        return response
    return wrapper

def auth_decorator(handler: RequestHandler) -> RequestHandler:
    def wrapper(request: dict) -> dict:
        if not request.get("token"):
            return {"status": 401, "body": "Unauthorized"}
        return handler(request)
    return wrapper

def rate_limit_decorator(handler: RequestHandler) -> RequestHandler:
    calls = {}
    def wrapper(request: dict) -> dict:
        user = request.get("user", "anonymous")
        calls[user] = calls.get(user, 0) + 1
        if calls[user] > 5:
            return {"status": 429, "body": "Too Many Requests"}
        return handler(request)
    return wrapper

def base_handler(request: dict) -> dict:
    return {"status": 200, "body": f"Hello from {request['path']}"}

# Stack decorators (innermost applied first)
handler = rate_limit_decorator(auth_decorator(logging_decorator(base_handler)))

response = handler({"path": "/api/data", "token": "abc123", "user": "alice"})
print(response)
# [LOG] Request: /api/data
# [LOG] Response status: 200
# {'status': 200, 'body': 'Hello from /api/data'}
```

### Python's Built-in Decorator Syntax
```python
import time
import functools

def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        print(f"{func.__name__} took {time.time() - start:.4f}s")
        return result
    return wrapper

def cache(func):
    memo = {}
    @functools.wraps(func)
    def wrapper(*args):
        if args not in memo:
            memo[args] = func(*args)
        return memo[args]
    return wrapper

@timer
@cache
def fib(n):
    if n <= 1: return n
    return fib(n-1) + fib(n-2)

print(fib(30))  # 832040 — runs fast due to cache, timer shows elapsed
```

---

## Decorator vs Inheritance
| | Decorator | Inheritance |
|---|---|---|
| Flexibility | Add at **runtime** | Fixed at **compile time** |
| Combinations | Stack freely | Class explosion |
| Coupling | Loose | Tight |
| When | Mix-and-match behaviors | IS-A relationship |

---

## Interview Tips
- *"How would you add logging/caching without changing the original class?"* — Classic Decorator answer.
- Python's `@decorator` syntax IS the Decorator pattern.
- Middleware in Flask/Django/Express is Decorator in disguise.
- *"Difference between Decorator and Proxy?"* — Decorator **adds** behavior; Proxy **controls access** to it.

---

## Quick Recall
> "Wrap an object inside another that adds behavior — stack as many wrappers as you need, keeping the same interface. No subclassing needed."
