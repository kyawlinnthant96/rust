# Testing in Rust

Write robust, maintainable code with unit tests, integration tests, and documentation tests.

## Why Testing Matters

Rust's testing features help you:
- Verify code correctness
- Prevent regressions
- Document expected behavior
- Refactor confidently

---

## Unit Tests

Tests that verify individual units of code in isolation.

### Basic Test

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn it_works() {
        let result = 2 + 2;
        assert_eq!(result, 4);
    }
}
```

### Running Tests

```bash
# Run all tests
cargo test

# Run specific test
cargo test it_works

# Run tests with output
cargo test -- --show-output

# Run tests in sequence (not parallel)
cargo test -- --test-threads=1
```

---

## Test Assertions

### assert!

```rust
#[test]
fn test_assert() {
    let result = 2 + 2;
    assert!(result == 4);
    assert!(result > 3);
}
```

### assert_eq! and assert_ne!

```rust
#[test]
fn test_assert_eq() {
    let result = 2 + 2;
    assert_eq!(result, 4);
    assert_ne!(result, 5);
}
```

### Custom Failure Messages

```rust
#[test]
fn greeting_contains_name() {
    let result = greeting("Carol");
    assert!(
        result.contains("Carol"),
        "Greeting did not contain name, value was `{}`",
        result
    );
}

fn greeting(name: &str) -> String {
    format!("Hello {}!", name)
}
```

---

## Testing for Panics

### #[should_panic]

```rust
pub struct Guess {
    value: i32,
}

impl Guess {
    pub fn new(value: i32) -> Guess {
        if value < 1 || value > 100 {
            panic!("Guess value must be between 1 and 100, got {}.", value);
        }
        Guess { value }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    #[should_panic]
    fn greater_than_100() {
        Guess::new(200);
    }
}
```

### With Expected Message

```rust
#[test]
#[should_panic(expected = "between 1 and 100")]
fn greater_than_100() {
    Guess::new(200);
}
```

---

## Using Result<T, E> in Tests

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn it_works() -> Result<(), String> {
        if 2 + 2 == 4 {
            Ok(())
        } else {
            Err(String::from("two plus two does not equal four"))
        }
    }
}
```

**Note:** Can't use `#[should_panic]` with Result<T, E> tests.

---

## Test Organization

### Example Library Structure

**src/lib.rs:**
```rust
pub fn add_two(a: i32) -> i32 {
    internal_adder(a, 2)
}

fn internal_adder(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn internal() {
        // Can test private functions
        assert_eq!(4, internal_adder(2, 2));
    }

    #[test]
    fn public() {
        assert_eq!(4, add_two(2));
    }
}
```

---

## Integration Tests

Test your library as external users would.

### tests/ Directory

```
my_project/
├── Cargo.toml
├── src/
│   └── lib.rs
└── tests/
    ├── integration_test.rs
    └── common/
        └── mod.rs
```

**tests/integration_test.rs:**
```rust
use my_project;  // Import as external crate

#[test]
fn it_adds_two() {
    assert_eq!(4, my_project::add_two(2));
}
```

### Running Integration Tests

```bash
# Run all tests
cargo test

# Run only integration tests
cargo test --test integration_test

# Run specific integration test
cargo test --test integration_test -- it_adds_two
```

### Common Test Module

**tests/common/mod.rs:**
```rust
pub fn setup() {
    // Common test setup code
}
```

**tests/integration_test.rs:**
```rust
mod common;

#[test]
fn test_with_setup() {
    common::setup();
    // Test code...
}
```

---

## Testing Binary Crates

Integration tests only work with library crates.

**Pattern:** Move logic to `src/lib.rs`, keep minimal code in `src/main.rs`:

**src/lib.rs:**
```rust
pub fn run(config: Config) -> Result<(), Box<dyn Error>> {
    // Main logic here
    Ok(())
}
```

**src/main.rs:**
```rust
use my_project;

fn main() {
    // Minimal code
    if let Err(e) = my_project::run(config) {
        eprintln!("Application error: {}", e);
        std::process::exit(1);
    }
}
```

---

## Ignoring Tests

```rust
#[test]
fn it_works() {
    assert_eq!(2 + 2, 4);
}

#[test]
#[ignore]
fn expensive_test() {
    // Expensive test that takes a long time
}
```

```bash
# Run only ignored tests
cargo test -- --ignored

# Run all tests including ignored
cargo test -- --include-ignored
```

---

## Test Configuration

### Conditional Compilation

```rust
#[cfg(test)]
mod tests {
    // This code only compiles during testing
}

#[test]
fn test() {
    // Test code
}
```

### Test-Only Dependencies

**Cargo.toml:**
```toml
[dev-dependencies]
criterion = "0.5"  # Only used for tests/benchmarks
```

---

## Documentation Tests

Tests in documentation comments:

```rust
/// Adds two numbers together.
///
/// # Examples
///
/// ```
/// let result = my_crate::add(2, 2);
/// assert_eq!(result, 4);
/// ```
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

### Running Doc Tests

```bash
cargo test --doc
```

### Doc Test Features

```rust
/// ```
/// # // Hidden lines start with #
/// # fn main() {
/// let x = 5;
/// assert_eq!(x, 5);
/// # }
/// ```

/// ```should_panic
/// // This test should panic
/// panic!("Oh no!");
/// ```

/// ```ignore
/// // This test is ignored
/// // (e.g., requires external setup)
/// ```

/// ```no_run
/// // Compiles but doesn't run
/// std::process::exit(0);
/// ```
```

---

## Test-Driven Development (TDD)

1. Write a failing test
2. Write minimal code to make test pass
3. Refactor while keeping tests green

### Example: Building a Rectangle Area Calculator

**Step 1: Write failing test**
```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_area() {
        let rect = Rectangle::new(5, 10);
        assert_eq!(rect.area(), 50);
    }
}
```

**Step 2: Make it compile and pass**
```rust
pub struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    pub fn new(width: u32, height: u32) -> Rectangle {
        Rectangle { width, height }
    }

    pub fn area(&self) -> u32 {
        self.width * self.height
    }
}
```

**Step 3: Add more tests and refactor**
```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_area() {
        let rect = Rectangle::new(5, 10);
        assert_eq!(rect.area(), 50);
    }

    #[test]
    fn test_can_hold() {
        let rect1 = Rectangle::new(8, 7);
        let rect2 = Rectangle::new(5, 1);
        assert!(rect1.can_hold(&rect2));
        assert!(!rect2.can_hold(&rect1));
    }
}

impl Rectangle {
    pub fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
}
```

---

## Mocking and Test Doubles

Rust doesn't have built-in mocking, but you can use traits:

```rust
pub trait MessageSender {
    fn send(&self, msg: &str);
}

pub struct RealSender;

impl MessageSender for RealSender {
    fn send(&self, msg: &str) {
        // Actually send message
        println!("Sending: {}", msg);
    }
}

pub fn notify_user<T: MessageSender>(sender: &T, msg: &str) {
    sender.send(msg);
}

#[cfg(test)]
mod tests {
    use super::*;

    struct MockSender {
        messages: std::cell::RefCell<Vec<String>>,
    }

    impl MockSender {
        fn new() -> MockSender {
            MockSender {
                messages: std::cell::RefCell::new(vec![]),
            }
        }

        fn sent_messages(&self) -> Vec<String> {
            self.messages.borrow().clone()
        }
    }

    impl MessageSender for MockSender {
        fn send(&self, msg: &str) {
            self.messages.borrow_mut().push(msg.to_string());
        }
    }

    #[test]
    fn test_notify() {
        let sender = MockSender::new();
        notify_user(&sender, "Hello");

        assert_eq!(sender.sent_messages(), vec!["Hello"]);
    }
}
```

---

## Testing Private Functions

```rust
pub fn add_two(a: i32) -> i32 {
    internal_adder(a, 2)
}

fn internal_adder(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn internal() {
        // Can test private functions in unit tests
        assert_eq!(4, internal_adder(2, 2));
    }
}
```

---

## Benchmarking

Benchmarking is unstable and requires nightly Rust:

**Using criterion (stable alternative):**

**Cargo.toml:**
```toml
[dev-dependencies]
criterion = "0.5"

[[bench]]
name = "my_benchmark"
harness = false
```

**benches/my_benchmark.rs:**
```rust
use criterion::{black_box, criterion_group, criterion_main, Criterion};

fn fibonacci(n: u64) -> u64 {
    match n {
        0 => 1,
        1 => 1,
        n => fibonacci(n - 1) + fibonacci(n - 2),
    }
}

fn criterion_benchmark(c: &mut Criterion) {
    c.bench_function("fib 20", |b| b.iter(|| fibonacci(black_box(20))));
}

criterion_group!(benches, criterion_benchmark);
criterion_main!(benches);
```

```bash
cargo bench
```

---

## Property-Based Testing

Use `proptest` or `quickcheck`:

**Cargo.toml:**
```toml
[dev-dependencies]
proptest = "1.0"
```

**Example:**
```rust
use proptest::prelude::*;

fn reverse<T: Clone>(xs: &[T]) -> Vec<T> {
    let mut rev = vec![];
    for x in xs.iter() {
        rev.insert(0, x.clone());
    }
    rev
}

proptest! {
    #[test]
    fn test_reverse_twice(ref v in prop::collection::vec(0..100i32, 0..100)) {
        assert_eq!(v, &reverse(&reverse(v)));
    }
}
```

---

## Code Coverage

Use `tarpaulin`:

```bash
cargo install cargo-tarpaulin

# Generate coverage report
cargo tarpaulin --out Html
```

---

## Best Practices

### 1. Name Tests Clearly

```rust
// ❌ Unclear
#[test]
fn test1() { /* ... */ }

// ✅ Clear
#[test]
fn user_creation_with_valid_email_succeeds() { /* ... */ }
```

### 2. Arrange-Act-Assert Pattern

```rust
#[test]
fn test_add() {
    // Arrange
    let a = 2;
    let b = 3;

    // Act
    let result = add(a, b);

    // Assert
    assert_eq!(result, 5);
}
```

### 3. One Assertion Per Test (When Possible)

```rust
// ❌ Multiple unrelated assertions
#[test]
fn test_user() {
    let user = User::new("Alice");
    assert_eq!(user.name(), "Alice");
    assert_eq!(user.age(), 0);
    assert!(user.is_active());
}

// ✅ Separate tests
#[test]
fn new_user_has_correct_name() {
    let user = User::new("Alice");
    assert_eq!(user.name(), "Alice");
}

#[test]
fn new_user_has_zero_age() {
    let user = User::new("Alice");
    assert_eq!(user.age(), 0);
}
```

### 4. Test Edge Cases

```rust
#[test]
fn test_divide_normal() {
    assert_eq!(divide(10, 2), 5);
}

#[test]
fn test_divide_by_one() {
    assert_eq!(divide(10, 1), 10);
}

#[test]
#[should_panic]
fn test_divide_by_zero() {
    divide(10, 0);
}
```

### 5. Use Test Fixtures for Setup

```rust
#[cfg(test)]
mod tests {
    use super::*;

    fn setup() -> Database {
        Database::new_in_memory()
    }

    #[test]
    fn test_insert() {
        let db = setup();
        // Test code...
    }
}
```

---

## Common Test Patterns

### Testing Errors

```rust
#[test]
fn test_invalid_input() {
    let result = parse_config("invalid");
    assert!(result.is_err());

    match result {
        Err(ConfigError::ParseError(_)) => (),
        _ => panic!("Expected ParseError"),
    }
}
```

### Testing Collections

```rust
#[test]
fn test_filter() {
    let numbers = vec![1, 2, 3, 4, 5, 6];
    let evens: Vec<_> = numbers.into_iter().filter(|&x| x % 2 == 0).collect();

    assert_eq!(evens, vec![2, 4, 6]);
}
```

### Testing Async Code (with tokio)

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn test_async_function() {
        let result = async_function().await;
        assert_eq!(result, expected_value);
    }
}
```

---

## Real-World Example: Testing a Web API Client

```rust
pub struct ApiClient {
    base_url: String,
}

impl ApiClient {
    pub fn new(base_url: String) -> Self {
        ApiClient { base_url }
    }

    pub fn get_user(&self, id: u32) -> Result<User, Error> {
        // HTTP request implementation
        todo!()
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_client_creation() {
        let client = ApiClient::new("https://api.example.com".to_string());
        assert_eq!(client.base_url, "https://api.example.com");
    }

    // Integration test with mock server would go in tests/ directory
}
```

---

## Next Steps

1. **09-advanced/** - Explore advanced Rust topics
2. Practice with exercises in **exercises/08-testing/**
3. Write tests for your existing code
4. Read about [testing](https://doc.rust-lang.org/book/ch11-00-testing.html) in the Rust Book

Key takeaways:
- Unit tests go in same file with `#[cfg(test)]`
- Integration tests go in `tests/` directory
- Use `assert!`, `assert_eq!`, `assert_ne!`
- Test panics with `#[should_panic]`
- Documentation tests verify examples
- Run tests with `cargo test`
