# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

Rust Programming Language Training Repository for developers who want to master systems programming, structured based on [rust-lang.org/learn](https://www.rust-lang.org/learn) and [doc.rust-lang.org/book](https://doc.rust-lang.org/book/).

## Quick Start - Rust Setup

### Install Rust (All Platforms)

```bash
# Install rustup (Rust installer and version manager)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Verify installation
rustc --version
cargo --version

# Update Rust
rustup update
```

### Your First Rust Program

```bash
# Create new project
cargo new hello_rust
cd hello_rust

# Run the project
cargo run

# Build for release
cargo build --release
```

See `00-setup-installation/README.md` for detailed setup instructions.

## Learning Path (Follow in Order)

```
00-setup-installation/  → Set up Rust toolchain & IDE (START HERE)
01-basics/              → Variables, data types, functions, control flow
02-ownership/           → Ownership, borrowing, references, lifetimes
03-structs-enums/       → Structs, enums, pattern matching, methods
04-collections/         → Vectors, strings, hash maps, iterators
05-error-handling/      → Result<T,E>, Option<T>, panic!, custom errors
06-modules-crates/      → Modules, packages, crates, workspaces
07-traits-generics/     → Traits, generics, trait bounds, associated types
08-testing/             → Unit tests, integration tests, doc tests
09-advanced/            → Concurrency, async/await, unsafe, macros
exercises/              → Hands-on practice for each section
```

## Running Examples

```bash
# Run a single file
rustc main.rs && ./main

# Create and run a project
cargo new project_name
cd project_name
cargo run

# Run with optimizations
cargo run --release

# Check code without building
cargo check

# Format code
cargo fmt

# Run linter
cargo clippy

# Run tests
cargo test

# Build documentation
cargo doc --open
```

## Essential Cargo Commands

```bash
cargo new <name>           # Create new binary project
cargo new --lib <name>     # Create new library project
cargo build                # Compile the project
cargo build --release      # Compile with optimizations
cargo run                  # Build and run
cargo test                 # Run tests
cargo check                # Check code (faster than build)
cargo fmt                  # Format code
cargo clippy               # Run linter
cargo doc --open           # Generate and open documentation
cargo clean                # Remove target directory
cargo update               # Update dependencies
```

## Recommended Learning Resources

- [The Rust Programming Language Book](https://doc.rust-lang.org/book/)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [Rustlings - Interactive Exercises](https://github.com/rust-lang/rustlings)
- [Rust Standard Library Documentation](https://doc.rust-lang.org/std/)

## Why Rust?

- **Memory Safety**: No null pointers, no data races, no buffer overflows
- **Performance**: Zero-cost abstractions, as fast as C/C++
- **Concurrency**: Fearless concurrency with compile-time guarantees
- **Modern Tooling**: Cargo package manager, rustfmt, clippy
- **Growing Ecosystem**: Used by Mozilla, Microsoft, AWS, Google, Discord

## Common Use Cases

- Systems programming
- Web servers and APIs
- Command-line tools
- Embedded systems
- Game engines
- Blockchain and cryptocurrency
- WebAssembly
- Operating systems

## Next Steps

Once Rust is installed:

1. Navigate to `00-setup-installation/` and set up your environment
2. Work through `01-basics/` to learn fundamental concepts
3. Practice with exercises in `exercises/` directory
4. Progress through all sections in order
5. Build real projects to solidify your knowledge

Happy coding with Rust!
