# Ownership in Rust

Rust's most unique and powerful feature - ownership system for memory safety without garbage collection.

## Why Ownership Matters

Most languages handle memory in one of two ways:
- **Garbage Collection** (Java, Python, Go): Automatic but with runtime overhead
- **Manual Memory Management** (C, C++): Fast but error-prone (memory leaks, double frees, dangling pointers)

**Rust's Solution:** Ownership system enforced at compile time - memory safety without runtime cost!

---

## The Three Rules of Ownership

```
1. Each value in Rust has an OWNER
2. There can only be ONE owner at a time
3. When the owner goes out of scope, the value is DROPPED
```

---

## Ownership Basics

### The Stack and the Heap

**Stack:**
- Fast (LIFO - Last In, First Out)
- Fixed size data types
- Data must have known, fixed size at compile time

**Heap:**
- Slower (must search for space)
- Dynamic size data types
- Provides a pointer (stored on stack) to data on heap

```rust
fn main() {
    // Stack allocation
    let x = 5;              // i32 on stack
    let y = true;           // bool on stack

    // Heap allocation
    let s = String::from("hello");  // String data on heap, pointer on stack
}
```

---

## Ownership with Primitive Types (Copy)

Simple scalar values implement the `Copy` trait - they're copied when assigned:

```rust
fn main() {
    let x = 5;
    let y = x;  // x is COPIED to y (both valid)

    println!("x = {}, y = {}", x, y);  // ✅ OK: both still valid
}
```

**Types that implement Copy:**
- All integer types (`i32`, `u64`, etc.)
- Boolean (`bool`)
- Floating point (`f64`, `f32`)
- Character (`char`)
- Tuples containing only Copy types: `(i32, i32)` ✅, `(i32, String)` ❌

---

## Ownership with Heap Data (Move)

Heap-allocated data is **moved**, not copied:

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;  // s1 is MOVED to s2 (s1 no longer valid)

    // println!("{}", s1);  // ❌ ERROR: value borrowed here after move
    println!("{}", s2);     // ✅ OK
}
```

### What Happens During a Move?

```
Before move:
s1 -> [ptr, len, capacity] -> "hello" (on heap)

After let s2 = s1:
s1 -> [INVALID]
s2 -> [ptr, len, capacity] -> "hello" (on heap)
```

Rust **invalidates s1** to prevent double-free error!

### Visualizing the Problem

```rust
// What Rust prevents (in C++):
String s1 = "hello";
String s2 = s1;  // Both point to same memory
// When s1 and s2 go out of scope, both try to free same memory - CRASH!
```

---

## Cloning - Deep Copy

To actually copy heap data, use `.clone()`:

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1.clone();  // Deep copy - new heap allocation

    println!("s1 = {}, s2 = {}", s1, s2);  // ✅ Both valid
}
```

**Performance note:** `.clone()` is expensive - avoid if possible.

---

## Ownership and Functions

Passing a value to a function **moves** or **copies** it:

```rust
fn main() {
    let s = String::from("hello");
    takes_ownership(s);  // s is moved into function
    // println!("{}", s);  // ❌ ERROR: value moved

    let x = 5;
    makes_copy(x);  // x is copied (i32 implements Copy)
    println!("{}", x);  // ✅ OK: x still valid
}

fn takes_ownership(some_string: String) {
    println!("{}", some_string);
}  // some_string dropped here

fn makes_copy(some_integer: i32) {
    println!("{}", some_integer);
}  // some_integer dropped, but it's just a copy
```

### Returning Ownership

```rust
fn main() {
    let s1 = gives_ownership();         // Function returns ownership
    let s2 = String::from("hello");
    let s3 = takes_and_gives_back(s2);  // s2 moved in, s3 moved out

    // println!("{}", s2);  // ❌ ERROR: s2 was moved
    println!("{}", s3);     // ✅ OK
}

fn gives_ownership() -> String {
    let some_string = String::from("yours");
    some_string  // Ownership moved to caller
}

fn takes_and_gives_back(a_string: String) -> String {
    a_string  // Ownership moved back to caller
}
```

### The Problem with Taking Ownership

```rust
fn main() {
    let s1 = String::from("hello");
    let len = calculate_length(s1);
    // println!("{}", s1);  // ❌ ERROR: s1 was moved
    println!("Length: {}", len);
}

fn calculate_length(s: String) -> usize {
    s.len()
}  // s dropped here
```

This is inconvenient! Solution: **References and Borrowing**

---

## References and Borrowing

**Reference:** A pointer that doesn't own the data (like looking at a book without taking it)

```rust
fn main() {
    let s1 = String::from("hello");
    let len = calculate_length(&s1);  // Pass reference (borrow)

    println!("The length of '{}' is {}.", s1, len);  // ✅ s1 still valid
}

fn calculate_length(s: &String) -> usize {  // s is a reference
    s.len()
}  // s goes out of scope, but it doesn't own the data, so nothing is dropped
```

**Borrowing:** Creating a reference to a value without taking ownership.

### References are Immutable by Default

```rust
fn main() {
    let s = String::from("hello");
    change(&s);  // Borrow s
}

fn change(some_string: &String) {
    some_string.push_str(", world");  // ❌ ERROR: cannot mutate through immutable reference
}
```

---

## Mutable References

```rust
fn main() {
    let mut s = String::from("hello");
    change(&mut s);  // Mutable borrow
    println!("{}", s);  // "hello, world"
}

fn change(some_string: &mut String) {
    some_string.push_str(", world");  // ✅ OK
}
```

### The Big Restriction: Only ONE Mutable Reference

```rust
fn main() {
    let mut s = String::from("hello");

    let r1 = &mut s;
    let r2 = &mut s;  // ❌ ERROR: cannot borrow `s` as mutable more than once

    println!("{}, {}", r1, r2);
}
```

**Why?** Prevents **data races** at compile time:
- Two or more pointers access same data
- At least one is writing
- No synchronization mechanism

### This Works (Scopes Don't Overlap):

```rust
fn main() {
    let mut s = String::from("hello");

    {
        let r1 = &mut s;
        println!("{}", r1);
    }  // r1 goes out of scope

    let r2 = &mut s;  // ✅ OK: r1 no longer exists
    println!("{}", r2);
}
```

---

## Mixing Mutable and Immutable References

Cannot have mutable reference while immutable references exist:

```rust
fn main() {
    let mut s = String::from("hello");

    let r1 = &s;      // ✅ OK
    let r2 = &s;      // ✅ OK
    let r3 = &mut s;  // ❌ ERROR: cannot borrow as mutable

    println!("{}, {}, {}", r1, r2, r3);
}
```

### Non-Lexical Lifetimes (NLL)

Reference's scope ends at its **last use**:

```rust
fn main() {
    let mut s = String::from("hello");

    let r1 = &s;     // ✅ OK
    let r2 = &s;     // ✅ OK
    println!("{} and {}", r1, r2);  // Last use of r1 and r2

    let r3 = &mut s;  // ✅ OK: r1 and r2 no longer used after this point
    println!("{}", r3);
}
```

---

## The Rules of References

```
1. At any given time, you can have EITHER:
   - ONE mutable reference, OR
   - ANY NUMBER of immutable references

2. References must always be VALID (no dangling references)
```

---

## Dangling References

Rust prevents dangling references at compile time:

```rust
fn main() {
    let reference_to_nothing = dangle();
}

fn dangle() -> &String {  // ❌ ERROR: missing lifetime specifier
    let s = String::from("hello");
    &s  // s is dropped, reference would be dangling
}  // s goes out of scope and is dropped
```

**Fix:** Return the String itself (transfer ownership):

```rust
fn no_dangle() -> String {
    let s = String::from("hello");
    s  // Ownership is moved to caller
}
```

---

## The Slice Type

Slices let you reference a contiguous sequence of elements without taking ownership.

### String Slices

```rust
fn main() {
    let s = String::from("hello world");

    let hello = &s[0..5];   // "hello"
    let world = &s[6..11];  // "world"

    // Shorthand
    let hello = &s[..5];    // Same as &s[0..5]
    let world = &s[6..];    // Same as &s[6..11]
    let whole = &s[..];     // Same as &s[0..11]
}
```

**Type:** `&str` (string slice)

### Using String Slices

```rust
fn first_word(s: &String) -> &str {
    let bytes = s.as_bytes();

    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[..i];
        }
    }

    &s[..]
}

fn main() {
    let mut s = String::from("hello world");
    let word = first_word(&s);  // Immutable borrow

    // s.clear();  // ❌ ERROR: cannot borrow as mutable (word still exists)

    println!("First word: {}", word);
}
```

### String Literals Are Slices

```rust
let s = "Hello, world!";  // Type: &str (string slice)
```

String literals are stored in the binary - they're slices pointing to that location.

### String Slices as Parameters

```rust
// ❌ Not ideal: only accepts String
fn first_word(s: &String) -> &str {
    // ...
}

// ✅ Better: accepts both String and &str
fn first_word(s: &str) -> &str {
    // ...
}

fn main() {
    let my_string = String::from("hello world");
    let word = first_word(&my_string);  // Works with String

    let my_string_literal = "hello world";
    let word = first_word(my_string_literal);  // Works with &str
}
```

---

## Array Slices

```rust
fn main() {
    let a = [1, 2, 3, 4, 5];
    let slice = &a[1..3];  // [2, 3]

    assert_eq!(slice, &[2, 3]);
}
```

**Type:** `&[i32]` (slice of i32)

---

## Common Patterns

### Pattern 1: Read-Only Access

```rust
fn print_length(s: &String) {
    println!("Length: {}", s.len());
}

fn main() {
    let s = String::from("hello");
    print_length(&s);
    println!("{}", s);  // ✅ s still valid
}
```

### Pattern 2: Modifying Data

```rust
fn append_world(s: &mut String) {
    s.push_str(", world");
}

fn main() {
    let mut s = String::from("hello");
    append_world(&mut s);
    println!("{}", s);  // "hello, world"
}
```

### Pattern 3: Consuming Data

```rust
fn consume(s: String) {
    println!("{}", s);
}  // s is dropped here

fn main() {
    let s = String::from("hello");
    consume(s);  // s is moved
    // println!("{}", s);  // ❌ ERROR: value moved
}
```

---

## Ownership Decision Tree

```
Need to use data?
│
├─ Only reading data?
│  └─ Use &T (immutable reference)
│
├─ Need to modify data?
│  └─ Use &mut T (mutable reference)
│
└─ Need to transfer ownership?
   └─ Use T (move ownership)
```

---

## Common Mistakes

### Mistake 1: Using Value After Move

```rust
let s1 = String::from("hello");
let s2 = s1;
println!("{}", s1);  // ❌ ERROR
```

**Fix:** Clone or use references.

### Mistake 2: Multiple Mutable References

```rust
let mut s = String::from("hello");
let r1 = &mut s;
let r2 = &mut s;  // ❌ ERROR
```

**Fix:** Ensure references don't overlap.

### Mistake 3: Mutable and Immutable Together

```rust
let mut s = String::from("hello");
let r1 = &s;
let r2 = &mut s;  // ❌ ERROR
```

**Fix:** Wait for immutable references to finish being used.

---

## Real-World Example: Buffer Management

```rust
fn process_data(buffer: &mut Vec<u8>) {
    // Modify buffer in place
    buffer.push(42);
    buffer.extend_from_slice(&[1, 2, 3]);
}

fn analyze_data(buffer: &Vec<u8>) -> usize {
    // Read-only access
    buffer.len()
}

fn main() {
    let mut data = Vec::new();

    process_data(&mut data);  // Mutable borrow
    let size = analyze_data(&data);  // Immutable borrow

    println!("Buffer size: {}", size);
    println!("Data: {:?}", data);  // data still valid
}
```

---

## Ownership Best Practices

1. **Prefer borrowing over moving** unless you need ownership
2. **Use immutable references** unless you need to mutate
3. **Keep borrow scopes small** to avoid conflicts
4. **Use slices** (&str, &[T]) instead of owned types when possible
5. **Clone sparingly** - only when necessary for correctness
6. **Let the compiler guide you** - error messages are helpful!

---

## Memory Safety Guarantees

Rust's ownership system prevents:

- ✅ No null pointer dereferences
- ✅ No dangling pointers
- ✅ No data races
- ✅ No use-after-free
- ✅ No double-free
- ✅ No buffer overflows (with bounds checking)

All checked at **compile time** with **zero runtime overhead**!

---

## Next Steps

Now that you understand ownership:

1. **03-structs-enums/** - Apply ownership to custom types
2. Practice with exercises in **exercises/02-ownership/**
3. Read the [Ownership chapter](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html) in the Rust Book
4. Experiment with different ownership patterns

Key takeaways:
- Each value has exactly one owner
- Values are moved by default (unless they implement Copy)
- Use references to borrow without taking ownership
- Mutable and immutable borrows cannot coexist
- Compiler prevents memory safety bugs at compile time
