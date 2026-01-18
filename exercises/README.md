# Rust Exercises

Hands-on practice exercises to reinforce concepts from each section.

## How to Use These Exercises

1. Read the corresponding section in the curriculum first
2. Attempt the exercises without looking at solutions
3. Verify your solutions by running `cargo test`
4. Compare with provided solutions if stuck

## Exercise Structure

Each section has exercises organized by difficulty:
- **Easy**: Basic understanding of concepts
- **Medium**: Apply concepts in different contexts
- **Hard**: Combine multiple concepts or solve complex problems

---

## Section-by-Section Exercises

### 00-setup-installation

**Goal**: Verify your Rust environment is working correctly.

#### Exercise 1: Hello, Rust!
Create a new binary project and modify it to print "Hello, Rust!"

```bash
cargo new hello_rust
cd hello_rust
# Edit src/main.rs
cargo run
```

#### Exercise 2: Check Your Tools
Verify all tools are installed:
```bash
rustc --version
cargo --version
rustfmt --version
clippy-driver --version
```

---

### 01-basics

#### Exercise 1: Temperature Converter
Write functions to convert between Fahrenheit and Celsius.

```rust
fn fahrenheit_to_celsius(f: f64) -> f64 {
    // Your code here
}

fn celsius_to_fahrenheit(c: f64) -> f64 {
    // Your code here
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_f_to_c() {
        assert!((fahrenheit_to_celsius(32.0) - 0.0).abs() < 0.01);
        assert!((fahrenheit_to_celsius(212.0) - 100.0).abs() < 0.01);
    }

    #[test]
    fn test_c_to_f() {
        assert!((celsius_to_fahrenheit(0.0) - 32.0).abs() < 0.01);
        assert!((celsius_to_fahrenheit(100.0) - 212.0).abs() < 0.01);
    }
}
```

#### Exercise 2: Fibonacci Sequence
Write a function that returns the nth Fibonacci number.

```rust
fn fibonacci(n: u32) -> u32 {
    // Your code here
}

#[test]
fn test_fibonacci() {
    assert_eq!(fibonacci(0), 0);
    assert_eq!(fibonacci(1), 1);
    assert_eq!(fibonacci(6), 8);
    assert_eq!(fibonacci(10), 55);
}
```

#### Exercise 3: FizzBuzz
Print numbers 1 to n, but:
- "Fizz" for multiples of 3
- "Buzz" for multiples of 5
- "FizzBuzz" for multiples of both

```rust
fn fizzbuzz(n: i32) -> Vec<String> {
    // Your code here
}

#[test]
fn test_fizzbuzz() {
    let result = fizzbuzz(15);
    assert_eq!(result[0], "1");
    assert_eq!(result[2], "Fizz");
    assert_eq!(result[4], "Buzz");
    assert_eq!(result[14], "FizzBuzz");
}
```

---

### 02-ownership

#### Exercise 1: Fix the Ownership Errors
```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;
    println!("{}, world!", s1);  // Fix this error
}
```

#### Exercise 2: String Manipulator
Write a function that takes ownership of a String, appends text, and returns it.

```rust
fn append_bar(s: String) -> String {
    // Your code here
}

#[test]
fn test_append() {
    let s = String::from("foo");
    let result = append_bar(s);
    assert_eq!(result, "foobar");
}
```

#### Exercise 3: Borrowing Practice
Implement a function that calculates string length without taking ownership.

```rust
fn calculate_length(s: &String) -> usize {
    // Your code here
}

#[test]
fn test_length() {
    let s = String::from("hello");
    assert_eq!(calculate_length(&s), 5);
    assert_eq!(s, "hello");  // s still valid
}
```

#### Exercise 4: Mutable References
Write a function that modifies a string in place.

```rust
fn make_uppercase(s: &mut String) {
    // Your code here
}

#[test]
fn test_uppercase() {
    let mut s = String::from("hello");
    make_uppercase(&mut s);
    assert_eq!(s, "HELLO");
}
```

---

### 03-structs-enums

#### Exercise 1: Rectangle Calculator
Create a Rectangle struct with methods for area and perimeter.

```rust
struct Rectangle {
    // Your fields here
}

impl Rectangle {
    fn new(width: u32, height: u32) -> Rectangle {
        // Your code here
    }

    fn area(&self) -> u32 {
        // Your code here
    }

    fn perimeter(&self) -> u32 {
        // Your code here
    }
}

#[test]
fn test_rectangle() {
    let rect = Rectangle::new(10, 20);
    assert_eq!(rect.area(), 200);
    assert_eq!(rect.perimeter(), 60);
}
```

#### Exercise 2: Traffic Light Enum
Create an enum for traffic lights with a method to get next state.

```rust
enum TrafficLight {
    // Your variants here
}

impl TrafficLight {
    fn next(&self) -> TrafficLight {
        // Your code here
    }

    fn duration_seconds(&self) -> u32 {
        // Your code here
    }
}
```

#### Exercise 3: Shape Calculator
Create shapes with different properties and calculate their areas.

```rust
enum Shape {
    Circle(f64),
    Rectangle(f64, f64),
    Triangle(f64, f64),
}

impl Shape {
    fn area(&self) -> f64 {
        // Your code here
    }
}

#[test]
fn test_shapes() {
    let circle = Shape::Circle(5.0);
    assert!((circle.area() - 78.54).abs() < 0.1);

    let rect = Shape::Rectangle(4.0, 5.0);
    assert_eq!(rect.area(), 20.0);
}
```

---

### 04-collections

#### Exercise 1: Vector Operations
Implement functions for common vector operations.

```rust
fn sum(v: &Vec<i32>) -> i32 {
    // Return sum of all elements
}

fn average(v: &Vec<i32>) -> f64 {
    // Return average
}

fn median(v: &Vec<i32>) -> i32 {
    // Return median (sort first)
}

fn mode(v: &Vec<i32>) -> i32 {
    // Return most common value
}
```

#### Exercise 2: Word Frequency Counter
Count word frequency in a text string.

```rust
use std::collections::HashMap;

fn word_frequency(text: &str) -> HashMap<String, usize> {
    // Your code here
}

#[test]
fn test_word_frequency() {
    let text = "hello world hello rust world world";
    let freq = word_frequency(text);
    assert_eq!(freq.get("hello"), Some(&2));
    assert_eq!(freq.get("world"), Some(&3));
    assert_eq!(freq.get("rust"), Some(&1));
}
```

#### Exercise 3: Pig Latin Converter
Convert English text to Pig Latin:
- Words starting with vowel: add "hay"
- Words starting with consonant: move first letter to end, add "ay"

```rust
fn pig_latin(word: &str) -> String {
    // Your code here
}

#[test]
fn test_pig_latin() {
    assert_eq!(pig_latin("first"), "irstfay");
    assert_eq!(pig_latin("apple"), "applehay");
}
```

---

### 05-error-handling

#### Exercise 1: Safe Division
Implement division that returns Result instead of panicking.

```rust
fn divide(a: f64, b: f64) -> Result<f64, String> {
    // Your code here
}

#[test]
fn test_divide() {
    assert_eq!(divide(10.0, 2.0), Ok(5.0));
    assert!(divide(10.0, 0.0).is_err());
}
```

#### Exercise 2: File Reader with Error Handling
Read a file and handle all possible errors.

```rust
use std::fs;
use std::io;

fn read_file_contents(path: &str) -> Result<String, io::Error> {
    // Your code here
}
```

#### Exercise 3: Custom Error Type
Create a custom error enum for a calculator.

```rust
#[derive(Debug, PartialEq)]
enum CalculatorError {
    DivisionByZero,
    NegativeSquareRoot,
    InvalidOperation,
}

fn calculate(op: &str, a: f64, b: f64) -> Result<f64, CalculatorError> {
    // Your code here
}
```

---

### 06-modules-crates

#### Exercise 1: Organize a Restaurant
Create a module hierarchy for a restaurant:
```
restaurant
├── front_of_house
│   ├── hosting
│   └── serving
└── back_of_house
```

#### Exercise 2: Use External Crate
Use the `rand` crate to create a number guessing game.

```rust
use rand::Rng;

fn guessing_game() {
    // Generate random number 1-100
    // Take user input
    // Give feedback (too high/too low)
    // Repeat until correct
}
```

---

### 07-traits-generics

#### Exercise 1: Summary Trait
Create a trait for summarizing different types of content.

```rust
trait Summary {
    fn summarize(&self) -> String;
}

struct NewsArticle {
    headline: String,
    author: String,
}

struct Tweet {
    username: String,
    content: String,
}

// Implement Summary for both
```

#### Exercise 2: Generic Function
Write a generic function to find the largest element.

```rust
fn largest<T: PartialOrd>(list: &[T]) -> &T {
    // Your code here
}

#[test]
fn test_largest() {
    let numbers = vec![34, 50, 25, 100, 65];
    assert_eq!(largest(&numbers), &100);

    let chars = vec!['y', 'm', 'a', 'q'];
    assert_eq!(largest(&chars), &'y');
}
```

#### Exercise 3: Pair Struct
Create a generic Pair struct with conditional methods.

```rust
use std::fmt::Display;

struct Pair<T> {
    first: T,
    second: T,
}

impl<T> Pair<T> {
    fn new(first: T, second: T) -> Self {
        // Your code here
    }
}

impl<T: Display + PartialOrd> Pair<T> {
    fn cmp_display(&self) {
        // Print the larger value
    }
}
```

---

### 08-testing

#### Exercise 1: Test a Calculator
Write comprehensive tests for a calculator module.

```rust
pub fn add(a: i32, b: i32) -> i32 { a + b }
pub fn subtract(a: i32, b: i32) -> i32 { a - b }
pub fn multiply(a: i32, b: i32) -> i32 { a * b }
pub fn divide(a: i32, b: i32) -> Option<i32> {
    if b == 0 { None } else { Some(a / b) }
}

#[cfg(test)]
mod tests {
    use super::*;

    // Write tests here
}
```

#### Exercise 2: Integration Test
Create an integration test for a library crate.

#### Exercise 3: Documentation Test
Write documentation with testable examples.

---

### 09-advanced

#### Exercise 1: Thread Pool
Implement a simple thread pool for executing tasks.

#### Exercise 2: Async HTTP Client
Create an async function that fetches multiple URLs concurrently.

```rust
use tokio;

async fn fetch_urls(urls: Vec<&str>) -> Vec<Result<String, reqwest::Error>> {
    // Your code here
}
```

#### Exercise 3: Macro Creation
Create a macro that generates getter and setter methods.

```rust
macro_rules! make_accessors {
    // Your macro here
}

struct Person {
    name: String,
    age: u32,
}

make_accessors!(Person, name: String, age: u32);
```

---

## Project Ideas

Apply everything you've learned:

### Beginner Projects
1. **CLI Todo App**: Add, remove, list tasks
2. **File Organizer**: Sort files by extension
3. **Simple Calculator**: REPL-style calculator
4. **Word Counter**: Analyze text files

### Intermediate Projects
1. **HTTP Server**: Basic web server
2. **Chat Application**: Client-server chat with threads
3. **JSON Parser**: Parse and query JSON data
4. **Database**: Simple key-value store

### Advanced Projects
1. **Web Framework**: Minimal web framework with routing
2. **Async Runtime**: Basic async executor
3. **Parser**: Language parser with macros
4. **Game Engine**: 2D game engine basics

---

## Additional Resources

### Practice Platforms
- [Exercism Rust Track](https://exercism.org/tracks/rust)
- [Rustlings](https://github.com/rust-lang/rustlings)
- [LeetCode Rust](https://leetcode.com/)
- [Codewars Rust](https://www.codewars.com/)

### Books
- [The Rust Programming Language](https://doc.rust-lang.org/book/)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [The Rustonomicon](https://doc.rust-lang.org/nomicon/)

### Community
- [Rust Users Forum](https://users.rust-lang.org/)
- [Rust Discord](https://discord.gg/rust-lang)
- [r/rust Subreddit](https://www.reddit.com/r/rust/)

---

## Tips for Success

1. **Practice Daily**: Even 30 minutes a day builds skill
2. **Read Error Messages**: Rust's errors are helpful
3. **Use Clippy**: Learn best practices
4. **Read Other's Code**: Study popular crates
5. **Build Projects**: Apply knowledge to real problems
6. **Join Community**: Ask questions, help others

---

Happy coding! Remember: Every Rust developer struggled with the borrow checker at first. Keep practicing!
