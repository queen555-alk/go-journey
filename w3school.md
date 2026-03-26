# Go Learning Journal (W3Schools Track)

## Overview

This journal documents my learning journey with the Go programming language using W3Schools as my primary resource.

So far, I’ve covered the fundamentals — from understanding what Go is, to writing basic programs, and exploring its core data types.

---

## 1. Introduction to Go

Go (also known as Golang) is an open-source programming language developed by Google. It is designed to be:

* Simple and readable
* Fast and efficient (compiled language)
* Great for concurrency (handling multiple tasks at once)

### Key Takeaways:

* Go is **statically typed** → variable types are known at compile time.
* It is **compiled**, not interpreted → produces fast executables.
* It has a **minimalist syntax**, making it beginner-friendly.

---

## 2. Getting Started

### Writing My First Go Program

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

### Breakdown:

* `package main` → defines the main package (entry point of the program)
* `import "fmt"` → imports the format package for input/output
* `func main()` → execution starts here
* `fmt.Println()` → prints output to the console

### Insight:

Go programs are structured and strict — even small syntax mistakes will cause compilation errors.

---

## 3. Go Syntax Basics

### Rules I Learned:

* Every Go file starts with a **package declaration**
* Code blocks are defined with `{ }`
* Statements do **not require semicolons** (automatic insertion)

### Example:

```go
package main

import "fmt"

func main() {
    fmt.Println("Learning Go is fun!")
}
```

### Observation:

Go enforces clean, consistent formatting — no unnecessary syntax clutter.

---

## 4. Variables in Go

### Declaring Variables

```go
var name string = "John"
```

Or using shorthand:

```go
name := "John"
```

### Key Points:

* `var` keyword is used for explicit declaration
* `:=` is shorthand (only inside functions)
* Go can **infer types automatically**

### Multiple Variables:

```go
var a, b, c int = 1, 2, 3
```

---

## 5. Constants

Constants are values that **cannot be changed** after declaration.

```go
const PI = 3.14
```

### Insights:

* Use constants for fixed values (e.g., mathematical values)
* Declared using `const` keyword
* Cannot use `:=` for constants

---

## 6. Data Types in Go

This is the section I just completed — and it’s foundational.

Go data types are divided into several categories:

---

### Numeric Types

#### Integers

```go
var x int = 10
```

Types include:

* `int`
* `int8`, `int16`, `int32`, `int64`
* `uint` (unsigned integers)

#### Floating Point

```go
var y float32 = 3.14
```

Types:

* `float32`
* `float64`

---

### String Type

```go
var greeting string = "Hello, Go!"
```

* Strings are sequences of characters
* Enclosed in double quotes
* Immutable (cannot be changed directly)

---

### Boolean Type

```go
var isGoFun bool = true
```

* Only two values: `true` or `false`
* Commonly used in conditions

---

### Type Inference

Go can automatically detect types:

```go
x := 42        // int
y := 3.14      // float64
z := "GoLang"  // string
```

### Insight:

This reduces verbosity while keeping type safety.

---

### Type Conversion

Go does **not allow implicit type conversion**.

```go
var x int = 10
var y float64 = float64(x)
```

### Key Lesson:

* You must explicitly convert types
* Prevents unexpected bugs

---

## Reflections So Far

* Go feels **strict but clean**
* The syntax is minimal yet powerful
* Type safety is a major design principle
* I appreciate how Go avoids "magic" — everything is explicit

---

## Challenges Faced

* Remembering that Go doesn’t allow unused variables
* Adjusting to explicit type conversion
* Understanding the difference between `var` and `:=`

---

## Next Steps

* Control structures (`if`, `else`, `switch`)
* Loops (`for`)
* Functions
* Arrays and slices

---
