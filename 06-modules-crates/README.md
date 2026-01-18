# Modules, Packages, and Crates

Organizing Rust code using modules, packages, crates, and the module system.

## Terminology

- **Crate**: Compilation unit (binary or library)
- **Package**: One or more crates with a Cargo.toml
- **Module**: Organize code within a crate
- **Path**: Way to name items (structs, functions, modules)

---

## Packages and Crates

### Package Structure

```
my_package/
├── Cargo.toml          # Package manifest
├── src/
│   ├── main.rs         # Binary crate root
│   ├── lib.rs          # Library crate root
│   └── bin/
│       └── tool.rs     # Additional binary
└── tests/              # Integration tests
    └── integration_test.rs
```

### Crate Types

**Binary crate**: Executable program (has `main` function)
**Library crate**: Reusable code (no `main` function)

```bash
# Create binary package
cargo new my_app

# Create library package
cargo new --lib my_lib
```

---

## Modules

Modules organize code within a crate.

### Defining Modules

**src/lib.rs:**
```rust
mod front_of_house {
    mod hosting {
        fn add_to_waitlist() {}
        fn seat_at_table() {}
    }

    mod serving {
        fn take_order() {}
        fn serve_order() {}
        fn take_payment() {}
    }
}
```

### Module Tree

```
crate
 └── front_of_house
     ├── hosting
     │   ├── add_to_waitlist
     │   └── seat_at_table
     └── serving
         ├── take_order
         ├── serve_order
         └── take_payment
```

---

## Paths

### Absolute vs Relative Paths

```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

pub fn eat_at_restaurant() {
    // Absolute path
    crate::front_of_house::hosting::add_to_waitlist();

    // Relative path
    front_of_house::hosting::add_to_waitlist();
}
```

### The pub Keyword

Items are **private by default**.

```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}  // Public function
        fn private_function() {}      // Private function
    }

    mod serving {  // Private module
        fn take_order() {}
    }
}
```

---

## super Keyword

Access parent module:

```rust
fn serve_order() {}

mod back_of_house {
    fn cook_order() {}

    fn fix_incorrect_order() {
        cook_order();           // Same module
        super::serve_order();   // Parent module
    }
}
```

---

## Structs and Enums with pub

### Public Structs

```rust
mod back_of_house {
    pub struct Breakfast {
        pub toast: String,      // Public field
        seasonal_fruit: String, // Private field
    }

    impl Breakfast {
        pub fn summer(toast: &str) -> Breakfast {
            Breakfast {
                toast: String::from(toast),
                seasonal_fruit: String::from("peaches"),
            }
        }
    }
}

pub fn eat_at_restaurant() {
    let mut meal = back_of_house::Breakfast::summer("Rye");
    meal.toast = String::from("Wheat");  // ✅ Public field
    // meal.seasonal_fruit = String::from("blueberries");  // ❌ Private field
}
```

### Public Enums

Enum variants are public if enum is public:

```rust
mod back_of_house {
    pub enum Appetizer {
        Soup,    // Automatically public
        Salad,   // Automatically public
    }
}

pub fn eat_at_restaurant() {
    let order1 = back_of_house::Appetizer::Soup;
    let order2 = back_of_house::Appetizer::Salad;
}
```

---

## use Keyword

Bring items into scope:

```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();  // Shorter path
}
```

### Idiomatic use

```rust
// ✅ Idiomatic: Bring parent module into scope
use std::collections::HashMap;

fn main() {
    let mut map = HashMap::new();  // Clear it's from HashMap
}

// ❌ Less clear: Bring function directly
use std::collections::HashMap::new;

fn main() {
    let mut map = new();  // Where is 'new' from?
}
```

### Aliasing with as

```rust
use std::fmt::Result;
use std::io::Result as IoResult;

fn function1() -> Result { /* ... */ }
fn function2() -> IoResult<()> { /* ... */ }
```

### Re-exporting with pub use

```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

pub use crate::front_of_house::hosting;  // Re-export

// External code can now use:
// my_crate::hosting::add_to_waitlist();
```

---

## Nested Paths

```rust
// ❌ Verbose
use std::cmp::Ordering;
use std::io;

// ✅ Concise
use std::{cmp::Ordering, io};

// Nested with self
use std::io::{self, Write};
// Same as:
use std::io;
use std::io::Write;
```

### Glob Operator

```rust
use std::collections::*;  // Brings all public items
```

**Use sparingly** - makes it unclear what's in scope.

---

## Separating Modules into Files

### Single File per Module

**src/lib.rs:**
```rust
mod front_of_house;  // Tells Rust to load from src/front_of_house.rs

pub use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
}
```

**src/front_of_house.rs:**
```rust
pub mod hosting {
    pub fn add_to_waitlist() {}
}
```

### Module in Directory

**src/lib.rs:**
```rust
mod front_of_house;  // Loads from src/front_of_house/mod.rs or src/front_of_house.rs
```

**Old style - src/front_of_house/mod.rs:**
```rust
pub mod hosting;  // Loads from src/front_of_house/hosting.rs
```

**New style (Rust 2018+) - src/front_of_house.rs:**
```rust
pub mod hosting;  // Loads from src/front_of_house/hosting.rs
```

**src/front_of_house/hosting.rs:**
```rust
pub fn add_to_waitlist() {}
pub fn seat_at_table() {}
```

---

## Complete Module Example

```
restaurant/
├── Cargo.toml
└── src/
    ├── lib.rs
    ├── front_of_house.rs
    ├── front_of_house/
    │   ├── hosting.rs
    │   └── serving.rs
    └── back_of_house.rs
```

**src/lib.rs:**
```rust
mod front_of_house;
mod back_of_house;

pub use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
    back_of_house::cook_order();
}
```

**src/front_of_house.rs:**
```rust
pub mod hosting;
pub mod serving;
```

**src/front_of_house/hosting.rs:**
```rust
pub fn add_to_waitlist() {
    println!("Adding to waitlist");
}
```

**src/back_of_house.rs:**
```rust
pub fn cook_order() {
    println!("Cooking order");
}
```

---

## External Packages

### Adding Dependencies

**Cargo.toml:**
```toml
[dependencies]
rand = "0.8.5"
serde = { version = "1.0", features = ["derive"] }
```

### Using External Crates

```rust
use rand::Rng;

fn main() {
    let secret_number = rand::thread_rng().gen_range(1..=100);
    println!("Secret: {}", secret_number);
}
```

---

## Standard Library

The `std` library is available to all crates:

```rust
use std::collections::HashMap;
use std::io::prelude::*;
use std::fs::File;
```

---

## Workspaces

For multi-crate projects:

**Cargo.toml (workspace root):**
```toml
[workspace]
members = [
    "adder",
    "add_one",
]
```

```
workspace/
├── Cargo.toml
├── Cargo.lock
├── target/
├── adder/
│   ├── Cargo.toml
│   └── src/
│       └── main.rs
└── add_one/
    ├── Cargo.toml
    └── src/
        └── lib.rs
```

**adder/Cargo.toml:**
```toml
[dependencies]
add_one = { path = "../add_one" }
```

**adder/src/main.rs:**
```rust
use add_one;

fn main() {
    let num = 10;
    println!("{} + 1 = {}", num, add_one::add_one(num));
}
```

**add_one/src/lib.rs:**
```rust
pub fn add_one(x: i32) -> i32 {
    x + 1
}
```

```bash
# Build entire workspace
cargo build

# Run specific binary
cargo run -p adder

# Test entire workspace
cargo test
```

---

## Module Privacy Rules

1. **Parent modules can't access private items in child modules**
2. **Child modules CAN access items in parent modules**
3. **Siblings can access each other's public items**

```rust
mod outer {
    fn outer_function() {}

    mod inner {
        fn inner_function() {
            super::outer_function();  // ✅ Can access parent
        }
    }

    fn another_function() {
        inner::inner_function();  // ❌ Cannot access private
    }
}
```

---

## Prelude Pattern

Common pattern for libraries:

**src/lib.rs:**
```rust
pub mod utils;
pub mod types;

pub mod prelude {
    pub use crate::utils::*;
    pub use crate::types::*;
}
```

**Usage:**
```rust
use my_library::prelude::*;
```

---

## Real-World Example: Web Server

```
web_server/
├── Cargo.toml
└── src/
    ├── main.rs
    ├── lib.rs
    ├── config.rs
    ├── router/
    │   ├── mod.rs
    │   └── routes.rs
    ├── handlers/
    │   ├── mod.rs
    │   ├── home.rs
    │   └── api.rs
    └── middleware/
        ├── mod.rs
        └── auth.rs
```

**src/lib.rs:**
```rust
pub mod config;
pub mod router;
pub mod handlers;
pub mod middleware;

pub use config::Config;
pub use router::Router;
```

**src/main.rs:**
```rust
use web_server::{Config, Router};

fn main() {
    let config = Config::from_env();
    let router = Router::new();
    // ...
}
```

---

## Best Practices

### 1. Keep Modules Focused

```rust
// ❌ Too many responsibilities
mod utils {
    fn http_request() {}
    fn database_query() {}
    fn file_operations() {}
}

// ✅ Separate concerns
mod http;
mod database;
mod fs;
```

### 2. Use pub use for Public API

```rust
// Internal organization
mod internal {
    pub mod deeply {
        pub mod nested {
            pub fn function() {}
        }
    }
}

// Clean public API
pub use internal::deeply::nested::function;
```

### 3. Group Related use Statements

```rust
// External crates
use serde::{Deserialize, Serialize};
use tokio::net::TcpListener;

// Standard library
use std::collections::HashMap;
use std::fs;

// Current crate
use crate::config::Config;
use crate::handlers::handle_request;
```

---

## Testing with Modules

```rust
// src/lib.rs
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg(test)]
mod tests {
    use super::*;  // Import from parent module

    #[test]
    fn test_add() {
        assert_eq!(add(2, 2), 4);
    }
}
```

---

## Documentation

```rust
/// Restaurant management system
///
/// # Examples
///
/// ```
/// use restaurant::hosting;
/// hosting::add_to_waitlist();
/// ```
pub mod hosting {
    /// Adds a party to the waitlist
    pub fn add_to_waitlist() {}
}
```

Generate docs:
```bash
cargo doc --open
```

---

## Next Steps

1. **07-traits-generics/** - Learn traits and generic programming
2. Practice with exercises in **exercises/06-modules-crates/**
3. Create a multi-file project
4. Read about [modules](https://doc.rust-lang.org/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html) in the Rust Book

Key takeaways:
- Modules organize code within a crate
- Use `pub` to make items public
- `use` brings items into scope
- Separate modules into files for better organization
- Workspaces manage multi-crate projects
