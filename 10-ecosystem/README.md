# Ecosystem & Practical Crates

This module covers the "standard" non-standard libraries that you will encounter in almost every production Rust project.

## 1. Serialization with Serde

`serde` (Serializer/Deserializer) is the de-facto standard for data serialization in Rust.

**Cargo.toml:**
```toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

**Example:**
```rust
use serde::{Serialize, Deserialize};

#[derive(Serialize, Deserialize, Debug)]
struct User {
    id: u32,
    username: String,
    // Use serde attributes to customize behavior
    #[serde(rename = "email_address")]
    email: String,
}

fn main() -> serde_json::Result<()> {
    let user = User {
        id: 1,
        username: "ferris".to_string(),
        email: "ferris@rust-lang.org".to_string(),
    };

    // Serialize to JSON string
    let json = serde_json::to_string(&user)?;
    println!("JSON: {}", json);

    // Deserialize from JSON string
    let parsed: User = serde_json::from_str(&json)?;
    println!("Parsed: {:?}", parsed);

    Ok(())
}
```

## 2. Error Handling with `thiserror` & `anyhow`

- **`thiserror`**: For libraries. define custom error enums easily.
- **`anyhow`**: For applications. Easy ad-hoc error handling.

**Cargo.toml:**
```toml
[dependencies]
thiserror = "1.0"
anyhow = "1.0"
```

**Library Code (thiserror):**
```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum DataError {
    #[error("data store disconnected")]
    Disconnect(#[from] std::io::Error),
    #[error("the data for key `{0}` is not available")]
    Redaction(String),
    #[error("invalid header (expected {expected:?}, found {found:?})")]
    InvalidHeader {
        expected: String,
        found: String,
    },
}
```

**Application Code (anyhow):**
```rust
use anyhow::{Context, Result};

fn main() -> Result<()> {
    let content = std::fs::read_to_string("config.json")
        .context("Failed to read configuration file")?;

    println!("Config: {}", content);
    Ok(())
}
```

## 3. Command Line Interfaces with `clap`

Build robust CLI tools with argument parsing.

**Cargo.toml:**
```toml
[dependencies]
clap = { version = "4.0", features = ["derive"] }
```

**Example:**
```rust
use clap::Parser;

/// Simple program to greet a person
#[derive(Parser, Debug)]
#[command(author, version, about, long_about = None)]
struct Args {
    /// Name of the person to greet
    #[arg(short, long)]
    name: String,

    /// Number of times to greet
    #[arg(short, long, default_value_t = 1)]
    count: u8,
}

fn main() {
    let args = Args::parse();

    for _ in 0..args.count {
        println!("Hello {}!", args.name);
    }
}
```

## 4. Logging & Tracing

`log` is the abstract facade, but `tracing` is the modern standard for async-aware diagnostics.

**Cargo.toml:**
```toml
[dependencies]
tracing = "0.1"
tracing-subscriber = "0.3"
```

**Example:**
```rust
use tracing::{info, warn, instrument};

#[instrument]
fn complex_calculation(x: i32) {
    info!("Starting calculation for {}", x);
    if x > 100 {
        warn!("Large number detected!");
    }
}

fn main() {
    // Install global collector configured based on RUST_LOG env var.
    tracing_subscriber::fmt::init();

    info!("App starting");
    complex_calculation(150);
}
```

## 5. Async Runtime with `tokio`

While covered in Advanced, `tokio` effectively is the standard runtime.

Key features:
- **fs**: Async file system operations.
- **net**: TCP/UDP/Unix sockets.
- **sync**: Async synchronization primitives (Mutex, RwLock, Notify).
- **task**: Green thread spawning.

## Recommended Exercise

Create a CLI tool called `weather-cli` that:
1. Uses `clap` to take a city name as an argument.
2. Uses `reqwest` to call an open weather API.
3. Defines response structs using `serde`.
4. Uses `anyhow` for error handling.
5. Prints the weather using `tracing` or `println!`.
