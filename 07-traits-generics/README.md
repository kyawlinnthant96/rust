# Traits and Generics

Write flexible, reusable code with traits (interfaces) and generics (type parameters).

## Traits

Traits define shared behavior - similar to interfaces in other languages.

### Defining a Trait

```rust
pub trait Summary {
    fn summarize(&self) -> String;
}
```

### Implementing a Trait

```rust
pub struct NewsArticle {
    pub headline: String,
    pub location: String,
    pub author: String,
    pub content: String,
}

impl Summary for NewsArticle {
    fn summarize(&self) -> String {
        format!("{}, by {} ({})", self.headline, self.author, self.location)
    }
}

pub struct Tweet {
    pub username: String,
    pub content: String,
    pub reply: bool,
    pub retweet: bool,
}

impl Summary for Tweet {
    fn summarize(&self) -> String {
        format!("{}: {}", self.username, self.content)
    }
}
```

### Using Traits

```rust
fn main() {
    let tweet = Tweet {
        username: String::from("horse_ebooks"),
        content: String::from("of course, as you probably already know, people"),
        reply: false,
        retweet: false,
    };

    println!("1 new tweet: {}", tweet.summarize());
}
```

---

## Default Implementations

```rust
pub trait Summary {
    fn summarize_author(&self) -> String;

    fn summarize(&self) -> String {
        format!("(Read more from {}...)", self.summarize_author())
    }
}

impl Summary for Tweet {
    fn summarize_author(&self) -> String {
        format!("@{}", self.username)
    }
    // Uses default implementation of summarize()
}

fn main() {
    let tweet = Tweet {
        username: String::from("horse_ebooks"),
        content: String::from("content"),
        reply: false,
        retweet: false,
    };

    println!("{}", tweet.summarize());  // Uses default implementation
}
```

---

## Traits as Parameters

### impl Trait Syntax

```rust
pub fn notify(item: &impl Summary) {
    println!("Breaking news! {}", item.summarize());
}
```

### Trait Bound Syntax

```rust
pub fn notify<T: Summary>(item: &T) {
    println!("Breaking news! {}", item.summarize());
}
```

### Multiple Trait Bounds

```rust
use std::fmt::{Debug, Display};

// impl Trait syntax
pub fn notify(item: &(impl Summary + Display)) {
    // ...
}

// Trait bound syntax
pub fn notify<T: Summary + Display>(item: &T) {
    // ...
}
```

### where Clauses

For complex trait bounds:

```rust
// ❌ Hard to read
fn some_function<T: Display + Clone, U: Clone + Debug>(t: &T, u: &U) -> i32 {
    // ...
}

// ✅ Clearer with where
fn some_function<T, U>(t: &T, u: &U) -> i32
where
    T: Display + Clone,
    U: Clone + Debug,
{
    // ...
}
```

---

## Returning Types that Implement Traits

```rust
fn returns_summarizable() -> impl Summary {
    Tweet {
        username: String::from("horse_ebooks"),
        content: String::from("content"),
        reply: false,
        retweet: false,
    }
}
```

**Limitation:** Can only return ONE concrete type:

```rust
// ❌ ERROR: Can't return different types
fn returns_summarizable(switch: bool) -> impl Summary {
    if switch {
        NewsArticle { /* ... */ }
    } else {
        Tweet { /* ... */ }  // ERROR!
    }
}
```

---

## Trait Bounds with Conditionally Implemented Methods

```rust
use std::fmt::Display;

struct Pair<T> {
    x: T,
    y: T,
}

impl<T> Pair<T> {
    fn new(x: T, y: T) -> Self {
        Self { x, y }
    }
}

// Only implement cmp_display if T implements Display + PartialOrd
impl<T: Display + PartialOrd> Pair<T> {
    fn cmp_display(&self) {
        if self.x >= self.y {
            println!("The largest member is x = {}", self.x);
        } else {
            println!("The largest member is y = {}", self.y);
        }
    }
}
```

---

## Blanket Implementations

Implement a trait for any type that implements another trait:

```rust
// From std library
impl<T: Display> ToString for T {
    // Any type implementing Display automatically gets ToString
    fn to_string(&self) -> String {
        // ...
    }
}
```

---

## Generics

Write code that works with multiple types.

### Generic Functions

```rust
fn largest<T: PartialOrd>(list: &[T]) -> &T {
    let mut largest = &list[0];

    for item in list {
        if item > largest {
            largest = item;
        }
    }

    largest
}

fn main() {
    let number_list = vec![34, 50, 25, 100, 65];
    let result = largest(&number_list);
    println!("The largest number is {}", result);

    let char_list = vec!['y', 'm', 'a', 'q'];
    let result = largest(&char_list);
    println!("The largest char is {}", result);
}
```

### Generic Structs

```rust
struct Point<T> {
    x: T,
    y: T,
}

fn main() {
    let integer = Point { x: 5, y: 10 };
    let float = Point { x: 1.0, y: 4.0 };
}
```

### Multiple Generic Type Parameters

```rust
struct Point<T, U> {
    x: T,
    y: U,
}

fn main() {
    let both_integer = Point { x: 5, y: 10 };
    let both_float = Point { x: 1.0, y: 4.0 };
    let integer_and_float = Point { x: 5, y: 4.0 };
}
```

### Generic Enums

```rust
enum Option<T> {
    Some(T),
    None,
}

enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

### Generic Methods

```rust
struct Point<T> {
    x: T,
    y: T,
}

impl<T> Point<T> {
    fn x(&self) -> &T {
        &self.x
    }
}

// Method only for Point<f32>
impl Point<f32> {
    fn distance_from_origin(&self) -> f32 {
        (self.x.powi(2) + self.y.powi(2)).sqrt()
    }
}

fn main() {
    let p = Point { x: 5, y: 10 };
    println!("p.x = {}", p.x());

    let p = Point { x: 5.0, y: 10.0 };
    println!("Distance: {}", p.distance_from_origin());
}
```

### Mixing Generic Types

```rust
struct Point<X1, Y1> {
    x: X1,
    y: Y1,
}

impl<X1, Y1> Point<X1, Y1> {
    fn mixup<X2, Y2>(self, other: Point<X2, Y2>) -> Point<X1, Y2> {
        Point {
            x: self.x,
            y: other.y,
        }
    }
}

fn main() {
    let p1 = Point { x: 5, y: 10.4 };
    let p2 = Point { x: "Hello", y: 'c' };

    let p3 = p1.mixup(p2);
    println!("p3.x = {}, p3.y = {}", p3.x, p3.y);  // 5, c
}
```

---

## Performance of Generics

**Monomorphization**: Rust generates specific code for each concrete type at compile time.

```rust
let integer = Some(5);
let float = Some(5.0);
```

Compiler generates:
```rust
enum Option_i32 {
    Some(i32),
    None,
}

enum Option_f64 {
    Some(f64),
    None,
}
```

**Zero cost abstraction** - no runtime overhead!

---

## Common Standard Traits

### Debug

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let rect = Rectangle { width: 30, height: 50 };
    println!("{:?}", rect);
    println!("{:#?}", rect);  // Pretty print
}
```

### Clone and Copy

```rust
#[derive(Clone, Copy)]
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p1 = Point { x: 5, y: 10 };
    let p2 = p1;  // Copied (Copy trait)
    let p3 = p1.clone();  // Explicitly cloned

    println!("{} {} {}", p1.x, p2.x, p3.x);  // All valid
}
```

### PartialEq and Eq

```rust
#[derive(PartialEq, Eq)]
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p1 = Point { x: 5, y: 10 };
    let p2 = Point { x: 5, y: 10 };

    println!("{}", p1 == p2);  // true
}
```

### PartialOrd and Ord

```rust
#[derive(PartialEq, Eq, PartialOrd, Ord)]
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p1 = Point { x: 5, y: 10 };
    let p2 = Point { x: 6, y: 10 };

    println!("{}", p1 < p2);  // true
}
```

---

## Associated Types

Define placeholder types in traits:

```rust
pub trait Iterator {
    type Item;  // Associated type

    fn next(&mut self) -> Option<Self::Item>;
}

struct Counter {
    count: u32,
}

impl Iterator for Counter {
    type Item = u32;  // Concrete type

    fn next(&mut self) -> Option<Self::Item> {
        self.count += 1;
        if self.count < 6 {
            Some(self.count)
        } else {
            None
        }
    }
}
```

### Associated Types vs Generics

```rust
// With generics - can implement multiple times
trait MyTrait<T> {
    fn method(&self, value: T);
}

// With associated types - can only implement once
trait MyTrait {
    type Item;
    fn method(&self, value: Self::Item);
}
```

---

## Operator Overloading

Implement operators for custom types:

```rust
use std::ops::Add;

#[derive(Debug, Copy, Clone, PartialEq)]
struct Point {
    x: i32,
    y: i32,
}

impl Add for Point {
    type Output = Point;

    fn add(self, other: Point) -> Point {
        Point {
            x: self.x + other.x,
            y: self.y + other.y,
        }
    }
}

fn main() {
    let p1 = Point { x: 1, y: 0 };
    let p2 = Point { x: 2, y: 3 };
    let p3 = p1 + p2;  // Uses Add trait
    println!("{:?}", p3);  // Point { x: 3, y: 3 }
}
```

---

## Supertraits

Require one trait to implement another:

```rust
use std::fmt;

trait OutlinePrint: fmt::Display {  // Requires Display
    fn outline_print(&self) {
        let output = self.to_string();  // Can use Display's to_string
        let len = output.len();
        println!("{}", "*".repeat(len + 4));
        println!("*{}*", " ".repeat(len + 2));
        println!("* {} *", output);
        println!("*{}*", " ".repeat(len + 2));
        println!("{}", "*".repeat(len + 4));
    }
}

struct Point {
    x: i32,
    y: i32,
}

impl fmt::Display for Point {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "({}, {})", self.x, self.y)
    }
}

impl OutlinePrint for Point {}

fn main() {
    let p = Point { x: 3, y: 7 };
    p.outline_print();
}
```

---

## Newtype Pattern

Wrap external type to implement traits:

```rust
use std::fmt;

struct Wrapper(Vec<String>);

impl fmt::Display for Wrapper {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "[{}]", self.0.join(", "))
    }
}

fn main() {
    let w = Wrapper(vec![String::from("hello"), String::from("world")]);
    println!("w = {}", w);
}
```

---

## Real-World Example: Serialization Trait

```rust
trait Serialize {
    fn serialize(&self) -> String;
}

struct User {
    id: u32,
    name: String,
    email: String,
}

impl Serialize for User {
    fn serialize(&self) -> String {
        format!("{{\"id\":{},\"name\":\"{}\",\"email\":\"{}\"}}",
                self.id, self.name, self.email)
    }
}

struct Product {
    id: u32,
    name: String,
    price: f64,
}

impl Serialize for Product {
    fn serialize(&self) -> String {
        format!("{{\"id\":{},\"name\":\"{}\",\"price\":{}}}",
                self.id, self.name, self.price)
    }
}

fn save_to_db<T: Serialize>(item: &T) {
    let json = item.serialize();
    println!("Saving: {}", json);
    // Save to database...
}

fn main() {
    let user = User {
        id: 1,
        name: String::from("Alice"),
        email: String::from("alice@example.com"),
    };

    let product = Product {
        id: 101,
        name: String::from("Laptop"),
        price: 999.99,
    };

    save_to_db(&user);
    save_to_db(&product);
}
```

---

## Best Practices

### 1. Prefer Traits Over Inheritance

```rust
// ❌ No inheritance in Rust

// ✅ Composition with traits
trait Drawable {
    fn draw(&self);
}

struct Circle { radius: f64 }
struct Square { side: f64 }

impl Drawable for Circle {
    fn draw(&self) { println!("Drawing circle"); }
}

impl Drawable for Square {
    fn draw(&self) { println!("Drawing square"); }
}
```

### 2. Use Generic Type Parameters When Type is Known at Compile Time

```rust
// ✅ Generic - zero-cost abstraction
fn process<T: Serialize>(item: T) {
    // Compiler generates specific function for each type
}
```

### 3. Use Trait Objects for Runtime Polymorphism

```rust
// Dynamic dispatch (covered in advanced topics)
fn process(item: &dyn Serialize) {
    // Runtime polymorphism
}
```

### 4. Implement Common Traits

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
struct MyType {
    // ...
}
```

---

## Trait Object vs Generic

```rust
// Generic - monomorphized at compile time
fn process_generic<T: Trait>(items: Vec<T>) {
    // All items must be same type
}

// Trait object - dynamic dispatch at runtime
fn process_dynamic(items: Vec<Box<dyn Trait>>) {
    // Items can be different types
}
```

---

## Next Steps

1. **08-testing/** - Learn how to write tests in Rust
2. Practice with exercises in **exercises/07-traits-generics/**
3. Read about [traits](https://doc.rust-lang.org/book/ch10-02-traits.html) in the Rust Book
4. Explore trait-based design patterns

Key takeaways:
- Traits define shared behavior (like interfaces)
- Generics enable type-safe, reusable code
- Zero-cost abstractions - no runtime overhead
- Traits can have default implementations
- Use trait bounds to constrain generic types
- Associated types provide cleaner APIs than generics
