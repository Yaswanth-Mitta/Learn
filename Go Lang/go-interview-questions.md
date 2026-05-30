# Go Language — Interview Questions & Answers

> Most-asked Go interview questions, clean answers, and focused code snippets. Organized by topic and difficulty.

---

## Table of Contents

1. [Core Language](#1-core-language)
2. [Goroutines & Concurrency](#2-goroutines--concurrency)
3. [Channels](#3-channels)
4. [Sync Primitives](#4-sync-primitives)
5. [Context](#5-context)
6. [Interfaces & Types](#6-interfaces--types)
7. [Memory & Performance](#7-memory--performance)
8. [Error Handling](#8-error-handling)
9. [Generics](#9-generics)
10. [Testing](#10-testing)
11. [Runtime & Internals](#11-runtime--internals)
12. [Coding Challenges](#12-coding-challenges)

---

## 1. Core Language

---

### Q1: What are the zero values in Go?

Every type gets a default value — Go never has uninitialized memory.

| Type | Zero Value |
|---|---|
| `int`, `float64` | `0` |
| `string` | `""` |
| `bool` | `false` |
| pointer, slice, map, channel, func, interface | `nil` |

```go
var i int       // 0
var s string    // ""
var b bool      // false
var p *int      // nil
var sl []int    // nil (but len=0, cap=0, usable with append)
var m map[string]int // nil — DO NOT write to nil map, causes panic
```

---

### Q2: What is the difference between `var x int` and `x := 0`?

Both declare an `int` with value `0`. Key differences:

- `:=` is **only valid inside functions** (short declaration)
- `var` can be used at **package level**
- `var` makes it explicit when you want the zero value: `var buf bytes.Buffer`

```go
var count int   // zero value — explicit intent
count := 0      // same result but inside a function only
```

---

### Q3: What are Go's value types vs reference types?

| Value Types (copied) | Reference Types (shared pointer) |
|---|---|
| int, float, bool, string | slice, map, channel |
| array | pointer |
| struct | function, interface |

```go
// Array — value type, COPY on assignment
a := [3]int{1, 2, 3}
b := a      // full copy
b[0] = 99
fmt.Println(a[0]) // still 1

// Slice — reference type, shares backing array
s1 := []int{1, 2, 3}
s2 := s1      // shares same array
s2[0] = 99
fmt.Println(s1[0]) // 99 — both changed
```

---

### Q4: Explain defer — when does it run? What are the rules?

`defer` schedules a function call to run **just before the surrounding function returns**.

**Rules:**
1. Arguments are evaluated immediately — not at execution time
2. Multiple defers execute in **LIFO** (last in, first out) order
3. Deferred functions can read/modify named return values

```go
func demo() {
    fmt.Println("start")
    defer fmt.Println("first defer")   // runs 3rd
    defer fmt.Println("second defer")  // runs 2nd
    defer fmt.Println("third defer")   // runs 1st
    fmt.Println("end")
}
// start → end → third defer → second defer → first defer

// Argument evaluated immediately
x := 5
defer fmt.Println(x) // prints 5, even if x changes later
x = 10

// Modify named return via defer
func addOne() (result int) {
    defer func() { result++ }() // runs AFTER return, sees result
    return 10                   // result = 10, then defer makes it 11
}
// returns 11
```

---

### Q5: What is the difference between `make` and `new`?

| `new(T)` | `make(T, ...)` |
|---|---|
| Allocates zeroed memory for any type | Only for slice, map, channel |
| Returns `*T` (pointer) | Returns the type itself (T) |
| Rarely used in practice | Very common |

```go
p := new(int)         // *int pointing to 0
s := make([]int, 5)   // []int with len=5, cap=5
m := make(map[string]int) // empty map, ready to use
ch := make(chan int, 10)  // buffered channel
```

---

### Q6: What is the `init()` function?

`init()` runs automatically when a package is imported, before `main()`. Key points:
- Cannot be called explicitly
- Multiple `init()` functions can exist in one file/package (runs in order)
- Often used to register things, validate config, set up global state

```go
package db

var pool *ConnectionPool

func init() {
    pool = NewPool(config.DSN) // called once when package imported
}
```

---

### Q7: What is a closure? Give a practical example.

A closure is a function that captures variables from its enclosing scope. The variables live on the heap as long as the closure exists.

```go
func makeAdder(x int) func(int) int {
    return func(y int) int {
        return x + y  // captures x
    }
}

add5 := makeAdder(5)
fmt.Println(add5(3))  // 8
fmt.Println(add5(7))  // 12

// Common bug in goroutine closures
for i := 0; i < 3; i++ {
    go func() {
        fmt.Println(i) // BUG: all print 3 (last value)
    }()
}

// Fix: shadow the variable
for i := 0; i < 3; i++ {
    i := i // creates new variable per iteration
    go func() {
        fmt.Println(i) // prints 0, 1, 2 (in some order)
    }()
}
```

---

### Q8: How does Go handle multiple return values? Why?

Go uses multiple return values instead of exceptions for error handling. It forces callers to explicitly handle errors at every step.

```go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

result, err := divide(10, 2)
if err != nil {
    log.Fatal(err)
}
```

**Interview point:** This makes error paths explicit and visible in the code — no silent failures, no exceptions jumping up the stack unpredictably.

---

## 2. Goroutines & Concurrency

---

### Q9: What is a goroutine? How is it different from a thread?

| | Goroutine | OS Thread |
|---|---|---|
| Managed by | Go runtime | Operating System |
| Initial stack | ~2 KB (grows dynamically) | ~1–2 MB (fixed) |
| Scheduling | Cooperative + preemptive (M:N) | Preemptive (1:1) |
| Creation cost | Microseconds | Milliseconds |
| Practical limit | Millions | Thousands |

```go
go func() {
    fmt.Println("goroutine")
}()
// spawned in microseconds, uses ~2KB initial stack
```

**The M:N model:** Go runtime multiplexes M goroutines onto N OS threads. When a goroutine blocks (I/O, syscall), the scheduler parks it and runs another — no thread wasted.

---

### Q10: What is a goroutine leak? How do you detect and fix it?

A goroutine leak happens when goroutines are started but never terminate — they block forever, wasting memory.

```go
// LEAK: goroutine blocks forever, nobody reads from ch
func leak() {
    ch := make(chan int)
    go func() {
        val := <-ch // blocks forever if nobody sends
        fmt.Println(val)
    }()
    // function returns — goroutine still running!
}

// FIX: use context for cancellation
func noLeak(ctx context.Context) {
    ch := make(chan int)
    go func() {
        select {
        case val := <-ch:
            fmt.Println(val)
        case <-ctx.Done(): // exits when context cancelled
            return
        }
    }()
}
```

**Detection:** Use `runtime.NumGoroutine()` in tests, or `goleak` library.

```go
// Test for leaks
func TestNoLeak(t *testing.T) {
    before := runtime.NumGoroutine()
    doWork()
    runtime.GC()
    after := runtime.NumGoroutine()
    if after > before {
        t.Errorf("goroutine leak: started with %d, ended with %d", before, after)
    }
}
```

---

### Q11: What is GOMAXPROCS? What happens when you change it?

`GOMAXPROCS` sets the number of OS threads that can execute Go code simultaneously. Default is `runtime.NumCPU()`.

```go
import "runtime"

runtime.GOMAXPROCS(1)  // single-threaded — goroutines still work but no parallelism
runtime.GOMAXPROCS(4)  // 4 threads — true parallel execution on 4 cores

fmt.Println(runtime.GOMAXPROCS(0)) // 0 = query current value
```

**Interview point:** Even with `GOMAXPROCS(1)`, goroutines are **concurrent** (interleaved by scheduler) but not **parallel** (not truly simultaneous). Parallelism needs `GOMAXPROCS > 1`.

---

### Q12: What is a data race? How do you detect it?

A data race occurs when two goroutines access the same variable concurrently and at least one access is a write.

```go
// DATA RACE
var counter int

func increment() {
    counter++ // read-modify-write, not atomic!
}

go increment()
go increment()
// counter could be 1 instead of 2

// Detect: go test -race ./... or go run -race main.go
// Go's race detector uses ThreadSanitizer — zero false positives
```

**Fix options:** Use `sync.Mutex`, `sync/atomic`, or channels.

---

## 3. Channels

---

### Q13: What is the difference between buffered and unbuffered channels?

| | Unbuffered | Buffered |
|---|---|---|
| Send blocks | Until receiver is ready | Until buffer is full |
| Receive blocks | Until sender sends | Until buffer is empty |
| Synchronization | Guaranteed rendezvous | Decoupled producer/consumer |

```go
// Unbuffered — sender and receiver must meet
ch := make(chan int)
go func() { ch <- 42 }()
v := <-ch // blocks until goroutine sends

// Buffered — sender can proceed without immediate receiver
bch := make(chan int, 3)
bch <- 1  // doesn't block
bch <- 2
bch <- 3
// bch <- 4 // would block — buffer full

fmt.Println(<-bch) // 1
```

---

### Q14: What happens when you send to a closed channel? Receive from a closed channel?

```go
ch := make(chan int, 1)
close(ch)

// Send to closed → PANIC
// ch <- 1  // panic: send on closed channel

// Receive from closed → zero value + false
v, ok := <-ch
fmt.Println(v, ok)  // 0 false

// Range stops automatically on close
for v := range ch {
    fmt.Println(v) // won't execute — channel already closed and empty
}
```

**Rule:** Only the **sender** should close a channel. Never close from receiver side.

---

### Q15: How do you implement a timeout with channels?

```go
func fetchWithTimeout(ctx context.Context, id int) (string, error) {
    resultCh := make(chan string, 1)

    go func() {
        result := slowFetch(id)  // might be slow
        resultCh <- result
    }()

    select {
    case res := <-resultCh:
        return res, nil
    case <-time.After(2 * time.Second):
        return "", errors.New("timeout")
    case <-ctx.Done():
        return "", ctx.Err()
    }
}
```

---

### Q16: How can you broadcast a signal to multiple goroutines using channels?

Use `close()` — a closed channel is readable by any number of goroutines immediately.

```go
func main() {
    quit := make(chan struct{})

    for i := 0; i < 5; i++ {
        go func(id int) {
            select {
            case <-quit:
                fmt.Printf("goroutine %d stopping\n", id)
            }
        }(i)
    }

    time.Sleep(100 * time.Millisecond)
    close(quit) // all 5 goroutines receive immediately
    time.Sleep(100 * time.Millisecond)
}
```

---

### Q17: What is `select` and when would you use it?

`select` waits on multiple channel operations and executes the first ready case. If multiple are ready, one is chosen at random.

```go
// Use cases:
// 1. Timeouts
// 2. Non-blocking channel ops (with default)
// 3. Prioritizing channels
// 4. Cancellation

select {
case msg := <-ch1:
    handleMsg(msg)
case err := <-errCh:
    handleError(err)
case <-ctx.Done():
    return ctx.Err()
case <-time.After(5 * time.Second):
    return errors.New("timeout")
default:
    // non-blocking path
}
```

---

## 4. Sync Primitives

---

### Q18: When should you use a channel vs a mutex?

| Use Channel | Use Mutex |
|---|---|
| Passing data between goroutines | Protecting shared state |
| Signalling events / completion | Simple counters, caches |
| Pipeline / producer-consumer | Wrapping existing data structures |
| Coordinating concurrent work | When channel overhead matters |

```go
// Channel — natural for this
func generateIDs() <-chan int {
    ch := make(chan int)
    go func() {
        for i := 1; ; i++ { ch <- i }
    }()
    return ch
}

// Mutex — natural for this
type Cache struct {
    mu   sync.RWMutex
    data map[string]string
}
func (c *Cache) Get(k string) string {
    c.mu.RLock()
    defer c.mu.RUnlock()
    return c.data[k]
}
```

**Rule of thumb:** "Share memory by communicating" — prefer channels. But for protecting existing data structures, mutex is simpler and faster.

---

### Q19: What is a deadlock? Give an example in Go.

Deadlock: all goroutines are blocked waiting for each other — program hangs forever.

```go
// Classic deadlock
func main() {
    ch := make(chan int)
    ch <- 1  // blocks — nobody reading
    <-ch     // never reached
}
// fatal error: all goroutines are asleep - deadlock!

// Mutex deadlock
var mu sync.Mutex
mu.Lock()
mu.Lock()  // deadlock — tries to acquire already-held lock
```

```go
// Mutual deadlock — two goroutines waiting for each other
ch1 := make(chan int)
ch2 := make(chan int)

go func() {
    <-ch1       // waits for ch1
    ch2 <- 1    // never reached
}()

<-ch2           // waits for ch2
ch1 <- 1        // never reached
```

**Prevention:** Consistent lock ordering, always use `defer unlock`, use `-race` flag, design with context cancellation.

---

### Q20: What is `sync.Once` used for? Implement a singleton.

`sync.Once` guarantees a function runs **exactly once**, even if called concurrently from multiple goroutines.

```go
type DB struct{ conn *sql.DB }

var (
    dbInstance *DB
    once       sync.Once
)

func GetDB() *DB {
    once.Do(func() {
        conn, err := sql.Open("postgres", dsn)
        if err != nil {
            panic(err)
        }
        dbInstance = &DB{conn: conn}
    })
    return dbInstance
}

// Safe to call from 1000 goroutines simultaneously
// Only one connection is ever established
```

---

### Q21: What is `sync.Pool`? When is it useful?

`sync.Pool` holds temporary objects that can be reused to reduce GC pressure. Objects may be dropped at any GC cycle.

```go
var jsonBufPool = sync.Pool{
    New: func() interface{} {
        return new(bytes.Buffer)
    },
}

func encodeJSON(v interface{}) ([]byte, error) {
    buf := jsonBufPool.Get().(*bytes.Buffer)
    defer func() {
        buf.Reset()
        jsonBufPool.Put(buf)
    }()
    err := json.NewEncoder(buf).Encode(v)
    return buf.Bytes(), err
}
```

**When to use:** High-throughput paths with many short-lived allocations (HTTP handlers, encoding, parsing).

---

## 5. Context

---

### Q22: Why does every function that does I/O accept `context.Context` as the first parameter?

Context propagates cancellation, deadlines, and request-scoped values across the call tree. When a client disconnects or a deadline expires, all downstream work is cancelled automatically.

```go
func (s *UserService) GetUser(ctx context.Context, id int) (*User, error) {
    // DB query is cancelled if ctx is done
    row := s.db.QueryRowContext(ctx, "SELECT * FROM users WHERE id=$1", id)
    
    // HTTP call is cancelled if ctx is done
    req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
    resp, err := s.client.Do(req)
    
    // Check if cancelled
    if err := ctx.Err(); err != nil {
        return nil, err // context.Canceled or context.DeadlineExceeded
    }
    ...
}
```

**Convention:** `ctx` is always the **first parameter**. Never store it in a struct.

---

### Q23: What is the difference between `context.WithCancel`, `WithTimeout`, and `WithDeadline`?

```go
// WithCancel — manual cancellation
ctx, cancel := context.WithCancel(parent)
defer cancel()  // call cancel when done — releases resources
cancel()        // call explicitly to cancel

// WithTimeout — cancel after duration from now
ctx, cancel := context.WithTimeout(parent, 5*time.Second)
defer cancel()

// WithDeadline — cancel at specific point in time
ctx, cancel := context.WithDeadline(parent, time.Now().Add(5*time.Second))
defer cancel()

// Check why it was cancelled
err := ctx.Err()
// context.Canceled      — cancel() was called
// context.DeadlineExceeded — timeout/deadline expired
```

---

## 6. Interfaces & Types

---

### Q24: How does interface satisfaction work in Go?

Go uses **structural typing** (duck typing with static checks). A type satisfies an interface by having all required methods — no `implements` keyword needed.

```go
type Stringer interface {
    String() string
}

type Person struct{ Name string }
func (p Person) String() string { return p.Name } // satisfies Stringer

var s Stringer = Person{Name: "Alice"} // works automatically
fmt.Println(s) // Alice
```

**Benefit:** Decouples definition from implementation — the standard library defines `io.Reader`, and any type with a `Read` method works with it, even third-party types that predate the interface.

---

### Q25: What is the nil interface trap?

The most common Go gotcha — an interface with a nil value inside is NOT nil.

```go
type MyError struct{ msg string }
func (e *MyError) Error() string { return e.msg }

func mayFail() error {
    var err *MyError = nil
    // ... some logic ...
    return err  // WRONG: returns interface{type=*MyError, value=nil}
                // This is NOT nil!
}

err := mayFail()
fmt.Println(err == nil) // false — interface has type info!
fmt.Println(err)        // <nil> — confusing!

// FIX:
func mayFailGood() error {
    var err *MyError = nil
    if shouldFail {
        err = &MyError{"something failed"}
        return err
    }
    return nil // return untyped nil — interface{nil, nil} = true nil
}
```

---

### Q26: What is a type assertion vs a type switch?

```go
var i interface{} = "hello"

// Type assertion — extract one specific type
s, ok := i.(string)     // safe — ok is false if wrong type
s2 := i.(string)        // unsafe — panics if wrong type

// Type switch — handle multiple types
switch v := i.(type) {
case int:
    fmt.Printf("int: %d\n", v)
case string:
    fmt.Printf("string: %s\n", v)
case []byte:
    fmt.Printf("bytes: %v\n", v)
default:
    fmt.Printf("unknown: %T\n", v)
}
```

---

### Q27: What is an embedded struct? How is it different from inheritance?

Go has **no inheritance**. Embedding composes behavior — promoted methods are delegated, not overridden.

```go
type Animal struct{ Name string }
func (a Animal) Speak() string { return a.Name + " speaks" }

type Dog struct {
    Animal          // embedded — Dog gets Speak() for free
    Breed string
}

d := Dog{Animal: Animal{Name: "Rex"}, Breed: "Lab"}
fmt.Println(d.Speak())  // Rex speaks — promoted method
fmt.Println(d.Name)     // Rex — promoted field

// Override if needed
func (d Dog) Speak() string { return d.Name + " barks" }
// Now d.Speak() → "Rex barks"
// d.Animal.Speak() → "Rex speaks" (original still accessible)
```

---

## 7. Memory & Performance

---

### Q28: What is escape analysis? Why does it matter?

The compiler uses escape analysis to decide if a variable goes on the stack or heap.

- **Stack:** fast, no GC, automatically freed when function returns
- **Heap:** GC-managed, slower allocation, lives beyond function return

```go
// Stack — doesn't escape (small, not returned by pointer)
func stackVar() int {
    x := 42
    return x  // value returned — no escape
}

// Heap — escapes (address returned, pointer outlives function)
func heapVar() *int {
    x := 42
    return &x  // address escapes to heap
}

// Check: go build -gcflags="-m" 2>&1 | grep escape
// "./main.go:6:2: moved to heap: x"
```

---

### Q29: What is the internal structure of a slice?

```
slice header (24 bytes on 64-bit):
┌──────────────────────┐
│ ptr *array  (8 bytes)│  → points to backing array
│ len int     (8 bytes)│  → number of elements accessible
│ cap int     (8 bytes)│  → total capacity of backing array
└──────────────────────┘
```

```go
s := make([]int, 3, 6)
fmt.Println(len(s)) // 3
fmt.Println(cap(s)) // 6

// When append exceeds cap, a NEW backing array is allocated
// Original slice is unaffected — this surprises many people!
s2 := s
s = append(s, 1, 2, 3, 4) // exceeds cap=6, new array allocated
s[0] = 99                   // modifies new array
fmt.Println(s2[0])          // 0 — s2 still points to old array
```

---

### Q30: How do maps work internally? What is the time complexity?

Go maps use hash tables with separate chaining (buckets of 8 key-value pairs).

| Operation | Average | Worst |
|---|---|---|
| Get | O(1) | O(n) |
| Set | O(1) amortized | O(n) |
| Delete | O(1) | O(n) |
| Iteration | O(n) | O(n) |

```go
// Map iteration order is RANDOMIZED on purpose (prevents hash flooding attacks)
m := map[string]int{"a": 1, "b": 2, "c": 3}
for k, v := range m { // order different each run
    fmt.Println(k, v)
}

// NEVER rely on map iteration order
// If ordered iteration needed: collect keys, sort, then iterate
keys := make([]string, 0, len(m))
for k := range m {
    keys = append(keys, k)
}
sort.Strings(keys)
for _, k := range keys {
    fmt.Println(k, m[k])
}
```

---

## 8. Error Handling

---

### Q31: What is the difference between `errors.Is` and `errors.As`?

```go
var ErrNotFound = errors.New("not found")

type DBError struct {
    Code int
    Msg  string
}
func (e *DBError) Error() string { return e.Msg }

// errors.Is — checks VALUE equality (unwraps chain)
err := fmt.Errorf("service: %w", ErrNotFound)
errors.Is(err, ErrNotFound) // true — unwraps and compares

// errors.As — checks TYPE (unwraps chain)
err2 := fmt.Errorf("db: %w", &DBError{Code: 404, Msg: "row not found"})
var dbErr *DBError
if errors.As(err2, &dbErr) {
    fmt.Println(dbErr.Code) // 404
}

// %w wraps, %v does NOT wrap
wrapped := fmt.Errorf("outer: %w", ErrNotFound) // wraps — Is works
notWrapped := fmt.Errorf("outer: %v", ErrNotFound) // no wrap — Is fails
```

---

### Q32: What is the difference between panic and error?

| Error | Panic |
|---|---|
| Expected — bad input, network fail, not found | Unexpected — programmer mistake, invariant violated |
| Returned as value | Unwinds the stack |
| Caller handles it | Use `recover()` in defer to catch |
| Idiomatic Go | Use sparingly |

```go
// Error — expected failure
func parseAge(s string) (int, error) {
    n, err := strconv.Atoi(s)
    if err != nil {
        return 0, fmt.Errorf("invalid age %q: %w", s, err)
    }
    return n, nil
}

// Panic — programmer invariant violated
func mustPositive(n int) int {
    if n <= 0 {
        panic(fmt.Sprintf("n must be positive, got %d", n))
    }
    return n
}

// recover — catch panic in library code
func safeExecute(fn func()) (err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("recovered panic: %v", r)
        }
    }()
    fn()
    return nil
}
```

---

## 9. Generics

---

### Q33: What problem do generics solve in Go?

Before Go 1.18, generic algorithms required either:
- Duplicating code for each type
- Using `interface{}` (losing type safety, requiring casts)

```go
// Before generics — duplicated
func MaxInt(a, b int) int   { if a > b { return a }; return b }
func MaxFloat(a, b float64) float64 { if a > b { return a }; return b }

// With generics — one implementation, type safe
func Max[T int | float64 | string](a, b T) T {
    if a > b {
        return a
    }
    return b
}

Max(3, 5)       // int
Max(3.14, 2.71) // float64
Max("foo", "bar") // string
```

---

### Q34: What is a type constraint?

A constraint specifies what operations are allowed on a type parameter.

```go
// Union constraint — specific types
type Numeric interface {
    int | int32 | int64 | float32 | float64
}

// Method constraint — must have method
type Stringer interface {
    String() string
}

// any — no constraint (interface{})
func Print[T any](v T) { fmt.Println(v) }

// comparable — supports == and != (required for map keys)
func Contains[T comparable](slice []T, item T) bool {
    for _, v := range slice {
        if v == item { return true }
    }
    return false
}

// golang.org/x/exp/constraints — common constraints
// constraints.Ordered — all types supporting <, >, <=, >=
```

---

## 10. Testing

---

### Q35: What is table-driven testing and why is it idiomatic Go?

Table-driven tests define test cases as a slice of structs — easy to add cases, one test harness, clear failure messages.

```go
func TestParseDate(t *testing.T) {
    tests := []struct {
        name    string
        input   string
        want    time.Time
        wantErr bool
    }{
        {"valid date", "2024-01-15", time.Date(2024, 1, 15, 0, 0, 0, 0, time.UTC), false},
        {"invalid format", "15/01/2024", time.Time{}, true},
        {"empty string", "", time.Time{}, true},
    }

    for _, tc := range tests {
        t.Run(tc.name, func(t *testing.T) {
            got, err := ParseDate(tc.input)
            if (err != nil) != tc.wantErr {
                t.Fatalf("ParseDate(%q) error = %v, wantErr %v", tc.input, err, tc.wantErr)
            }
            if !tc.wantErr && !got.Equal(tc.want) {
                t.Errorf("ParseDate(%q) = %v, want %v", tc.input, got, tc.want)
            }
        })
    }
}
```

---

### Q36: What does the `-race` flag do?

It enables the **race detector** — instruments memory accesses at runtime to detect concurrent reads/writes to the same variable.

```bash
go test -race ./...
go run -race main.go
```

```
==================
WARNING: DATA RACE
Write at 0x00c0000b4010 by goroutine 7:
  main.increment()
      /main.go:12 +0x30

Previous write at 0x00c0000b4010 by goroutine 6:
  main.increment()
      /main.go:12 +0x30
==================
```

**Always run with `-race` in CI.** ~5–15x slower — don't use in production.

---

## 11. Runtime & Internals

---

### Q37: How does the Go scheduler work? (GMP model)

```
G = Goroutine  (the unit of work)
M = Machine    (OS thread)
P = Processor  (logical CPU, holds local run queue)
```

```mermaid
graph TD
    subgraph P1[Processor 1]
        LRQ1[Local Run Queue\nG1 G2 G3]
    end
    subgraph P2[Processor 2]
        LRQ2[Local Run Queue\nG4 G5]
    end
    GRQ[Global Run Queue\nG6 G7 G8]
    M1[OS Thread 1] --> P1
    M2[OS Thread 2] --> P2
    P1 -.->|steal| LRQ2
    P1 -.->|check| GRQ
```

- Each P has a local queue of goroutines
- When P's queue is empty, it steals from other P's queue
- When a goroutine blocks on syscall, M is detached from P; P picks up another M
- `GOMAXPROCS` = number of P's = max parallelism

---

### Q38: What is the Go garbage collector? How does it work?

Go uses a **concurrent, tricolor mark-and-sweep GC**:

1. **Mark phase:** Scan all live objects starting from roots (stack, globals)
2. **Sweep phase:** Free unmarked (unreachable) objects
3. **Tricolor:** White (not visited), Gray (seen but children not scanned), Black (fully scanned)

```
GOGC=100 (default): GC triggers when heap doubles in size
GOMEMLIMIT (Go 1.19+): hard memory limit
```

```go
// GC is concurrent — runs alongside your program
// Write barrier ensures correctness during concurrent marking

// Tune for latency:
// GOGC=50  → more frequent GC, lower peak memory
// GOGC=200 → less frequent GC, higher throughput but more memory

runtime.GC()        // force GC (testing/debugging only)
debug.SetGCPercent(50) // same as GOGC=50
```

---

### Q39: What is `interface{}` vs `any`?

`any` is an **alias** for `interface{}` introduced in Go 1.18. They are identical.

```go
var a interface{} = 42
var b any = 42      // same thing

// any is preferred in new code — more readable
func Print(v any) { fmt.Println(v) }
```

---

### Q40: What is the difference between `=` and `:=`?

| | `=` | `:=` |
|---|---|---|
| Assignment | Yes | Yes (new variables) |
| Declaration | No (needs `var`) | Yes |
| Scope | Any | Function only |
| New variable required | No | At least one new variable on left side |

```go
x := 5        // declare + assign
x = 10        // just assign

a, b := 1, 2  // declare both
a, c := 3, 4  // c is new; a is reassigned (not redeclared)
```

---

## 12. Coding Challenges

---

### Challenge 1: Implement a concurrent safe map

```go
type SafeMap[K comparable, V any] struct {
    mu   sync.RWMutex
    data map[K]V
}

func NewSafeMap[K comparable, V any]() *SafeMap[K, V] {
    return &SafeMap[K, V]{data: make(map[K]V)}
}

func (m *SafeMap[K, V]) Set(k K, v V) {
    m.mu.Lock()
    defer m.mu.Unlock()
    m.data[k] = v
}

func (m *SafeMap[K, V]) Get(k K) (V, bool) {
    m.mu.RLock()
    defer m.mu.RUnlock()
    v, ok := m.data[k]
    return v, ok
}
```

---

### Challenge 2: Worker pool that processes jobs with results

```go
type Job struct{ ID int }
type Result struct{ ID int; Output string }

func runWorkerPool(ctx context.Context, jobs []Job, numWorkers int) []Result {
    jobCh := make(chan Job, len(jobs))
    resultCh := make(chan Result, len(jobs))

    var wg sync.WaitGroup
    for i := 0; i < numWorkers; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for {
                select {
                case job, ok := <-jobCh:
                    if !ok { return }
                    resultCh <- Result{ID: job.ID, Output: fmt.Sprintf("done-%d", job.ID)}
                case <-ctx.Done():
                    return
                }
            }
        }()
    }

    for _, j := range jobs {
        jobCh <- j
    }
    close(jobCh)

    wg.Wait()
    close(resultCh)

    var results []Result
    for r := range resultCh {
        results = append(results, r)
    }
    return results
}
```

---

### Challenge 3: Implement `Once` from scratch

```go
type MyOnce struct {
    done uint32
    mu   sync.Mutex
}

func (o *MyOnce) Do(fn func()) {
    // Fast path — already done (atomic read, no lock)
    if atomic.LoadUint32(&o.done) == 1 {
        return
    }
    // Slow path — acquire lock and check again
    o.mu.Lock()
    defer o.mu.Unlock()
    if o.done == 0 {
        defer atomic.StoreUint32(&o.done, 1)
        fn()
    }
}
```

---

### Challenge 4: Implement a bounded semaphore

```go
// Semaphore limits concurrent access to a resource
type Semaphore chan struct{}

func NewSemaphore(n int) Semaphore {
    return make(chan struct{}, n)
}

func (s Semaphore) Acquire() {
    s <- struct{}{} // blocks if channel full
}

func (s Semaphore) Release() {
    <-s // frees a slot
}

// Usage: limit to 5 concurrent DB connections
sem := NewSemaphore(5)

for _, item := range items {
    sem.Acquire()
    go func(item Item) {
        defer sem.Release()
        processWithDB(item)
    }(item)
}
```

---

### Challenge 5: Fan-in merger

```go
// Merge N channels into one
func merge[T any](ctx context.Context, channels ...<-chan T) <-chan T {
    out := make(chan T)
    var wg sync.WaitGroup

    forward := func(ch <-chan T) {
        defer wg.Done()
        for {
            select {
            case v, ok := <-ch:
                if !ok { return }
                select {
                case out <- v:
                case <-ctx.Done():
                    return
                }
            case <-ctx.Done():
                return
            }
        }
    }

    wg.Add(len(channels))
    for _, ch := range channels {
        go forward(ch)
    }

    go func() {
        wg.Wait()
        close(out)
    }()

    return out
}
```

---

## Quick-Fire Answers

| Question | Answer |
|---|---|
| Can goroutines share memory? | Yes, but synchronize with mutex/channel |
| Is `go` keyword blocking? | No — it returns immediately |
| Can you send to a nil channel? | Blocks forever |
| Can you receive from a nil channel? | Blocks forever |
| Is `map` safe for concurrent use? | No — use `sync.Mutex` or `sync.Map` |
| What does `defer` in a loop do? | Defers accumulate until function ends — move loop body to func |
| Can you recover from any panic? | Yes, with `recover()` inside a deferred function |
| What is the zero value of a slice? | `nil` — `len=0`, `cap=0`, `append` works on it |
| When does `append` allocate new memory? | When `len == cap` — doubles capacity |
| How to stop a `for range` channel? | `close()` the channel |
| What does `go vet` check? | Common mistakes: wrong format verbs, lock copying, unreachable code |
| What is `GODEBUG=gctrace=1`? | Prints GC stats every cycle |

---

*End of Go Interview Questions*
