# Rust Basics

Fundamental concepts of Rust programming including variables, data types, functions, and control flow.

## Variables and Mutability

### Immutable by Default

In Rust, variables are **immutable by default** - this is a key safety feature.

```rust
fn main() {
    let x = 5;
    println!("The value of x is: {}", x);

    // x = 6; // ❌ ERROR: cannot assign twice to immutable variable
}
```

### Mutable Variables

Use `mut` keyword to make variables mutable:

```rust
fn main() {
    let mut x = 5;
    println!("The value of x is: {}", x);

    x = 6; // ✅ OK: variable is mutable
    println!("The value of x is: {}", x);
}
```

### Constants

Constants are always immutable and must have type annotations:

```rust
const MAX_POINTS: u32 = 100_000;
const PI: f64 = 3.14159;

fn main() {
    println!("Max points: {}", MAX_POINTS);
}
```

**Constants vs Variables:**
- Constants use `const` keyword, not `let`
- Constants MUST have type annotations
- Constants can be declared in any scope, including global
- Constants can only be set to constant expressions, not runtime values
- Naming convention: `SCREAMING_SNAKE_CASE`

### Shadowing

You can declare a new variable with the same name (shadowing the previous one):

```rust
fn main() {
    let x = 5;
    let x = x + 1;  // Shadows previous x

    {
        let x = x * 2;  // Shadows previous x in this scope
        println!("Inner scope x: {}", x);  // 12
    }

    println!("Outer scope x: {}", x);  // 6
}
```

**Shadowing vs Mutability:**
- Shadowing creates a new variable (can change type)
- Mutation modifies existing variable (type must stay same)

```rust
// Shadowing: Can change type
let spaces = "   ";
let spaces = spaces.len();  // ✅ OK: str → usize

// Mutation: Cannot change type
let mut spaces = "   ";
spaces = spaces.len();  // ❌ ERROR: expected &str, found usize
```

---

## Data Types

Rust is a **statically typed** language - all types must be known at compile time.

### Scalar Types

Represent a single value.

#### Integers

| Length | Signed | Unsigned |
|--------|--------|----------|
| 8-bit  | `i8`   | `u8`     |
| 16-bit | `i16`  | `u16`    |
| 32-bit | `i32`  | `u32`    |
| 64-bit | `i64`  | `u64`    |
| 128-bit| `i128` | `u128`   |
| arch   | `isize`| `usize`  |

```rust
fn main() {
    let x: i32 = 42;           // Signed 32-bit integer
    let y: u64 = 100;          // Unsigned 64-bit integer
    let z = 5;                 // i32 by default

    // Integer literals
    let decimal = 98_222;      // Decimal
    let hex = 0xff;            // Hexadecimal
    let octal = 0o77;          // Octal
    let binary = 0b1111_0000;  // Binary
    let byte = b'A';           // Byte (u8 only)
}
```

**Signed vs Unsigned:**
- Signed (`i`): Can store negative and positive numbers
  - Range: -(2<sup>n-1</sup>) to 2<sup>n-1</sup> - 1
- Unsigned (`u`): Only positive numbers (and zero)
  - Range: 0 to 2<sup>n</sup> - 1

**Default:** `i32` (generally fastest, even on 64-bit systems)

#### Floating-Point Numbers

```rust
fn main() {
    let x: f64 = 2.0;    // f64 (default)
    let y: f32 = 3.0;    // f32
}
```

- `f32`: 32-bit, single precision
- `f64`: 64-bit, double precision (default)

#### Boolean

```rust
fn main() {
    let t: bool = true;
    let f = false;  // Type annotation optional
}
```

#### Character

```rust
fn main() {
    let c: char = 'z';
    let z = 'ℤ';
    let heart = '😻';  // Unicode scalar value
}
```

**Note:** `char` is 4 bytes, represents Unicode Scalar Value

---

### Compound Types

Group multiple values into one type.

#### Tuples

Fixed-size collection of values with different types:

```rust
fn main() {
    let tup: (i32, f64, u8) = (500, 6.4, 1);

    // Destructuring
    let (x, y, z) = tup;
    println!("y = {}", y);

    // Access by index
    let five_hundred = tup.0;
    let six_point_four = tup.1;
    let one = tup.2;
}
```

**Unit Type:** Empty tuple `()` represents no value:
```rust
fn do_something() -> () {
    // Implicitly returns ()
}
```

#### Arrays

Fixed-size collection of values with **same type**:

```rust
fn main() {
    let a = [1, 2, 3, 4, 5];
    let months = ["January", "February", "March"];

    // With type annotation and length
    let a: [i32; 5] = [1, 2, 3, 4, 5];

    // Initialize with same value
    let a = [3; 5];  // [3, 3, 3, 3, 3]

    // Accessing elements
    let first = a[0];
    let second = a[1];
}
```

**Arrays vs Vectors:**
- Arrays: Fixed size, stack-allocated
- Vectors: Dynamic size, heap-allocated (covered in 04-collections)

---

## Functions

### Basic Function Syntax

```rust
fn main() {
    println!("Hello, world!");

    another_function();
    print_number(5);
    print_labeled_measurement(5, 'h');
}

fn another_function() {
    println!("Another function.");
}

fn print_number(x: i32) {
    println!("The value of x is: {}", x);
}

fn print_labeled_measurement(value: i32, unit_label: char) {
    println!("The measurement is: {}{}", value, unit_label);
}
```

**Function naming:** `snake_case` convention

### Parameters vs Arguments

- **Parameters**: Variables in function definition
- **Arguments**: Actual values passed to function

```rust
fn add(x: i32, y: i32) {  // x and y are parameters
    println!("{} + {} = {}", x, y, x + y);
}

fn main() {
    add(5, 3);  // 5 and 3 are arguments
}
```

### Return Values

```rust
fn five() -> i32 {
    5  // No semicolon = expression (returns value)
}

fn plus_one(x: i32) -> i32 {
    x + 1  // Expression returns value
}

fn plus_two(x: i32) -> i32 {
    return x + 2;  // Explicit return (early return)
}

fn main() {
    let x = five();         // 5
    let y = plus_one(5);    // 6
    let z = plus_two(5);    // 7
}
```

**Important:** Remove semicolon from last line to return value:
```rust
fn plus_one(x: i32) -> i32 {
    x + 1;  // ❌ ERROR: semicolon makes it a statement (returns ())
}
```

### Statements vs Expressions

- **Statements**: Instructions that perform action, no return value
- **Expressions**: Evaluate to resulting value

```rust
fn main() {
    let y = 6;  // Statement

    let x = {
        let y = 3;
        y + 1  // Expression (no semicolon)
    };

    println!("x = {}", x);  // x = 4
}
```

---

## Control Flow

### if Expressions

```rust
fn main() {
    let number = 6;

    if number < 5 {
        println!("condition was true");
    } else {
        println!("condition was false");
    }
}
```

#### Multiple Conditions with else if

```rust
fn main() {
    let number = 6;

    if number % 4 == 0 {
        println!("number is divisible by 4");
    } else if number % 3 == 0 {
        println!("number is divisible by 3");
    } else if number % 2 == 0 {
        println!("number is divisible by 2");
    } else {
        println!("number is not divisible by 4, 3, or 2");
    }
}
```

#### Using if in a let Statement

```rust
fn main() {
    let condition = true;
    let number = if condition { 5 } else { 6 };

    println!("The value of number is: {}", number);
}
```

**Important:** Both arms must return same type:
```rust
let number = if condition { 5 } else { "six" };  // ❌ ERROR
```

---

### Loops

Rust has three loop types: `loop`, `while`, `for`.

#### loop - Infinite Loop

```rust
fn main() {
    loop {
        println!("again!");
        break;  // Exit loop
    }
}
```

#### Returning Values from Loops

```rust
fn main() {
    let mut counter = 0;

    let result = loop {
        counter += 1;

        if counter == 10 {
            break counter * 2;  // Return value
        }
    };

    println!("The result is {}", result);  // 20
}
```

#### Loop Labels

```rust
fn main() {
    let mut count = 0;

    'outer: loop {
        let mut remaining = 10;

        loop {
            if remaining == 9 {
                break;  // Break inner loop
            }
            if count == 2 {
                break 'outer;  // Break outer loop
            }
            remaining -= 1;
        }

        count += 1;
    }
}
```

#### while - Conditional Loop

```rust
fn main() {
    let mut number = 3;

    while number != 0 {
        println!("{}!", number);
        number -= 1;
    }

    println!("LIFTOFF!!!");
}
```

#### for - Iterating Over Collections

```rust
fn main() {
    let a = [10, 20, 30, 40, 50];

    // Iterate over array
    for element in a {
        println!("the value is: {}", element);
    }

    // Iterate over range
    for number in 1..4 {  // 1, 2, 3 (4 excluded)
        println!("{}", number);
    }

    // Iterate over range (inclusive)
    for number in 1..=4 {  // 1, 2, 3, 4 (4 included)
        println!("{}", number);
    }

    // Reverse iteration
    for number in (1..4).rev() {  // 3, 2, 1
        println!("{}", number);
    }
}
```

---

## Comments

```rust
// This is a single-line comment

fn main() {
    // Comments can be at the end of lines too
    let x = 5;  // This is x

    /*
     * Multi-line comment
     * Can span multiple lines
     */
    let y = 10;
}

/// Documentation comment for the following item
/// Supports **Markdown**
///
/// # Examples
/// ```
/// let x = add(2, 3);
/// assert_eq!(x, 5);
/// ```
fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

---

## String Formatting

### println! Macro

```rust
fn main() {
    // Basic printing
    println!("Hello, world!");

    // With placeholders
    println!("The value is {}", 5);
    println!("{} + {} = {}", 2, 3, 5);

    // Named arguments
    println!("{name} is {age} years old", name="Alice", age=30);

    // Positional arguments
    println!("{0} {1} {0}", "Alice", "Bob");  // Alice Bob Alice

    // Debug formatting
    println!("{:?}", (3, 4));  // (3, 4)
    println!("{:#?}", vec![1, 2, 3]);  // Pretty-print

    // Binary, hex, octal
    println!("Binary: {:b}", 10);     // 1010
    println!("Hex: {:x}", 255);       // ff
    println!("Octal: {:o}", 10);      // 12

    // Padding and alignment
    println!("{:5}", 1);      // "    1" (right-aligned)
    println!("{:<5}", 1);     // "1    " (left-aligned)
    println!("{:^5}", 1);     // "  1  " (center-aligned)
    println!("{:05}", 1);     // "00001" (zero-padded)
}
```

---

## Type Inference and Annotations

Rust has powerful type inference but you can always be explicit:

```rust
fn main() {
    // Type inference
    let x = 5;           // i32 (inferred)
    let y = 2.0;         // f64 (inferred)

    // Explicit type annotations
    let x: i32 = 5;
    let y: f64 = 2.0;

    // When inference needs help
    let guess: u32 = "42".parse().expect("Not a number!");
}
```

---

## Numeric Operations

```rust
fn main() {
    // Addition
    let sum = 5 + 10;

    // Subtraction
    let difference = 95.5 - 4.3;

    // Multiplication
    let product = 4 * 30;

    // Division
    let quotient = 56.7 / 32.2;
    let floored = 2 / 3;  // 0 (integer division)

    // Remainder
    let remainder = 43 % 5;

    // Compound assignment
    let mut x = 5;
    x += 1;  // x = x + 1
    x -= 1;  // x = x - 1
    x *= 2;  // x = x * 2
    x /= 2;  // x = x / 2
    x %= 2;  // x = x % 2
}
```

### Integer Overflow

```rust
fn main() {
    let x: u8 = 255;
    // let y = x + 1;  // ❌ Panic in debug mode, wraps to 0 in release

    // Explicit wrapping
    let y = x.wrapping_add(1);      // 0
    let z = x.checked_add(1);       // None
    let a = x.overflowing_add(1);   // (0, true)
    let b = x.saturating_add(1);    // 255
}
```

---

## Type Casting

```rust
fn main() {
    let x = 10;
    let y = x as f64;     // i32 → f64

    let a = 10.5;
    let b = a as i32;     // f64 → i32 (truncates to 10)

    let c = 255u8;
    let d = c as i8;      // u8 → i8 (wraps to -1)
}
```

---

## Practice Examples

### Example 1: Temperature Converter

```rust
fn fahrenheit_to_celsius(f: f64) -> f64 {
    (f - 32.0) * 5.0 / 9.0
}

fn celsius_to_fahrenheit(c: f64) -> f64 {
    c * 9.0 / 5.0 + 32.0
}

fn main() {
    let temp_f = 68.0;
    let temp_c = fahrenheit_to_celsius(temp_f);
    println!("{}°F = {:.2}°C", temp_f, temp_c);

    let temp_c = 20.0;
    let temp_f = celsius_to_fahrenheit(temp_c);
    println!("{}°C = {:.2}°F", temp_c, temp_f);
}
```

### Example 2: Fibonacci Sequence

```rust
fn fibonacci(n: u32) -> u32 {
    if n == 0 {
        return 0;
    } else if n == 1 {
        return 1;
    }

    let mut prev = 0;
    let mut curr = 1;

    for _ in 2..=n {
        let next = prev + curr;
        prev = curr;
        curr = next;
    }

    curr
}

fn main() {
    for i in 0..10 {
        println!("fibonacci({}) = {}", i, fibonacci(i));
    }
}
```

### Example 3: FizzBuzz

```rust
fn fizzbuzz(n: i32) {
    for i in 1..=n {
        if i % 15 == 0 {
            println!("FizzBuzz");
        } else if i % 3 == 0 {
            println!("Fizz");
        } else if i % 5 == 0 {
            println!("Buzz");
        } else {
            println!("{}", i);
        }
    }
}

fn main() {
    fizzbuzz(20);
}
```

---

## Common Pitfalls

### 1. Missing Type Annotation When Needed

```rust
// ❌ ERROR: Can't infer type
let guess = "42".parse().expect("Not a number!");

// ✅ OK: Explicit type
let guess: u32 = "42".parse().expect("Not a number!");
```

### 2. Semicolon on Return Expression

```rust
fn add(x: i32, y: i32) -> i32 {
    x + y;  // ❌ ERROR: returns (), not i32
}

fn add(x: i32, y: i32) -> i32 {
    x + y   // ✅ OK: expression returns i32
}
```

### 3. Mutating Immutable Variable

```rust
let x = 5;
x += 1;  // ❌ ERROR: cannot mutate immutable variable

let mut x = 5;
x += 1;  // ✅ OK
```

---

## Next Steps

Now that you understand the basics, proceed to:

1. **02-ownership/** - Learn Rust's unique ownership system
2. Practice with exercises in **exercises/01-basics/**
3. Try modifying the examples above
4. Build small programs using these concepts

Key takeaways:
- Variables are immutable by default (use `mut` to change)
- Rust has strong static typing with powerful inference
- Functions use `snake_case`, constants use `SCREAMING_SNAKE_CASE`
- Expressions return values, statements don't
- Use `for` loops for iteration (safer than indexing)
