# Singleton Pattern

## What is it?
Ensures a class has **only one instance** and provides a **global access point** to it.

---

## Why Use It?
- You need exactly one shared resource (DB connection, logger, config).
- Multiple instances would cause conflicts or waste resources.
- Global state must be consistently accessible.

---

## When to Use?
| Scenario | Example |
|---|---|
| Shared configuration | App config loaded once |
| Connection pools | DB / Redis connection pool |
| Logging | Single logger instance |
| Cache | In-memory cache manager |
| Thread pool | Task executor |

---

## Advantages
- **Controlled access** to a single instance.
- **Lazy initialization** — created only when needed.
- **Saves memory** — no duplicate heavy objects.
- Easy global access without passing the object around.

## Disadvantages
- **Hard to test** — global state leaks between tests.
- **Violates SRP** — manages its own lifecycle + business logic.
- **Hidden coupling** — classes silently depend on global state.
- **Multithreading issues** — naive implementation is not thread-safe.

---

## Code Snippet (Python)

### Basic (Not Thread-Safe)
```python
class Singleton:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

s1 = Singleton()
s2 = Singleton()
print(s1 is s2)  # True
```

### Thread-Safe (with lock)
```python
import threading

class Singleton:
    _instance = None
    _lock = threading.Lock()

    def __new__(cls):
        with cls._lock:
            if cls._instance is None:
                cls._instance = super().__new__(cls)
        return cls._instance
```

### Real-World Example: Config Manager
```python
class ConfigManager:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance.settings = {"env": "prod", "db_host": "localhost"}
        return cls._instance

    def get(self, key):
        return self.settings.get(key)

config = ConfigManager()
print(config.get("env"))  # prod
```

---

## Interview Tips
- Always mention **thread safety** — naive singleton breaks under concurrent access.
- Mention **double-checked locking** for Java/C++.
- Know when **NOT** to use it — testability concerns.
- Alternative: **Dependency Injection** is often preferred in production code.

---

## Quick Recall
> "One class, one instance, one global access point — but watch out for threading and testability."
