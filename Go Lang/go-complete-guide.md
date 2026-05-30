# Go Language — Complete Reference Guide

> Everything you need to know about Go, from zero to production-ready. Every section includes concise explanations, code snippets with comments, and diagrams where it helps.

---

## Table of Contents

1. [Why Go?](#1-why-go)
2. [Setup & Hello World](#2-setup--hello-world)
3. [Variables, Constants & Types](#3-variables-constants--types)
4. [Control Flow](#4-control-flow)
5. [Functions](#5-functions)
6. [Arrays, Slices & Maps](#6-arrays-slices--maps)
7. [Pointers](#7-pointers)
8. [Structs & Methods](#8-structs--methods)
9. [Interfaces](#9-interfaces)
10. [Error Handling](#10-error-handling)
11. [Goroutines & Concurrency](#11-goroutines--concurrency)
12. [Channels](#12-channels)
13. [Select Statement](#13-select-statement)
14. [sync Package](#14-sync-package)
15. [Context Package](#15-context-package)
16. [Generics (Go 1.18+)](#16-generics-go-118)
17. [Packages & Modules](#17-packages--modules)
18. [Testing](#18-testing)
19. [Standard Library Highlights](#19-standard-library-highlights)
20. [Concurrency Patterns](#20-concurrency-patterns)
21. [Memory & GC](#21-memory--gc)

---

## 1. Why Go?

| Feature | Go's Approach |
|---|---|
| Compilation | Compiled to native binary — fast startup |
| Concurrency | Built-in goroutines & channels (CSP model) |
| Garbage Collection | Low-latency GC, no manual memory management |
| Static Typing | Type safety without boilerplate |
| Simplicity | 25 keywords, one way to format (gofmt) |
| Deployment | Single static binary, zero runtime deps |

```mermaid
graph TD
    A[Go Source .go] --> B[go build]
    B --> C[Native Binary]
    C --> D[Run anywhere - no runtime needed]
```

---

## 2. Setup & Hello World

```bash
# Check version
go version

# Initialize a module (like package.json)
go mod init github.com/yourname/myapp

# Run directly
go run main.go

# Build binary
go build -o myapp .

# Download dependencies
go mod tidy
```

```go
package main // every executable Go program starts with package main

import "fmt"

func main() { // entry point — no args, no return value
    fmt.Println("Hello, Go!")
}
```

**Key rule:** The `main` package + `main()` function = executable. Any other package name = library.

---

## 3. Variables, Constants & Types

### 3.1 Variable Declaration

```go
package main

import "fmt"

func main() {
    // Long form — explicit type
    var name string = "Alice"

    // Long form — type inferred
    var age = 25

    // Short form — only inside functions
    city := "New York"

    // Multiple vars in one block
    var (
        x int     = 10
        y float64 = 3.14
        z bool    = true
    )

    // Zero values — Go initializes everything
    var i int     // 0
    var s string  // ""
    var b bool    // false
    var p *int    // nil

    fmt.Println(name, age, city, x, y, z, i, s, b, p)
}
```

### 3.2 Constants

```go
const Pi = 3.14159          // untyped constant (flexible)
const MaxSize int = 100     // typed constant

// iota — auto-incrementing in const blocks
type Direction int
const (
    North Direction = iota // 0
    South                  // 1
    East                   // 2
    West                   // 3
)

// iota with bit shifting — perfect for flags
type Permission uint
const (
    Read    Permission = 1 << iota // 1  (001)
    Write                          // 2  (010)
    Execute                        // 4  (100)
)

// Usage
perms := Read | Write // 3 (011)
canRead := perms & Read != 0 // true
```

### 3.3 Basic Types

```go
// Integer types
var i8  int8   // -128 to 127
var i16 int16
var i32 int32
var i64 int64
var i   int    // platform size (32 or 64 bit) — use this by default
var u   uint   // unsigned int

// Float types
var f32 float32
var f64 float64 // use this by default

// String — immutable UTF-8 sequence
var s string = "hello"
r := []rune(s) // convert to rune slice for Unicode operations
b := []byte(s) // convert to byte slice for raw bytes

// Rune — alias for int32, represents Unicode code point
var ch rune = 'A' // 65

// Boolean
var flag bool = true

// Type conversion — explicit only, no implicit casting
x := 42
y := float64(x)
z := int(y)
_ = z // blank identifier discards unused values
```

### 3.4 Strings

```go
import (
    "fmt"
    "strings"
    "strconv"
)

s := "Hello, World"

// Common operations
fmt.Println(len(s))                 // 12 — byte length, not char length
fmt.Println(strings.ToUpper(s))     // HELLO, WORLD
fmt.Println(strings.Contains(s, "World")) // true
fmt.Println(strings.Split(s, ", ")) // [Hello World]
fmt.Println(strings.Replace(s, "World", "Go", 1))

// String formatting
name := "Alice"
age := 30
msg := fmt.Sprintf("Name: %s, Age: %d", name, age) // like printf

// Conversion
num := 42
str := strconv.Itoa(num)       // int → string
n, _ := strconv.Atoi("123")   // string → int (returns error too)

// String builder — efficient concatenation
var sb strings.Builder
for i := 0; i < 5; i++ {
    sb.WriteString(fmt.Sprintf("item%d ", i))
}
result := sb.String()
```

---

## 4. Control Flow

### 4.1 If / Else

```go
x := 42

// Standard if-else
if x > 50 {
    fmt.Println("big")
} else if x > 20 {
    fmt.Println("medium")
} else {
    fmt.Println("small")
}

// Init statement in if — limits variable scope
if val, err := computeValue(); err != nil {
    fmt.Println("error:", err)
} else {
    fmt.Println("value:", val) // val & err only live here
}
```

### 4.2 Switch

```go
day := "Monday"

// No fallthrough by default (unlike C)
switch day {
case "Monday", "Tuesday", "Wednesday", "Thursday", "Friday":
    fmt.Println("Weekday")
case "Saturday", "Sunday":
    fmt.Println("Weekend")
default:
    fmt.Println("Unknown")
}

// Switch without expression — works like if-else chain
x := 42
switch {
case x < 0:
    fmt.Println("negative")
case x == 0:
    fmt.Println("zero")
default:
    fmt.Println("positive")
}

// Type switch — used with interfaces
var i interface{} = "hello"
switch v := i.(type) {
case int:
    fmt.Printf("int: %d\n", v)
case string:
    fmt.Printf("string: %s\n", v)
default:
    fmt.Printf("unknown: %T\n", v)
}
```

### 4.3 For Loop (Go's only loop)

```go
// Classic C-style for
for i := 0; i < 5; i++ {
    fmt.Println(i)
}

// While-style
n := 0
for n < 5 {
    n++
}

// Infinite loop
for {
    // use break to exit
    break
}

// Range over slice
fruits := []string{"apple", "banana", "cherry"}
for i, v := range fruits {
    fmt.Printf("[%d] %s\n", i, v)
}
for _, v := range fruits { // discard index
    fmt.Println(v)
}

// Range over map
m := map[string]int{"a": 1, "b": 2}
for k, v := range m {
    fmt.Printf("%s = %d\n", k, v)
}

// Range over string (iterates runes, not bytes)
for i, ch := range "Hello" {
    fmt.Printf("%d: %c\n", i, ch)
}

// Range over channel
ch := make(chan int, 3)
ch <- 1; ch <- 2; ch <- 3
close(ch)
for v := range ch { // stops when channel is closed
    fmt.Println(v)
}

// break / continue / goto
outer:
for i := 0; i < 3; i++ {
    for j := 0; j < 3; j++ {
        if j == 1 {
            continue outer // continue the outer loop
        }
        if i == 2 {
            break outer // break out of outer loop
        }
    }
}
```

---

## 5. Functions

### 5.1 Basic Functions

```go
// Simple function
func add(a, b int) int {
    return a + b
}

// Multiple return values — Go's alternative to exceptions
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }
    return a / b, nil
}

result, err := divide(10, 2)
if err != nil {
    log.Fatal(err)
}
fmt.Println(result) // 5

// Named return values — can use naked return
func minMax(nums []int) (min, max int) {
    min, max = nums[0], nums[0]
    for _, v := range nums[1:] {
        if v < min { min = v }
        if v > max { max = v }
    }
    return // naked return — returns named values
}
```

### 5.2 Variadic Functions

```go
// Accepts any number of ints
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

sum(1, 2, 3)           // 6
sum(1, 2, 3, 4, 5)    // 15

// Spread a slice into variadic
nums := []int{1, 2, 3}
sum(nums...) // spread operator
```

### 5.3 First-Class Functions & Closures

```go
// Functions as values
add := func(a, b int) int { return a + b }
fmt.Println(add(3, 4)) // 7

// Higher-order functions
func apply(nums []int, fn func(int) int) []int {
    result := make([]int, len(nums))
    for i, v := range nums {
        result[i] = fn(v)
    }
    return result
}

doubled := apply([]int{1, 2, 3}, func(n int) int { return n * 2 })
// [2, 4, 6]

// Closure — captures surrounding variables
func counter() func() int {
    count := 0         // captured variable lives in heap
    return func() int {
        count++
        return count
    }
}

c := counter()
fmt.Println(c()) // 1
fmt.Println(c()) // 2
fmt.Println(c()) // 3
```

### 5.4 Defer

```go
// defer runs AFTER the surrounding function returns
// LIFO order (last in, first out)
func processFile(name string) error {
    f, err := os.Open(name)
    if err != nil {
        return err
    }
    defer f.Close() // guaranteed to run — perfect for cleanup

    // do work with f...
    return nil
}

// Defer LIFO order
func demoDefer() {
    defer fmt.Println("first defer — runs last")
    defer fmt.Println("second defer — runs second")
    defer fmt.Println("third defer — runs first")
    fmt.Println("function body")
}
// Output:
// function body
// third defer — runs first
// second defer — runs second
// first defer — runs last

// Defer with named return — can modify return value
func safeDivide(a, b int) (result int, err error) {
    defer func() {
        if r := recover(); r != nil { // catch panic
            err = fmt.Errorf("recovered: %v", r)
        }
    }()
    result = a / b // panics if b == 0
    return
}
```

### 5.5 Panic & Recover

```go
// panic — like throwing an exception; stops execution
func mustPositive(n int) int {
    if n < 0 {
        panic(fmt.Sprintf("negative number: %d", n))
    }
    return n
}

// recover — catch a panic; only useful inside defer
func safeCall(fn func()) (err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("panic: %v", r)
        }
    }()
    fn()
    return nil
}

err := safeCall(func() { mustPositive(-1) })
fmt.Println(err) // panic: negative number: -1
```

---

## 6. Arrays, Slices & Maps

### 6.1 Arrays — Fixed Size

```go
// Array — value type, size is part of type
var a [5]int              // [0 0 0 0 0]
b := [3]string{"a","b","c"}
c := [...]int{1, 2, 3, 4} // compiler counts

fmt.Println(len(b)) // 3
b2 := b             // COPY — modifying b2 doesn't affect b
```

### 6.2 Slices — Dynamic Windows into Arrays

```go
// Slice — reference type, backed by an array
s := []int{1, 2, 3, 4, 5}

// Slicing
fmt.Println(s[1:3])  // [2 3]   — indices 1,2
fmt.Println(s[:2])   // [1 2]   — first two
fmt.Println(s[2:])   // [3 4 5] — from index 2

// make(type, len, cap)
s2 := make([]int, 3, 10) // len=3, cap=10

// append — may allocate a new backing array
s = append(s, 6, 7)
nums := []int{8, 9}
s = append(s, nums...) // spread

// copy — deep copy
dst := make([]int, len(s))
n := copy(dst, s) // returns number of elements copied
```

```mermaid
graph LR
    subgraph Backing Array
        A0[1] --- A1[2] --- A2[3] --- A3[4] --- A4[5]
    end
    S["slice{ptr, len=3, cap=5}"] --> A0
    note["s[0:3] points here"]
```

```go
// Slice internals — understand this for interviews!
s := make([]int, 3, 6)
// s.ptr  → backing array
// s.len  = 3  (elements you can access)
// s.cap  = 6  (total allocated)

// GOTCHA: slices share underlying array
a := []int{1, 2, 3, 4, 5}
b := a[1:3]   // b = [2 3], shares array with a
b[0] = 99     // MODIFIES a too! a = [1 99 3 4 5]

// Safe copy to avoid shared backing
b2 := make([]int, 2)
copy(b2, a[1:3]) // independent copy
```

### 6.3 Maps

```go
// Map declaration
m := map[string]int{}                       // empty map
m2 := map[string]int{"a": 1, "b": 2}       // with values
m3 := make(map[string]int)                  // with make

// Operations
m["key"] = 42          // set
v := m["key"]          // get — returns zero value if missing
delete(m, "key")       // delete

// Safe get — two-value form
val, ok := m["key"]    // ok is false if key doesn't exist
if !ok {
    fmt.Println("key not found")
}

// Iterate (order is random!)
for k, v := range m2 {
    fmt.Printf("%s: %d\n", k, v)
}

// IMPORTANT: maps are NOT safe for concurrent use
// Use sync.Map or a mutex for concurrent access
```

---

## 7. Pointers

```go
// Pointer — stores the memory address of a value
x := 42
p := &x       // & = address of x; p is *int
fmt.Println(*p) // * = dereference; prints 42

*p = 100      // modify x through pointer
fmt.Println(x) // 100

// Pointer to struct — most common use case
type Point struct{ X, Y int }

pt := &Point{1, 2}    // pointer to Point
pt.X = 10             // auto-dereference (no need for (*pt).X)
fmt.Println(pt.X)     // 10

// new() — allocates zeroed memory, returns pointer
p2 := new(int)   // *int pointing to 0
*p2 = 5

// No pointer arithmetic in Go (unlike C)
// Pointers make it clear when you're mutating vs copying
```

```mermaid
graph LR
    P["p (*int)"] -->|points to| MEM["memory[0xc000] = 42"]
    X["x (int)"] -->|lives at| MEM
```

---

## 8. Structs & Methods

### 8.1 Structs

```go
// Struct definition
type User struct {
    ID        int
    Name      string
    Email     string
    CreatedAt time.Time
}

// Initialization
u1 := User{ID: 1, Name: "Alice", Email: "a@b.com"}  // named fields
u2 := User{1, "Bob", "b@b.com", time.Now()}          // positional (fragile)
u3 := &User{Name: "Carol"}                            // pointer to struct

// Zero value
var u4 User // ID=0, Name="", Email="", CreatedAt=zero time

// Anonymous structs — great for one-off configs
config := struct {
    Host string
    Port int
}{"localhost", 8080}

// Embedded structs — composition over inheritance
type Address struct {
    Street string
    City   string
}

type Employee struct {
    User            // embed User — all User fields promoted
    Address         // embed Address
    Department string
}

e := Employee{
    User:       User{ID: 1, Name: "Dave"},
    Address:    Address{City: "NYC"},
    Department: "Engineering",
}
fmt.Println(e.Name)   // promoted from User
fmt.Println(e.City)   // promoted from Address

// Struct tags — used for JSON, DB, validation
type Product struct {
    ID    int    `json:"id" db:"product_id"`
    Name  string `json:"name" validate:"required,min=3"`
    Price float64 `json:"price,omitempty"` // omit if zero
}
```

### 8.2 Methods

```go
type Rectangle struct {
    Width, Height float64
}

// Value receiver — works on a COPY
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

// Pointer receiver — works on the ORIGINAL; can mutate
func (r *Rectangle) Scale(factor float64) {
    r.Width *= factor
    r.Height *= factor
}

rect := Rectangle{Width: 10, Height: 5}
fmt.Println(rect.Area())  // 50
rect.Scale(2)
fmt.Println(rect.Area())  // 200

// Rule of thumb:
// - Use pointer receiver if method mutates the struct
// - Use pointer receiver if struct is large (avoids copy)
// - Be consistent — don't mix for the same type
```

---

## 9. Interfaces

```go
// Interface — defines behavior, not data
type Shape interface {
    Area() float64
    Perimeter() float64
}

type Circle struct{ Radius float64 }
type Rect struct{ Width, Height float64 }

// Implicitly satisfied — no "implements" keyword
func (c Circle) Area() float64      { return math.Pi * c.Radius * c.Radius }
func (c Circle) Perimeter() float64 { return 2 * math.Pi * c.Radius }
func (r Rect) Area() float64        { return r.Width * r.Height }
func (r Rect) Perimeter() float64   { return 2 * (r.Width + r.Height) }

// Polymorphism
func printInfo(s Shape) {
    fmt.Printf("Area: %.2f, Perimeter: %.2f\n", s.Area(), s.Perimeter())
}

printInfo(Circle{Radius: 5})
printInfo(Rect{Width: 4, Height: 6})

// Empty interface — holds any value (like Object in Java)
var any interface{} = 42
any = "now a string"
any = []int{1, 2, 3}

// Better: use 'any' alias (Go 1.18+)
var val any = 3.14

// Type assertion — extract concrete type
n, ok := val.(float64) // safe assertion
if !ok {
    fmt.Println("not a float64")
}

// Interface composition
type Reader interface { Read(p []byte) (n int, err error) }
type Writer interface { Write(p []byte) (n int, err error) }
type ReadWriter interface {
    Reader  // embed Reader
    Writer  // embed Writer
}
```

```mermaid
classDiagram
    class Shape {
        <<interface>>
        +Area() float64
        +Perimeter() float64
    }
    class Circle {
        +Radius float64
        +Area() float64
        +Perimeter() float64
    }
    class Rectangle {
        +Width float64
        +Height float64
        +Area() float64
        +Perimeter() float64
    }
    Shape <|.. Circle
    Shape <|.. Rectangle
```

### 9.1 Interface Gotcha — Nil Interface

```go
// This is a common Go trap!
type MyError struct{ msg string }
func (e *MyError) Error() string { return e.msg }

func badFunc() error {
    var err *MyError = nil // typed nil pointer
    return err             // returns non-nil interface!
}

func goodFunc() error {
    return nil             // returns nil interface — correct
}

err := badFunc()
fmt.Println(err == nil) // false! interface has a type but nil value
```

---

## 10. Error Handling

### 10.1 The Error Pattern

```go
// error is a built-in interface
type error interface {
    Error() string
}

// Function returns (value, error)
func openFile(name string) (*os.File, error) {
    f, err := os.Open(name)
    if err != nil {
        return nil, fmt.Errorf("openFile: %w", err) // %w wraps the error
    }
    return f, nil
}

// Caller always checks error
f, err := openFile("data.txt")
if err != nil {
    log.Fatal(err)
}
defer f.Close()
```

### 10.2 Custom Errors

```go
// Simple custom error
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation: field %q — %s", e.Field, e.Message)
}

// Sentinel errors — check with errors.Is
var ErrNotFound = errors.New("not found")
var ErrUnauthorized = errors.New("unauthorized")

func findUser(id int) (*User, error) {
    if id <= 0 {
        return nil, fmt.Errorf("findUser %d: %w", id, ErrNotFound)
    }
    return &User{ID: id}, nil
}

_, err := findUser(-1)
if errors.Is(err, ErrNotFound) { // unwraps the chain
    fmt.Println("user not found")
}

// errors.As — check type in chain
var valErr *ValidationError
if errors.As(err, &valErr) {
    fmt.Println("field:", valErr.Field)
}
```

### 10.3 Error Wrapping Chain

```go
// %w wraps — errors.Is / errors.As can traverse the chain
err1 := errors.New("root cause")
err2 := fmt.Errorf("layer 2: %w", err1)
err3 := fmt.Errorf("layer 3: %w", err2)

errors.Is(err3, err1) // true — unwraps chain
```

```mermaid
graph LR
    E3["layer 3: ..."] -->|wraps| E2["layer 2: ..."]
    E2 -->|wraps| E1["root cause"]
    IS["errors.Is(err3, err1)"] -->|traverses chain| E3
```

---

## 11. Goroutines & Concurrency

### 11.1 Goroutines

```go
// go keyword — launches a goroutine
func sayHello(name string) {
    fmt.Printf("Hello, %s!\n", name)
}

func main() {
    go sayHello("Alice") // runs concurrently
    go sayHello("Bob")
    time.Sleep(100 * time.Millisecond) // wait — better: use WaitGroup
}

// The Go runtime uses M:N scheduling
// M goroutines run on N OS threads
// GOMAXPROCS controls number of threads (default: num CPUs)
```

```mermaid
graph TD
    subgraph Go Runtime Scheduler
        G1[Goroutine 1]
        G2[Goroutine 2]
        G3[Goroutine 3]
        G4[Goroutine 4]
        M1[OS Thread 1]
        M2[OS Thread 2]
        G1 --> M1
        G2 --> M1
        G3 --> M2
        G4 --> M2
    end
```

### 11.2 WaitGroup — Wait for Goroutines

```go
import "sync"

func main() {
    var wg sync.WaitGroup

    for i := 0; i < 5; i++ {
        wg.Add(1)           // increment counter before launching
        go func(id int) {
            defer wg.Done() // decrement when done — always defer!
            fmt.Printf("worker %d done\n", id)
        }(i) // pass i as argument to avoid closure capture bug
    }

    wg.Wait() // blocks until counter reaches 0
    fmt.Println("all workers done")
}

// COMMON BUG — don't do this:
for i := 0; i < 5; i++ {
    go func() {
        fmt.Println(i) // captures i by reference — all print 5!
    }()
}
// FIX: pass i as argument
for i := 0; i < 5; i++ {
    go func(i int) {
        fmt.Println(i) // each goroutine has its own copy
    }(i)
}
```

---

## 12. Channels

### 12.1 Basics

```go
// Channel — typed conduit for communication between goroutines
// "Do not communicate by sharing memory; share memory by communicating"

// Unbuffered channel — sender blocks until receiver is ready
ch := make(chan int)

go func() {
    ch <- 42 // send — blocks until main receives
}()

v := <-ch // receive — blocks until goroutine sends
fmt.Println(v) // 42

// Buffered channel — sender only blocks when buffer is full
bch := make(chan string, 3) // buffer size 3
bch <- "a"  // does NOT block
bch <- "b"
bch <- "c"
// bch <- "d" // would block — buffer full

fmt.Println(<-bch) // a
fmt.Println(<-bch) // b

// Close — signal that no more values will be sent
close(ch)
// Receiving from closed channel returns zero value + false
v, ok := <-ch
if !ok {
    fmt.Println("channel closed")
}
```

```mermaid
sequenceDiagram
    participant G1 as Goroutine 1
    participant CH as Channel
    participant G2 as Goroutine 2
    G1->>CH: ch <- value (send)
    CH-->>G2: v := <-ch (receive)
    Note over CH: Unbuffered: G1 blocks until G2 receives
```

### 12.2 Directional Channels

```go
// chan<- T  = send-only channel
// <-chan T  = receive-only channel
// Enforces correct usage at compile time

func producer(ch chan<- int) { // can only send
    for i := 0; i < 5; i++ {
        ch <- i
    }
    close(ch)
}

func consumer(ch <-chan int) { // can only receive
    for v := range ch {        // range on channel — stops at close
        fmt.Println(v)
    }
}

func main() {
    ch := make(chan int, 5) // bidirectional
    go producer(ch)        // passed as send-only
    consumer(ch)           // passed as receive-only
}
```

### 12.3 Done Channel Pattern

```go
// Signal goroutines to stop
func work(done <-chan struct{}) {
    for {
        select {
        case <-done:
            fmt.Println("stopping")
            return
        default:
            // do work
            time.Sleep(100 * time.Millisecond)
        }
    }
}

done := make(chan struct{})
go work(done)
time.Sleep(500 * time.Millisecond)
close(done) // broadcast to all goroutines waiting on done
```

---

## 13. Select Statement

```go
// select — like switch but for channels
// Picks a random ready case; blocks if none ready

ch1 := make(chan string)
ch2 := make(chan string)

go func() { time.Sleep(1 * time.Second); ch1 <- "one" }()
go func() { time.Sleep(2 * time.Second); ch2 <- "two" }()

for i := 0; i < 2; i++ {
    select {
    case msg := <-ch1:
        fmt.Println("from ch1:", msg)
    case msg := <-ch2:
        fmt.Println("from ch2:", msg)
    }
}

// Timeout pattern
select {
case res := <-ch1:
    fmt.Println(res)
case <-time.After(1 * time.Second):
    fmt.Println("timeout!")
}

// Non-blocking operation with default
select {
case msg := <-ch1:
    fmt.Println("received:", msg)
default:
    fmt.Println("no message available") // runs immediately if ch1 empty
}
```

---

## 14. sync Package

### 14.1 Mutex — Mutual Exclusion

```go
import "sync"

// Mutex protects shared data from concurrent access
type SafeCounter struct {
    mu    sync.Mutex
    count int
}

func (c *SafeCounter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock() // always unlock even on panic
    c.count++
}

func (c *SafeCounter) Value() int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.count
}

// RWMutex — multiple readers OR one writer
type Cache struct {
    mu   sync.RWMutex
    data map[string]string
}

func (c *Cache) Get(key string) (string, bool) {
    c.mu.RLock()         // multiple readers can hold RLock simultaneously
    defer c.mu.RUnlock()
    v, ok := c.data[key]
    return v, ok
}

func (c *Cache) Set(key, value string) {
    c.mu.Lock()          // exclusive write lock
    defer c.mu.Unlock()
    c.data[key] = value
}
```

### 14.2 sync.Once — Initialize Exactly Once

```go
var (
    instance *DB
    once     sync.Once
)

func GetDB() *DB {
    once.Do(func() {
        instance = &DB{} // runs only once, even if called concurrently
        instance.Connect()
    })
    return instance
}
```

### 14.3 sync.Map — Concurrent Map

```go
var m sync.Map

// Store, Load, Delete, Range — all safe for concurrent use
m.Store("key", "value")

val, ok := m.Load("key")
if ok {
    fmt.Println(val.(string))
}

m.Delete("key")

m.Range(func(k, v interface{}) bool {
    fmt.Printf("%v: %v\n", k, v)
    return true // return false to stop iteration
})
```

### 14.4 sync.Pool — Object Reuse

```go
// Pool reduces GC pressure by reusing objects
var bufPool = sync.Pool{
    New: func() interface{} {
        return make([]byte, 4096) // allocate fresh buffer
    },
}

func processRequest(data []byte) {
    buf := bufPool.Get().([]byte)   // borrow from pool
    defer bufPool.Put(buf)          // return to pool
    // use buf...
}
```

---

## 15. Context Package

```go
import "context"

// Context carries deadlines, cancellation signals, and request-scoped values
// Every function that might take a long time should accept ctx context.Context

// Background — root context, never cancelled
ctx := context.Background()

// WithCancel — create cancellable context
ctx, cancel := context.WithCancel(context.Background())
defer cancel() // always defer cancel to avoid goroutine leaks

// WithTimeout — auto-cancel after duration
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

// WithDeadline — cancel at specific time
deadline := time.Now().Add(10 * time.Second)
ctx, cancel := context.WithDeadline(context.Background(), deadline)
defer cancel()

// WithValue — attach request-scoped values (use sparingly)
type ctxKey string
const RequestIDKey ctxKey = "requestID"

ctx = context.WithValue(ctx, RequestIDKey, "req-123")
reqID := ctx.Value(RequestIDKey).(string) // retrieve
```

```go
// Practical example: HTTP handler with DB query
func handleGet(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context() // request context — cancelled when client disconnects

    result, err := db.QueryContext(ctx, "SELECT ...")
    if err != nil {
        if ctx.Err() != nil {
            // client disconnected, log and return
            return
        }
        http.Error(w, err.Error(), 500)
        return
    }
    json.NewEncoder(w).Encode(result)
}

// Checking if context is done
func longRunning(ctx context.Context) error {
    for {
        select {
        case <-ctx.Done():
            return ctx.Err() // context.DeadlineExceeded or Canceled
        default:
            // do a unit of work
            doWork()
        }
    }
}
```

```mermaid
graph TD
    BG["context.Background()"] --> C1["WithCancel → ctx1, cancel1"]
    BG --> C2["WithTimeout(5s) → ctx2, cancel2"]
    C1 --> C3["WithValue('userID', 42) → ctx3"]
    C1 -->|cancel1 called| X1["ctx1 Done"]
    C2 -->|5s elapsed| X2["ctx2 Done — DeadlineExceeded"]
    C3 -->|parent cancelled| X3["ctx3 Done too"]
```

---

## 16. Generics (Go 1.18+)

```go
// Type parameters — write once, use with any type
// [T constraint] syntax

// Generic function
func Map[T, U any](slice []T, fn func(T) U) []U {
    result := make([]U, len(slice))
    for i, v := range slice {
        result[i] = fn(v)
    }
    return result
}

nums := Map([]int{1, 2, 3}, func(n int) string {
    return fmt.Sprintf("num%d", n)
}) // ["num1", "num2", "num3"]

// Type constraint — restrict what T can be
type Number interface {
    int | int32 | int64 | float32 | float64
}

func Sum[T Number](nums []T) T {
    var total T
    for _, v := range nums {
        total += v
    }
    return total
}

Sum([]int{1, 2, 3})         // 6
Sum([]float64{1.1, 2.2})    // 3.3

// Generic struct
type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(item T) {
    s.items = append(s.items, item)
}

func (s *Stack[T]) Pop() (T, bool) {
    var zero T
    if len(s.items) == 0 {
        return zero, false
    }
    top := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return top, true
}

// comparable constraint — allows == comparison
func Contains[T comparable](slice []T, item T) bool {
    for _, v := range slice {
        if v == item {
            return true
        }
    }
    return false
}

Contains([]string{"a","b","c"}, "b") // true
```

---

## 17. Packages & Modules

```
myapp/
├── go.mod          ← module definition + dependencies
├── go.sum          ← checksums for reproducible builds
├── main.go         ← package main
├── cmd/
│   └── server/
│       └── main.go
├── internal/       ← only importable within this module
│   ├── auth/
│   └── db/
├── pkg/            ← public, reusable packages
│   ├── config/
│   └── models/
└── vendor/         ← optional: vendor dependencies locally
```

```go
// go.mod
module github.com/yourname/myapp

go 1.21

require (
    github.com/gin-gonic/gin v1.9.1
    go.uber.org/zap v1.26.0
)

// Exported vs unexported
package models

type User struct {         // Exported — capital letter
    ID   int               // Exported field
    name string            // unexported — only accessible in package
}

func NewUser(id int, name string) *User { // Exported constructor
    return &User{ID: id, name: name}
}

func (u *User) Name() string { return u.name } // exported getter

// init() — runs once when package is imported
func init() {
    // setup code — e.g., register drivers, validate config
}
```

---

## 18. Testing

### 18.1 Unit Tests

```go
// math/calc.go
package math

func Add(a, b int) int { return a + b }

// math/calc_test.go — same package or math_test for black-box
package math

import "testing"

func TestAdd(t *testing.T) {
    result := Add(2, 3)
    if result != 5 {
        t.Errorf("Add(2,3) = %d; want 5", result)
    }
}

// Table-driven tests — idiomatic Go testing
func TestAddTable(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"positive", 2, 3, 5},
        {"zero", 0, 0, 0},
        {"negative", -1, 1, 0},
        {"large", 1000, 2000, 3000},
    }

    for _, tc := range tests {
        t.Run(tc.name, func(t *testing.T) { // sub-test
            got := Add(tc.a, tc.b)
            if got != tc.expected {
                t.Errorf("Add(%d, %d) = %d; want %d", tc.a, tc.b, got, tc.expected)
            }
        })
    }
}

// Run: go test ./...
// Run with race detector: go test -race ./...
// Benchmark: go test -bench=. ./...
```

### 18.2 Benchmarks

```go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ { // b.N set automatically by testing framework
        Add(2, 3)
    }
}

// Run: go test -bench=BenchmarkAdd -benchmem ./...
// Output: BenchmarkAdd-8   1000000000   0.23 ns/op   0 B/op   0 allocs/op
```

### 18.3 Mocking with Interfaces

```go
// Production code depends on interface — easy to mock
type UserStore interface {
    FindByID(id int) (*User, error)
}

type UserService struct {
    store UserStore
}

func (s *UserService) GetUser(id int) (*User, error) {
    return s.store.FindByID(id)
}

// Test mock
type mockStore struct {
    users map[int]*User
}

func (m *mockStore) FindByID(id int) (*User, error) {
    u, ok := m.users[id]
    if !ok {
        return nil, ErrNotFound
    }
    return u, nil
}

func TestGetUser(t *testing.T) {
    store := &mockStore{users: map[int]*User{1: {ID: 1, Name: "Alice"}}}
    svc := &UserService{store: store}

    u, err := svc.GetUser(1)
    if err != nil {
        t.Fatal(err)
    }
    if u.Name != "Alice" {
        t.Errorf("got %s; want Alice", u.Name)
    }
}
```

---

## 19. Standard Library Highlights

### 19.1 fmt

```go
fmt.Println("hello")                 // with newline
fmt.Printf("val: %v, type: %T\n", x, x) // formatted
fmt.Sprintf("name: %s", name)        // return string
fmt.Errorf("wrapped: %w", err)       // format error

// Verbs
// %v  — default format
// %+v — struct with field names
// %#v — Go syntax representation
// %T  — type of value
// %d  — integer decimal
// %f  — float (%.2f = 2 decimal places)
// %s  — string
// %q  — quoted string
// %p  — pointer address
// %b  — binary
// %x  — hexadecimal
```

### 19.2 os / io / bufio

```go
// Read file
data, err := os.ReadFile("file.txt")
content := string(data)

// Write file
os.WriteFile("out.txt", []byte("hello"), 0644)

// Buffered reading (efficient for large files)
f, _ := os.Open("large.txt")
defer f.Close()
scanner := bufio.NewScanner(f)
for scanner.Scan() {
    line := scanner.Text() // one line at a time
}

// Environment variables
val := os.Getenv("PORT")
os.Setenv("DEBUG", "true")

// Args
args := os.Args // os.Args[0] is the binary name
```

### 19.3 net/http

```go
// Simple HTTP server
http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusOK)
    json.NewEncoder(w).Encode(map[string]string{"status": "ok"})
})

http.ListenAndServe(":8080", nil)

// HTTP client
client := &http.Client{Timeout: 10 * time.Second}
resp, err := client.Get("https://api.example.com/data")
if err != nil {
    return err
}
defer resp.Body.Close()
body, _ := io.ReadAll(resp.Body)
```

### 19.4 encoding/json

```go
type Person struct {
    Name string `json:"name"`
    Age  int    `json:"age,omitempty"`
}

// Marshal — struct to JSON
p := Person{Name: "Alice", Age: 30}
data, err := json.Marshal(p)
// {"name":"Alice","age":30}

// Unmarshal — JSON to struct
var p2 Person
err = json.Unmarshal([]byte(`{"name":"Bob","age":25}`), &p2)

// Streaming encode/decode
json.NewEncoder(w).Encode(p)
json.NewDecoder(r.Body).Decode(&p2)
```

### 19.5 time

```go
now := time.Now()
t := time.Date(2024, time.January, 15, 10, 30, 0, 0, time.UTC)

// Duration
d := 5 * time.Second
d2 := 100 * time.Millisecond

// Formatting (reference time: Mon Jan 2 15:04:05 MST 2006)
formatted := now.Format("2006-01-02 15:04:05")
parsed, _ := time.Parse("2006-01-02", "2024-01-15")

// Timer & Ticker
timer := time.NewTimer(2 * time.Second)
<-timer.C // blocks until timer fires

ticker := time.NewTicker(1 * time.Second)
defer ticker.Stop()
for tick := range ticker.C {
    fmt.Println("tick:", tick)
}
```

---

## 20. Concurrency Patterns

### 20.1 Worker Pool

```go
// Distribute work across N goroutines
func workerPool(numWorkers, numJobs int) {
    jobs := make(chan int, numJobs)
    results := make(chan int, numJobs)

    // Start workers
    var wg sync.WaitGroup
    for w := 0; w < numWorkers; w++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for job := range jobs {         // receive until channel closed
                results <- process(job)     // send result
            }
        }()
    }

    // Send jobs
    for j := 0; j < numJobs; j++ {
        jobs <- j
    }
    close(jobs) // signal workers to stop

    // Wait then close results
    go func() {
        wg.Wait()
        close(results)
    }()

    // Collect results
    for r := range results {
        fmt.Println(r)
    }
}
```

```mermaid
graph LR
    JQ["Jobs Channel"] --> W1[Worker 1]
    JQ --> W2[Worker 2]
    JQ --> W3[Worker 3]
    W1 --> RQ["Results Channel"]
    W2 --> RQ
    W3 --> RQ
    RQ --> COL[Collector]
```

### 20.2 Pipeline

```go
// Chain of stages — each stage is a goroutine
// Each stage reads from input channel, processes, sends to output channel

func generate(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        for _, n := range nums {
            out <- n
        }
        close(out)
    }()
    return out
}

func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for n := range in {
            out <- n * n
        }
        close(out)
    }()
    return out
}

// Chain: generate → square → square
c := generate(2, 3, 4)
s1 := square(c)
s2 := square(s1)
for v := range s2 {
    fmt.Println(v) // 16, 81, 256
}
```

```mermaid
graph LR
    G[generate 2,3,4] -->|ch1| SQ1[square]
    SQ1 -->|ch2| SQ2[square]
    SQ2 -->|ch3| OUT[4 9 16 → 16 81 256]
```

### 20.3 Fan-Out / Fan-In

```go
// Fan-Out: distribute work to multiple goroutines
// Fan-In: merge results from multiple goroutines

func fanOut(in <-chan int, workers int) []<-chan int {
    channels := make([]<-chan int, workers)
    for i := 0; i < workers; i++ {
        channels[i] = square(in) // each worker reads same channel
    }
    return channels
}

func merge(channels ...<-chan int) <-chan int {
    var wg sync.WaitGroup
    merged := make(chan int, 100)

    output := func(c <-chan int) {
        defer wg.Done()
        for v := range c {
            merged <- v
        }
    }

    wg.Add(len(channels))
    for _, c := range channels {
        go output(c)
    }

    go func() {
        wg.Wait()
        close(merged)
    }()

    return merged
}
```

### 20.4 Rate Limiting

```go
// Token bucket rate limiter using ticker
limiter := time.NewTicker(200 * time.Millisecond) // 5 req/sec

for req := range requests {
    <-limiter.C     // wait for token
    go handle(req)
}

// Bursty rate limiter
burstyLimiter := make(chan time.Time, 3) // allow burst of 3

// Pre-fill burst
for i := 0; i < 3; i++ {
    burstyLimiter <- time.Now()
}

// Refill at rate
go func() {
    for t := range time.Tick(200 * time.Millisecond) {
        burstyLimiter <- t
    }
}()
```

---

## 21. Memory & GC

### 21.1 Stack vs Heap

```go
// Go compiler decides stack or heap via escape analysis
// go build -gcflags="-m" shows escape analysis

// Stack allocation — fast, no GC pressure
func stackAlloc() int {
    x := 42    // stays on stack — doesn't escape
    return x   // return value, not reference
}

// Heap allocation — x escapes to heap
func heapAlloc() *int {
    x := 42
    return &x  // x escapes — address returned
}
```

### 21.2 GC Tuning

```go
import "runtime"

// GOGC env var — default 100 (run GC when heap doubles)
// GOGC=off to disable GC (not recommended)
// GOGC=200 — GC runs when heap grows 200% (less frequent, more memory)

// Force GC
runtime.GC()

// Get stats
var stats runtime.MemStats
runtime.ReadMemStats(&stats)
fmt.Printf("Alloc: %v MB\n", stats.Alloc/1024/1024)
fmt.Printf("TotalAlloc: %v MB\n", stats.TotalAlloc/1024/1024)
fmt.Printf("NumGC: %v\n", stats.NumGC)
```

### 21.3 Avoiding Allocations

```go
// 1. Pre-allocate slices
s := make([]int, 0, 1000) // capacity hint avoids repeated doubling

// 2. Use sync.Pool for short-lived objects
var pool = sync.Pool{New: func() any { return &MyStruct{} }}

// 3. Avoid string + concatenation in loops
var sb strings.Builder
for _, s := range items {
    sb.WriteString(s) // O(n) total vs O(n²) for + operator
}

// 4. Struct field ordering — minimize padding
// BAD:
type Bad struct {
    A bool    // 1 byte + 7 padding
    B int64   // 8 bytes
    C bool    // 1 byte + 7 padding
}   // total: 24 bytes

// GOOD — larger fields first:
type Good struct {
    B int64   // 8 bytes
    A bool    // 1 byte
    C bool    // 1 byte + 6 padding
}   // total: 16 bytes

// 5. Escape analysis — return values, not pointers, where possible
```

---

## Quick Reference

### Common Pitfalls

| Pitfall | Problem | Fix |
|---|---|---|
| Goroutine closure loop | All goroutines capture same `i` | Pass `i` as argument |
| Nil interface | `var err *MyError = nil; return err` returns non-nil interface | Return `nil` directly |
| Slice aliasing | `b := a[1:3]` shares backing array | `copy()` for independence |
| Map concurrent access | Concurrent read+write panics | Use `sync.Mutex` or `sync.Map` |
| Goroutine leak | Goroutine blocks forever | Use `context` cancellation |
| Defer in loop | Defers accumulate until function ends | Move loop body to function |
| Missing error check | Silent failures | Always check `err != nil` |

### Essential Commands

```bash
go run main.go          # run directly
go build ./...          # build all packages
go test ./...           # run all tests
go test -race ./...     # detect race conditions
go test -cover ./...    # test coverage
go vet ./...            # static analysis
go fmt ./...            # format code
go mod tidy             # clean up go.mod/go.sum
go doc pkg.Func         # show documentation
golint ./...            # lint (install separately)
```

---

*End of Go Complete Reference Guide*
