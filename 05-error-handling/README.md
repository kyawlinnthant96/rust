# Error Handling in Rust

Rust's approach to error handling using Result<T, E>, Option<T>, and panic!.

## Error Handling Philosophy

Rust groups errors into two categories:
- **Recoverable errors**: Use `Result<T, E>` (file not found, network timeout)
- **Unrecoverable errors**: Use `panic!` (bugs, invariants violated)

**No exceptions!** Rust doesn't have exceptions like Java, Python, or C++.

---

## Unrecoverable Errors with panic!

### Explicit panic

```rust
fn main() {
    panic!("crash and burn");
}
```

### Implicit panic (out of bounds access)

```rust
fn main() {
    let v = vec![1, 2, 3];
    v[99];  // PANIC: index out of bounds
}
```

### Panic Backtrace

```bash
# Run with backtrace
RUST_BACKTRACE=1 cargo run

# Full backtrace
RUST_BACKTRACE=full cargo run
```

### When to panic

```rust
// Use panic! for bugs or impossible states
fn divide(a: i32, b: i32) -> i32 {
    if b == 0 {
        panic!("Attempted to divide by zero!");
    }
    a / b
}

// Better: Use Result for recoverable errors
fn divide_safe(a: i32, b: i32) -> Result<i32, String> {
    if b == 0 {
        Err(String::from("Division by zero"))
    } else {
        Ok(a / b)
    }
}
```

---

## Recoverable Errors with Result<T, E>

```rust
enum Result<T, E> {
    Ok(T),   // Success value
    Err(E),  // Error value
}
```

### Basic Result Usage

```rust
use std::fs::File;

fn main() {
    let f = File::open("hello.txt");

    let f = match f {
        Ok(file) => file,
        Err(error) => {
            panic!("Problem opening the file: {:?}", error);
        }
    };
}
```

### Matching on Different Errors

```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    let f = File::open("hello.txt");

    let f = match f {
        Ok(file) => file,
        Err(error) => match error.kind() {
            ErrorKind::NotFound => match File::create("hello.txt") {
                Ok(fc) => fc,
                Err(e) => panic!("Problem creating file: {:?}", e),
            },
            other_error => {
                panic!("Problem opening file: {:?}", other_error);
            }
        },
    };
}
```

### Cleaner Alternative with Closures

```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    let f = File::open("hello.txt").unwrap_or_else(|error| {
        if error.kind() == ErrorKind::NotFound {
            File::create("hello.txt").unwrap_or_else(|error| {
                panic!("Problem creating file: {:?}", error);
            })
        } else {
            panic!("Problem opening file: {:?}", error);
        }
    });
}
```

---

## Shortcuts for Panic on Error

### unwrap()

Panics with generic message if Result is Err:

```rust
use std::fs::File;

fn main() {
    let f = File::open("hello.txt").unwrap();
    // If error: "called `Result::unwrap()` on an `Err` value"
}
```

### expect()

Like unwrap() but with custom panic message:

```rust
use std::fs::File;

fn main() {
    let f = File::open("hello.txt")
        .expect("Failed to open hello.txt");
    // If error: "Failed to open hello.txt: ..."
}
```

**Use expect() in production code for better error messages!**

---

## Propagating Errors

### Manual Propagation

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let f = File::open("hello.txt");

    let mut f = match f {
        Ok(file) => file,
        Err(e) => return Err(e),  // Return error to caller
    };

    let mut s = String::new();

    match f.read_to_string(&mut s) {
        Ok(_) => Ok(s),
        Err(e) => Err(e),  // Return error to caller
    }
}
```

### The ? Operator

Shortcut for propagating errors:

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let mut f = File::open("hello.txt")?;  // If Err, return early
    let mut s = String::new();
    f.read_to_string(&mut s)?;  // If Err, return early
    Ok(s)
}
```

### Chaining with ?

```rust
fn read_username_from_file() -> Result<String, io::Error> {
    let mut s = String::new();
    File::open("hello.txt")?.read_to_string(&mut s)?;
    Ok(s)
}
```

### Even Shorter

```rust
use std::fs;
use std::io;

fn read_username_from_file() -> Result<String, io::Error> {
    fs::read_to_string("hello.txt")
}
```

### ? Operator Rules

```rust
// ✅ Works: Function returns Result
fn example() -> Result<(), std::io::Error> {
    let f = File::open("hello.txt")?;
    Ok(())
}

// ❌ ERROR: main() doesn't return Result
fn main() {
    let f = File::open("hello.txt")?;  // ERROR!
}

// ✅ Works: main() can return Result
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let f = File::open("hello.txt")?;
    Ok(())
}
```

### Converting Error Types with ?

The ? operator automatically converts error types:

```rust
use std::error::Error;
use std::fs::File;

fn example() -> Result<(), Box<dyn Error>> {
    let f = File::open("hello.txt")?;  // io::Error converted to Box<dyn Error>
    Ok(())
}
```

---

## Using ? with Option

```rust
fn last_char_of_first_line(text: &str) -> Option<char> {
    text.lines().next()?.chars().last()
}

fn main() {
    let result = last_char_of_first_line("Hello\nWorld");
    println!("{:?}", result);  // Some('o')

    let result = last_char_of_first_line("");
    println!("{:?}", result);  // None
}
```

**Note:** Can't mix Result and Option with ? without conversion!

---

## Creating Custom Error Types

### Simple String Errors

```rust
fn validate_age(age: i32) -> Result<i32, String> {
    if age < 0 {
        Err(String::from("Age cannot be negative"))
    } else if age > 150 {
        Err(String::from("Age seems unrealistic"))
    } else {
        Ok(age)
    }
}
```

### Custom Error Enum

```rust
#[derive(Debug)]
enum MathError {
    DivisionByZero,
    NegativeSquareRoot,
}

fn divide(a: f64, b: f64) -> Result<f64, MathError> {
    if b == 0.0 {
        Err(MathError::DivisionByZero)
    } else {
        Ok(a / b)
    }
}

fn sqrt(x: f64) -> Result<f64, MathError> {
    if x < 0.0 {
        Err(MathError::NegativeSquareRoot)
    } else {
        Ok(x.sqrt())
    }
}

fn main() {
    match divide(10.0, 0.0) {
        Ok(result) => println!("Result: {}", result),
        Err(e) => println!("Error: {:?}", e),
    }
}
```

### Implementing std::error::Error

```rust
use std::fmt;
use std::error::Error;

#[derive(Debug)]
enum MathError {
    DivisionByZero,
    NegativeSquareRoot,
}

impl fmt::Display for MathError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            MathError::DivisionByZero => write!(f, "Division by zero"),
            MathError::NegativeSquareRoot => write!(f, "Negative square root"),
        }
    }
}

impl Error for MathError {}

fn divide(a: f64, b: f64) -> Result<f64, MathError> {
    if b == 0.0 {
        Err(MathError::DivisionByZero)
    } else {
        Ok(a / b)
    }
}
```

---

## Result Helper Methods

```rust
fn main() {
    let x: Result<i32, &str> = Ok(2);
    let y: Result<i32, &str> = Err("error");

    // is_ok() / is_err()
    println!("{}", x.is_ok());  // true
    println!("{}", y.is_err());  // true

    // unwrap_or() - provide default value
    println!("{}", x.unwrap_or(0));  // 2
    println!("{}", y.unwrap_or(0));  // 0

    // unwrap_or_else() - compute default with closure
    println!("{}", y.unwrap_or_else(|_| 42));  // 42

    // map() - transform Ok value
    let x: Result<i32, &str> = Ok(2);
    let y = x.map(|v| v * 2);
    println!("{:?}", y);  // Ok(4)

    // map_err() - transform Err value
    let x: Result<i32, &str> = Err("error");
    let y = x.map_err(|e| e.to_uppercase());
    println!("{:?}", y);  // Err("ERROR")

    // and_then() - chain operations
    let x: Result<i32, &str> = Ok(2);
    let y = x.and_then(|v| Ok(v * 2));
    println!("{:?}", y);  // Ok(4)

    // or() - provide alternative Result
    let x: Result<i32, &str> = Err("error");
    let y: Result<i32, &str> = Ok(100);
    println!("{:?}", x.or(y));  // Ok(100)
}
```

---

## Option<T> Review

### Common Methods

```rust
fn main() {
    let x = Some(5);
    let y: Option<i32> = None;

    // is_some() / is_none()
    println!("{}", x.is_some());  // true
    println!("{}", y.is_none());   // true

    // unwrap_or()
    println!("{}", x.unwrap_or(0));  // 5
    println!("{}", y.unwrap_or(0));  // 0

    // unwrap_or_default()
    println!("{}", y.unwrap_or_default());  // 0 (default for i32)

    // map()
    let doubled = x.map(|v| v * 2);
    println!("{:?}", doubled);  // Some(10)

    // and_then()
    let squared_then_doubled = x
        .and_then(|v| Some(v * v))
        .map(|v| v * 2);
    println!("{:?}", squared_then_doubled);  // Some(50)

    // filter()
    let x = Some(5);
    let y = x.filter(|&v| v > 10);
    println!("{:?}", y);  // None

    // ok_or() - convert to Result
    let x = Some(5);
    let result: Result<i32, &str> = x.ok_or("no value");
    println!("{:?}", result);  // Ok(5)
}
```

---

## Real-World Example: Configuration Parser

```rust
use std::fs;
use std::io;

#[derive(Debug)]
enum ConfigError {
    IoError(io::Error),
    ParseError(String),
}

impl From<io::Error> for ConfigError {
    fn from(error: io::Error) -> Self {
        ConfigError::IoError(error)
    }
}

struct Config {
    host: String,
    port: u16,
}

fn parse_config(content: &str) -> Result<Config, ConfigError> {
    let mut host = None;
    let mut port = None;

    for line in content.lines() {
        let parts: Vec<&str> = line.split('=').collect();
        if parts.len() != 2 {
            continue;
        }

        match parts[0].trim() {
            "host" => host = Some(parts[1].trim().to_string()),
            "port" => {
                port = parts[1].trim().parse().ok();
            }
            _ => {}
        }
    }

    let host = host.ok_or_else(|| {
        ConfigError::ParseError("Missing 'host' field".to_string())
    })?;

    let port = port.ok_or_else(|| {
        ConfigError::ParseError("Missing or invalid 'port' field".to_string())
    })?;

    Ok(Config { host, port })
}

fn load_config(path: &str) -> Result<Config, ConfigError> {
    let content = fs::read_to_string(path)?;  // io::Error auto-converted
    parse_config(&content)
}

fn main() -> Result<(), ConfigError> {
    let config = load_config("config.txt")?;
    println!("Host: {}, Port: {}", config.host, config.port);
    Ok(())
}
```

---

## Error Handling Best Practices

### 1. Use Result for Recoverable Errors

```rust
// ❌ Don't panic for expected errors
fn read_config(path: &str) -> Config {
    let content = fs::read_to_string(path)
        .expect("Config file must exist");  // BAD!
    parse_config(&content)
}

// ✅ Return Result
fn read_config(path: &str) -> Result<Config, ConfigError> {
    let content = fs::read_to_string(path)?;
    parse_config(&content)
}
```

### 2. Use expect() for Documenting Why Panic is OK

```rust
// ❌ Generic unwrap
let home_dir = home_dir().unwrap();

// ✅ Document assumption
let home_dir = home_dir()
    .expect("OS must provide home directory");
```

### 3. Propagate Errors with ?

```rust
// ❌ Verbose match
fn example() -> Result<(), Error> {
    let data = match get_data() {
        Ok(d) => d,
        Err(e) => return Err(e),
    };
    Ok(())
}

// ✅ Use ?
fn example() -> Result<(), Error> {
    let data = get_data()?;
    Ok(())
}
```

### 4. Create Meaningful Error Types

```rust
// ❌ String errors lose information
fn validate(input: &str) -> Result<(), String> {
    Err("validation failed".to_string())
}

// ✅ Enum with specific variants
enum ValidationError {
    TooShort,
    TooLong,
    InvalidCharacters,
}

fn validate(input: &str) -> Result<(), ValidationError> {
    if input.len() < 3 {
        Err(ValidationError::TooShort)
    } else {
        Ok(())
    }
}
```

### 5. Use Box<dyn Error> for Generic Errors

```rust
use std::error::Error;

fn example() -> Result<(), Box<dyn Error>> {
    let data = fs::read_to_string("file.txt")?;
    let num: i32 = data.trim().parse()?;
    Ok(())
}
```

---

## When to Use Each Approach

| Situation | Use |
|-----------|-----|
| Library function | `Result<T, E>` with specific error type |
| Application (main) | `Result<(), Box<dyn Error>>` |
| Prototype/example | `unwrap()` or `expect()` |
| Impossible situation | `panic!()` or `unreachable!()` |
| Optional value | `Option<T>` |
| Validation | `Result<T, ValidationError>` |

---

## Testing Error Cases

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_divide_by_zero() {
        let result = divide(10.0, 0.0);
        assert!(result.is_err());
        assert_eq!(result.unwrap_err(), MathError::DivisionByZero);
    }

    #[test]
    #[should_panic(expected = "Division by zero")]
    fn test_panic_on_zero() {
        divide_panicking(10, 0);
    }
}
```

---

## Common Patterns

### Early Return Pattern

```rust
fn process_data(data: &[u8]) -> Result<(), Error> {
    if data.is_empty() {
        return Err(Error::EmptyData);
    }

    let header = parse_header(data)?;
    let body = parse_body(&data[header.size..])?;

    Ok(())
}
```

### Default on Error

```rust
fn get_config() -> Config {
    load_config("config.txt")
        .unwrap_or_else(|_| Config::default())
}
```

### Logging Errors

```rust
fn example() -> Result<(), Error> {
    let data = load_data().map_err(|e| {
        eprintln!("Failed to load data: {}", e);
        e
    })?;
    Ok(())
}
```

---

## Next Steps

1. **06-modules-crates/** - Organize code into modules and packages
2. Practice with exercises in **exercises/05-error-handling/**
3. Read about [error handling](https://doc.rust-lang.org/book/ch09-00-error-handling.html) in the Rust Book
4. Explore error handling libraries (anyhow, thiserror)

Key takeaways:
- Use Result<T, E> for recoverable errors
- Use panic! only for unrecoverable errors or bugs
- The ? operator simplifies error propagation
- Create meaningful custom error types
- expect() is better than unwrap() in production
