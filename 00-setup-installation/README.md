# Rust Setup and Installation

Complete guide to installing and configuring Rust development environment.

## Installing Rust

Rust uses `rustup` as its official installer and version manager.

### All Platforms (Recommended)

```bash
# Install rustup (Rust toolchain installer)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Follow the on-screen prompts (usually just press Enter)
# Default installation: ~/.cargo/bin will be added to PATH
```

### Verify Installation

```bash
# Check Rust compiler version
rustc --version

# Check Cargo (package manager) version
cargo --version

# Check rustup version
rustup --version
```

Expected output:
```
rustc 1.75.0 (or newer)
cargo 1.75.0 (or newer)
rustup 1.26.0 (or newer)
```

### Platform-Specific Notes

#### macOS
```bash
# Prerequisites (if needed)
xcode-select --install

# Install rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Restart terminal or reload PATH
source $HOME/.cargo/env
```

#### Linux (Ubuntu/Debian)
```bash
# Install prerequisites
sudo apt update
sudo apt install -y build-essential curl

# Install rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Reload PATH
source $HOME/.cargo/env
```

#### Linux (RHEL/CentOS/Fedora)
```bash
# Install prerequisites
sudo dnf groupinstall "Development Tools"
sudo dnf install curl

# Install rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Reload PATH
source $HOME/.cargo/env
```

#### Windows
1. Download rustup-init.exe from https://rustup.rs/
2. Run the installer
3. Follow on-screen instructions
4. Install Visual Studio C++ Build Tools if prompted

---

## Essential Rust Tools

### Rustup Commands

Rustup manages your Rust toolchain installations.

```bash
# Update Rust to latest stable version
rustup update

# Show installed toolchains
rustup show

# Install nightly toolchain
rustup install nightly

# Set default toolchain
rustup default stable

# Use specific toolchain for current shell
rustup override set nightly

# Add compilation target
rustup target add x86_64-unknown-linux-musl

# Show available targets
rustup target list

# Install Rust documentation
rustup component add rust-docs

# Uninstall Rust completely
rustup self uninstall
```

#### Command Breakdown: `rustup`
| Command | Purpose |
|---------|---------|
| `rustup update` | Update Rust to latest stable |
| `rustup install <toolchain>` | Install specific toolchain (stable/beta/nightly) |
| `rustup default <toolchain>` | Set default toolchain |
| `rustup override set <toolchain>` | Use specific toolchain for current directory |
| `rustup show` | Show active and installed toolchains |
| `rustup target add <target>` | Add cross-compilation target |
| `rustup component add <component>` | Add component (rust-docs, clippy, etc.) |
| `rustup toolchain list` | List installed toolchains |
| `rustup self update` | Update rustup itself |

### Cargo - The Rust Package Manager

Cargo is Rust's build system and package manager.

```bash
# Create new binary project
cargo new my_project
cd my_project

# Create new library project
cargo new --lib my_library

# Build project (debug mode)
cargo build

# Build project (release mode - optimized)
cargo build --release

# Build and run
cargo run

# Run with arguments
cargo run -- arg1 arg2

# Check code without building (fast)
cargo check

# Run tests
cargo test

# Run a specific test
cargo test test_name

# Generate and open documentation
cargo doc --open

# Format code
cargo fmt

# Run linter (requires clippy)
cargo clippy

# Clean build artifacts
cargo clean

# Update dependencies
cargo update

# Install a binary crate
cargo install <crate_name>

# Show dependency tree
cargo tree
```

#### Command Breakdown: `cargo`
| Command | Purpose | Common Flags |
|---------|---------|--------------|
| `cargo new <name>` | Create new project | `--lib` (library), `--vcs none` (no git) |
| `cargo build` | Compile project | `--release` (optimized), `--target <triple>` |
| `cargo run` | Build and run | `--release`, `-- <args>` (pass args to program) |
| `cargo check` | Check without building | `--all-features`, `--no-default-features` |
| `cargo test` | Run tests | `--test <name>`, `-- --nocapture` |
| `cargo doc` | Generate documentation | `--open`, `--no-deps` |
| `cargo clean` | Remove target directory | |
| `cargo update` | Update dependencies | `--package <name>` |
| `cargo install` | Install binary crate | `--force` (overwrite), `--path .` |
| `cargo tree` | Show dependency tree | `-i <package>` (reverse dependencies) |
| `cargo fmt` | Format code | `--check` (check only) |
| `cargo clippy` | Run linter | `-- -W clippy::pedantic` |

---

## Additional Tools

### Clippy - Rust Linter

```bash
# Install clippy
rustup component add clippy

# Run clippy on your project
cargo clippy

# Clippy with pedantic warnings
cargo clippy -- -W clippy::pedantic

# Treat warnings as errors
cargo clippy -- -D warnings
```

### Rustfmt - Code Formatter

```bash
# Install rustfmt
rustup component add rustfmt

# Format code
cargo fmt

# Check if code is formatted (CI mode)
cargo fmt -- --check
```

### Rust Analyzer - Language Server

Provides IDE features like autocomplete, go-to-definition, etc.

Installation varies by editor (see IDE Setup section below).

---

## IDE and Editor Setup

### Visual Studio Code (Recommended)

1. Install VS Code: https://code.visualstudio.com/
2. Install rust-analyzer extension:
   - Open VS Code
   - Press `Ctrl+Shift+X` (or `Cmd+Shift+X` on macOS)
   - Search for "rust-analyzer"
   - Click Install

3. Recommended additional extensions:
   - CodeLLDB (for debugging)
   - Error Lens (inline error messages)
   - crates (manage dependencies)

4. VS Code settings (`.vscode/settings.json`):
```json
{
  "rust-analyzer.checkOnSave.command": "clippy",
  "editor.formatOnSave": true,
  "[rust]": {
    "editor.defaultFormatter": "rust-lang.rust-analyzer"
  }
}
```

### IntelliJ IDEA / CLion

1. Install IntelliJ Rust plugin:
   - File → Settings → Plugins
   - Search for "Rust"
   - Install and restart

2. Configure Rust toolchain:
   - File → Settings → Languages & Frameworks → Rust
   - Select toolchain location (usually auto-detected)

### Vim / Neovim

```bash
# Install rust.vim
# Add to .vimrc or init.vim:
Plug 'rust-lang/rust.vim'

# Install coc-rust-analyzer (with coc.nvim)
:CocInstall coc-rust-analyzer

# Or use native LSP (Neovim 0.5+)
# Add to init.lua:
require'lspconfig'.rust_analyzer.setup{}
```

### Other Editors

- **Emacs**: rustic-mode or rust-mode with LSP
- **Sublime Text**: rust-analyzer LSP package
- **Zed**: Built-in Rust support

---

## Project Structure

When you create a new Rust project with `cargo new`, you get:

```
my_project/
├── Cargo.toml          # Project metadata and dependencies
├── Cargo.lock          # Dependency lock file (auto-generated)
├── src/
│   └── main.rs         # Main entry point
└── target/             # Build output (auto-generated)
    ├── debug/          # Debug builds
    └── release/        # Release builds
```

### Cargo.toml Explained

```toml
[package]
name = "my_project"     # Crate name
version = "0.1.0"       # Version number
edition = "2021"        # Rust edition (2015, 2018, 2021)

[dependencies]
# External crates go here
serde = "1.0"           # Simple version
tokio = { version = "1.0", features = ["full"] }  # With features

[dev-dependencies]
# Dependencies only for tests/examples
criterion = "0.5"

[build-dependencies]
# Dependencies for build scripts
cc = "1.0"
```

---

## Your First Rust Program

### Hello World

```bash
# Create project
cargo new hello_world
cd hello_world

# View generated code
cat src/main.rs
```

**src/main.rs:**
```rust
fn main() {
    println!("Hello, world!");
}
```

```bash
# Run the program
cargo run
```

Output:
```
   Compiling hello_world v0.1.0 (/path/to/hello_world)
    Finished dev [unoptimized + debuginfo] target(s) in 0.50s
     Running `target/debug/hello_world`
Hello, world!
```

### Build Modes

```bash
# Debug build (default - fast compilation, slow runtime)
cargo build
./target/debug/hello_world

# Release build (slow compilation, fast runtime)
cargo build --release
./target/release/hello_world
```

**Performance difference:**
- Debug: Fast to compile, includes debug symbols, no optimizations
- Release: Slow to compile, optimized for performance, smaller binary

---

## Common Cargo Operations

### Adding Dependencies

1. Find crate on https://crates.io/
2. Add to `Cargo.toml`:
```toml
[dependencies]
serde = "1.0"
```
3. Import in code:
```rust
use serde::Serialize;
```

### Workspace Setup

For multi-crate projects:

```toml
# Workspace Cargo.toml
[workspace]
members = [
    "crate1",
    "crate2",
]
```

---

## Troubleshooting

### Rust Not Found After Installation

```bash
# Reload PATH
source $HOME/.cargo/env

# Or restart terminal
```

### Permission Denied on Linux/macOS

```bash
# Fix cargo directory permissions
chmod -R u+w ~/.cargo
```

### Slow Compilation

```bash
# Use cargo check instead of cargo build for faster feedback
cargo check

# Install sccache for caching
cargo install sccache
export RUSTC_WRAPPER=sccache
```

### Outdated Rust Version

```bash
# Update to latest stable
rustup update stable
rustup default stable
```

### VS Code rust-analyzer Issues

```bash
# Restart rust-analyzer
# Command Palette (Ctrl+Shift+P): "rust-analyzer: Restart Server"

# Or reinstall rust-analyzer
rustup component remove rust-analyzer
rustup component add rust-analyzer
```

---

## Useful Resources

### Official Documentation
- [The Rust Book](https://doc.rust-lang.org/book/)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [Standard Library Docs](https://doc.rust-lang.org/std/)
- [Cargo Book](https://doc.rust-lang.org/cargo/)

### Learning Platforms
- [Rustlings](https://github.com/rust-lang/rustlings) - Interactive exercises
- [Exercism Rust Track](https://exercism.org/tracks/rust)
- [Rust Playground](https://play.rust-lang.org/) - Online compiler

### Community
- [Rust Users Forum](https://users.rust-lang.org/)
- [Rust Discord](https://discord.gg/rust-lang)
- [r/rust Subreddit](https://www.reddit.com/r/rust/)

---

## Quick Reference Card

```bash
# Installation
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Update
rustup update

# Create project
cargo new project_name
cd project_name

# Development cycle
cargo check          # Fast check
cargo build          # Compile
cargo run            # Build and run
cargo test           # Run tests

# Code quality
cargo fmt            # Format code
cargo clippy         # Lint code

# Release
cargo build --release
./target/release/project_name
```

---

## Next Steps

Once your environment is set up:

1. Navigate to `01-basics/` and start learning Rust fundamentals
2. Practice with the examples in each section
3. Complete exercises in `exercises/` directory
4. Build small projects to apply what you learn

Happy Rust coding!
