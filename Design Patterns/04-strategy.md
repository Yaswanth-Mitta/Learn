# Strategy Pattern

## What is it?
Defines a **family of algorithms**, encapsulates each one, and makes them **interchangeable at runtime**. The algorithm can vary independently from the clients that use it.

---

## Why Use It?
- You have **multiple ways** to do the same thing (sort, pay, compress, validate).
- You want to **switch algorithms at runtime** without changing the client.
- Eliminates `if/elif/else` chains for behavior selection.

---

## When to Use?
| Scenario | Example |
|---|---|
| Payment methods | CreditCard, UPI, Wallet, NetBanking |
| Sorting algorithms | QuickSort, MergeSort, BubbleSort |
| Compression | ZIP, RAR, GZIP |
| Auth strategies | JWT, OAuth, Session |
| Discount/Pricing rules | Flat, Percentage, Seasonal |
| Navigation routing | Fastest, Shortest, No-tolls |

---

## Advantages
- **Eliminates conditionals** — no more giant if/else blocks.
- **Open/Closed Principle** — add new strategies without touching existing code.
- **Swap behavior at runtime** — change algorithm on the fly.
- **Easy to test** — each strategy is isolated and independently testable.

## Disadvantages
- **Client must know strategies** — needs to pick the right one.
- **More classes/objects** — one class per strategy.
- **Overkill** for 2 strategies that never change.

---

## Code Snippet (Python)

### Core Structure
```python
from abc import ABC, abstractmethod

class SortStrategy(ABC):
    @abstractmethod
    def sort(self, data: list) -> list: pass

class BubbleSort(SortStrategy):
    def sort(self, data):
        d = data[:]
        for i in range(len(d)):
            for j in range(len(d) - i - 1):
                if d[j] > d[j+1]:
                    d[j], d[j+1] = d[j+1], d[j]
        return d

class QuickSort(SortStrategy):
    def sort(self, data):
        if len(data) <= 1:
            return data
        pivot = data[0]
        left = [x for x in data[1:] if x <= pivot]
        right = [x for x in data[1:] if x > pivot]
        return self.sort(left) + [pivot] + self.sort(right)

class Sorter:
    def __init__(self, strategy: SortStrategy):
        self._strategy = strategy

    def set_strategy(self, strategy: SortStrategy):
        self._strategy = strategy  # swap at runtime

    def sort(self, data: list):
        return self._strategy.sort(data)

sorter = Sorter(QuickSort())
print(sorter.sort([3, 1, 4, 1, 5]))  # [1, 1, 3, 4, 5]

sorter.set_strategy(BubbleSort())
print(sorter.sort([3, 1, 4, 1, 5]))  # [1, 1, 3, 4, 5]
```

### Real-World: Payment Strategy
```python
from abc import ABC, abstractmethod

class PaymentStrategy(ABC):
    @abstractmethod
    def pay(self, amount: float): pass

class CreditCard(PaymentStrategy):
    def pay(self, amount): print(f"Credit Card charged: ${amount}")

class UPI(PaymentStrategy):
    def pay(self, amount): print(f"UPI payment: ₹{amount}")

class Wallet(PaymentStrategy):
    def __init__(self, balance):
        self.balance = balance
    def pay(self, amount):
        if self.balance >= amount:
            self.balance -= amount
            print(f"Wallet deducted: ${amount}. Remaining: ${self.balance}")
        else:
            print("Insufficient wallet balance!")

class Checkout:
    def __init__(self, strategy: PaymentStrategy):
        self._strategy = strategy

    def process(self, amount: float):
        self._strategy.pay(amount)

# At runtime, user picks payment method
checkout = Checkout(UPI())
checkout.process(500)  # UPI payment: ₹500

checkout._strategy = Wallet(balance=200)
checkout.process(500)  # Insufficient wallet balance!
```

### Pythonic: Using Functions as Strategies
```python
def credit_card(amount): print(f"Credit card: ${amount}")
def upi(amount): print(f"UPI: ₹{amount}")

def checkout(amount, strategy):
    strategy(amount)

checkout(100, credit_card)  # Credit card: $100
checkout(100, upi)          # UPI: ₹100
```

---

## Strategy vs Factory
| | Strategy | Factory |
|---|---|---|
| Focus | **Behavior** selection | **Object creation** |
| Swap at runtime? | Yes | Usually no |
| Used for | Algorithms, rules | Instantiation |

---

## Interview Tips
- *"How would you design a checkout with multiple payment methods?"* — Classic Strategy answer.
- *"Replace if/else with Strategy"* — very common refactoring question.
- Relates to: **Dependency Injection**, **polymorphism**, **composition over inheritance**.
- Used in: Java `Comparator`, Python `sorted(key=...)`, frameworks like Django REST auth.

---

## Quick Recall
> "Same action, different ways to do it — encapsulate each way as a strategy, and swap them at runtime without changing the caller."
