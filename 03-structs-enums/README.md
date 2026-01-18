# Structs and Enums

Custom data types in Rust using structs, enums, pattern matching, and methods.

## Structs

Structs let you create custom types that group related data together.

### Defining and Instantiating Structs

```rust
// Define a struct
struct User {
    username: String,
    email: String,
    sign_in_count: u64,
    active: bool,
}

fn main() {
    // Create an instance
    let user1 = User {
        email: String::from("user@example.com"),
        username: String::from("someuser"),
        active: true,
        sign_in_count: 1,
    };

    // Access fields
    println!("{}", user1.email);
}
```

### Mutable Structs

```rust
fn main() {
    let mut user1 = User {
        email: String::from("user@example.com"),
        username: String::from("someuser"),
        active: true,
        sign_in_count: 1,
    };

    user1.email = String::from("newemail@example.com");
}
```

**Note:** Entire instance must be mutable - can't mark individual fields.

### Field Init Shorthand

```rust
fn build_user(email: String, username: String) -> User {
    User {
        email,     // Same as email: email
        username,  // Same as username: username
        active: true,
        sign_in_count: 1,
    }
}
```

### Struct Update Syntax

```rust
fn main() {
    let user1 = User {
        email: String::from("user@example.com"),
        username: String::from("someuser"),
        active: true,
        sign_in_count: 1,
    };

    // Create user2 with some values from user1
    let user2 = User {
        email: String::from("another@example.com"),
        ..user1  // Remaining fields from user1
    };

    // Note: user1.username and user1.email are moved to user2
}
```

---

## Tuple Structs

Structs without named fields:

```rust
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);

fn main() {
    let black = Color(0, 0, 0);
    let origin = Point(0, 0, 0);

    // Access by index
    println!("R: {}, G: {}, B: {}", black.0, black.1, black.2);
}
```

---

## Unit-Like Structs

Structs without any fields:

```rust
struct AlwaysEqual;

fn main() {
    let subject = AlwaysEqual;
}
```

Useful for traits (covered in 07-traits-generics).

---

## Method Syntax

Methods are functions defined within the context of a struct.

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    // Method: takes &self as first parameter
    fn area(&self) -> u32 {
        self.width * self.height
    }

    // Method with mutable self
    fn scale(&mut self, factor: u32) {
        self.width *= factor;
        self.height *= factor;
    }

    // Method that consumes self
    fn consume(self) {
        println!("Consuming rectangle");
    }
}

fn main() {
    let rect = Rectangle {
        width: 30,
        height: 50,
    };

    println!("Area: {}", rect.area());

    let mut rect2 = Rectangle { width: 10, height: 20 };
    rect2.scale(2);
    println!("Scaled: {} x {}", rect2.width, rect2.height);
}
```

### Method Parameters

- `&self`: Borrows instance (read-only)
- `&mut self`: Borrows instance mutably (can modify)
- `self`: Takes ownership (consumes instance)

---

## Associated Functions

Functions in `impl` block that don't take `self`:

```rust
impl Rectangle {
    // Associated function (not a method)
    fn square(size: u32) -> Rectangle {
        Rectangle {
            width: size,
            height: size,
        }
    }
}

fn main() {
    // Call with :: syntax
    let sq = Rectangle::square(25);
}
```

**Common use:** Constructors (like `String::from()`)

---

## Multiple impl Blocks

```rust
impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }
}

impl Rectangle {
    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
}
```

---

## Enums

Enums allow you to define a type by enumerating its possible variants.

### Basic Enum

```rust
enum IpAddrKind {
    V4,
    V6,
}

fn main() {
    let four = IpAddrKind::V4;
    let six = IpAddrKind::V6;

    route(IpAddrKind::V4);
}

fn route(ip_kind: IpAddrKind) {
    // ...
}
```

### Enums with Data

```rust
enum IpAddr {
    V4(u8, u8, u8, u8),
    V6(String),
}

fn main() {
    let home = IpAddr::V4(127, 0, 0, 1);
    let loopback = IpAddr::V6(String::from("::1"));
}
```

### Enums with Different Types

```rust
enum Message {
    Quit,                       // No data
    Move { x: i32, y: i32 },   // Named fields
    Write(String),              // Single String
    ChangeColor(i32, i32, i32), // Three i32s
}

impl Message {
    fn call(&self) {
        // Method on enum
    }
}

fn main() {
    let m = Message::Write(String::from("hello"));
    m.call();
}
```

---

## The Option Enum

Rust doesn't have null. Instead, it uses `Option<T>`:

```rust
enum Option<T> {
    Some(T),
    None,
}
```

### Using Option

```rust
fn main() {
    let some_number = Some(5);
    let some_string = Some("a string");
    let absent_number: Option<i32> = None;

    // Cannot add Option<i32> and i32 directly
    let x: i32 = 5;
    let y: Option<i32> = Some(5);
    // let sum = x + y;  // ❌ ERROR

    // Must handle Option first
    let sum = x + y.unwrap_or(0);  // ✅ OK
}
```

### Why Option is Better Than Null

```rust
fn divide(numerator: f64, denominator: f64) -> Option<f64> {
    if denominator == 0.0 {
        None
    } else {
        Some(numerator / denominator)
    }
}

fn main() {
    let result = divide(10.0, 2.0);

    // Compiler forces you to handle both cases
    match result {
        Some(value) => println!("Result: {}", value),
        None => println!("Cannot divide by zero"),
    }
}
```

---

## Pattern Matching with match

### Basic match

```rust
enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter,
}

fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => 1,
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter => 25,
    }
}
```

### match with Blocks

```rust
fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => {
            println!("Lucky penny!");
            1
        }
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter => 25,
    }
}
```

### Patterns That Bind to Values

```rust
#[derive(Debug)]
enum UsState {
    Alaska,
    Alabama,
    // ...
}

enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter(UsState),
}

fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => 1,
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter(state) => {
            println!("State quarter from {:?}!", state);
            25
        }
    }
}
```

### Matching with Option<T>

```rust
fn plus_one(x: Option<i32>) -> Option<i32> {
    match x {
        None => None,
        Some(i) => Some(i + 1),
    }
}

fn main() {
    let five = Some(5);
    let six = plus_one(five);
    let none = plus_one(None);
}
```

### Matches Are Exhaustive

```rust
fn plus_one(x: Option<i32>) -> Option<i32> {
    match x {
        Some(i) => Some(i + 1),
        // ❌ ERROR: pattern `None` not covered
    }
}
```

**Must handle all cases!**

### Catch-All Pattern

```rust
fn main() {
    let dice_roll = 9;

    match dice_roll {
        3 => add_fancy_hat(),
        7 => remove_fancy_hat(),
        other => move_player(other),  // Binds to variable
    }

    match dice_roll {
        3 => add_fancy_hat(),
        7 => remove_fancy_hat(),
        _ => (),  // Do nothing for all other cases
    }
}
```

---

## if let - Concise Control Flow

When you only care about one pattern:

```rust
// Using match
let config_max = Some(3u8);
match config_max {
    Some(max) => println!("The maximum is {}", max),
    _ => (),
}

// Using if let (more concise)
let config_max = Some(3u8);
if let Some(max) = config_max {
    println!("The maximum is {}", max);
}
```

### if let with else

```rust
let mut count = 0;
let coin = Coin::Quarter(UsState::Alaska);

if let Coin::Quarter(state) = coin {
    println!("State quarter from {:?}!", state);
} else {
    count += 1;
}
```

---

## Pattern Matching Techniques

### Destructuring Structs

```rust
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p = Point { x: 0, y: 7 };

    match p {
        Point { x, y: 0 } => println!("On the x axis at {}", x),
        Point { x: 0, y } => println!("On the y axis at {}", y),
        Point { x, y } => println!("On neither axis: ({}, {})", x, y),
    }
}
```

### Matching Ranges

```rust
fn main() {
    let x = 5;

    match x {
        1..=5 => println!("one through five"),
        _ => println!("something else"),
    }

    let c = 'c';
    match c {
        'a'..='j' => println!("early ASCII letter"),
        'k'..='z' => println!("late ASCII letter"),
        _ => println!("something else"),
    }
}
```

### Multiple Patterns

```rust
fn main() {
    let x = 1;

    match x {
        1 | 2 => println!("one or two"),
        3 => println!("three"),
        _ => println!("anything"),
    }
}
```

### Match Guards

```rust
fn main() {
    let num = Some(4);

    match num {
        Some(x) if x < 5 => println!("less than five: {}", x),
        Some(x) => println!("{}", x),
        None => (),
    }
}
```

---

## Real-World Example: HTTP Response

```rust
enum HttpStatus {
    Ok,
    NotFound,
    ServerError(String),
}

struct Response {
    status: HttpStatus,
    body: String,
}

impl Response {
    fn new(status: HttpStatus, body: String) -> Response {
        Response { status, body }
    }

    fn handle(&self) {
        match &self.status {
            HttpStatus::Ok => {
                println!("Success: {}", self.body);
            }
            HttpStatus::NotFound => {
                println!("404: Resource not found");
            }
            HttpStatus::ServerError(msg) => {
                eprintln!("500: Server error - {}", msg);
            }
        }
    }
}

fn main() {
    let resp = Response::new(
        HttpStatus::Ok,
        String::from("Hello, World!"),
    );
    resp.handle();

    let error_resp = Response::new(
        HttpStatus::ServerError(String::from("Database connection failed")),
        String::from(""),
    );
    error_resp.handle();
}
```

---

## Derive Traits

Common traits can be automatically implemented:

```rust
#[derive(Debug, Clone, PartialEq)]
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p1 = Point { x: 5, y: 10 };
    let p2 = p1.clone();

    println!("{:?}", p1);  // Debug trait
    println!("{}", p1 == p2);  // PartialEq trait
}
```

**Common derivable traits:**
- `Debug`: Enable `{:?}` formatting
- `Clone`: Enable `.clone()` method
- `Copy`: Enable copy semantics
- `PartialEq`: Enable `==` and `!=`
- `Eq`: Marker for full equality
- `PartialOrd`: Enable `<`, `>`, `<=`, `>=`
- `Ord`: Enable full ordering

---

## Best Practices

### 1. Use Structs for Related Data

```rust
// ❌ Not good
fn calculate_area(width: u32, height: u32) -> u32 {
    width * height
}

// ✅ Better
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }
}
```

### 2. Use Enums for Variants

```rust
// ❌ Not type-safe
fn process_message(msg_type: &str, data: String) {
    // ...
}

// ✅ Better
enum Message {
    Text(String),
    Image(String),
    Video(String),
}

fn process_message(msg: Message) {
    // Compiler ensures all cases handled
}
```

### 3. Prefer match Over if let for Multiple Cases

```rust
// ❌ Verbose
if let Some(x) = value {
    // ...
} else {
    // ...
}

// ✅ Better when multiple patterns
match value {
    Some(x) => { /* ... */ }
    None => { /* ... */ }
}
```

---

## Common Patterns

### Builder Pattern

```rust
struct User {
    username: String,
    email: String,
    active: bool,
}

impl User {
    fn new(username: String, email: String) -> Self {
        User {
            username,
            email,
            active: true,
        }
    }
}
```

### Newtype Pattern

```rust
struct Meters(f64);
struct Kilometers(f64);

impl Meters {
    fn to_kilometers(&self) -> Kilometers {
        Kilometers(self.0 / 1000.0)
    }
}
```

---

## Next Steps

1. **04-collections/** - Learn about Vec, String, HashMap
2. Practice with exercises in **exercises/03-structs-enums/**
3. Experiment with different struct and enum designs
4. Read about [enums](https://doc.rust-lang.org/book/ch06-00-enums.html) in the Rust Book

Key takeaways:
- Structs group related data
- Enums represent variants of a type
- Pattern matching with `match` is exhaustive
- Methods provide behavior for custom types
- Use `Option<T>` instead of null
