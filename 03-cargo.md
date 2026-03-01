# Chapter 3: Cargo and Project Management

[← Previous: Installation](./02-installation.md) | [Back to README](./README.md) | [Next: Version Control →](./04-version-control.md)

---

## What is Cargo?

Cargo is Rust's official build system and package manager. Unlike most languages where these are separate tools (npm vs webpack, pip vs setuptools), Cargo does everything:

- Downloads and compiles your dependencies
- Builds your project
- Runs your tests
- Generates documentation
- Publishes your crate to [crates.io](https://crates.io)

Cargo is universal in the Rust ecosystem. Every Rust project uses it, and it's one of the things Rust developers consistently praise.

---

## Creating a Project

```bash
# Create a new binary (executable) project
cargo new my-app

# Create a new library project
cargo new --lib my-lib

# Initialize Cargo in an existing directory
cargo init
cargo init --lib
```

A new binary project contains:

```
my-app/
├── Cargo.toml    # manifest: metadata + dependencies
└── src/
    └── main.rs   # entry point
```

A library project has `src/lib.rs` instead of `src/main.rs`.

---

## Cargo.toml Anatomy

`Cargo.toml` is the manifest file for your project — like `package.json` for Node.js or `pyproject.toml` for Python.

```toml
[package]
name = "my-app"
version = "0.1.0"
edition = "2021"           # Always use 2021 for new projects
authors = ["Amit SK <amit@example.com>"]
description = "A sample Rust application"
license = "MIT"
repository = "https://github.com/amitsk/my-app"

[dependencies]
# Production dependencies
serde = { version = "1", features = ["derive"] }
tokio = { version = "1", features = ["full"] }
axum = "0.7"
tracing = "0.1"

[dev-dependencies]
# Only compiled for tests and benchmarks
rstest = "0.21"
tokio = { version = "1", features = ["test-util"] }

[features]
# Optional feature flags
default = []
postgres = ["sqlx/postgres"]

[[bin]]
# Multiple binary targets (optional)
name = "server"
path = "src/bin/server.rs"

[profile.release]
opt-level = 3
lto = true           # Link-time optimization
strip = true         # Strip debug symbols from binary
```

### Version Specifiers

```toml
serde = "1"            # Compatible: ^1.0.0 (any 1.x.x)
serde = "1.0.100"      # Minimum: >=1.0.100, <2.0.0
serde = "=1.0.100"     # Exact version only
serde = "*"            # Any version (avoid in production)
```

### Feature Flags

Many Rust crates use feature flags to keep optional code behind a compile-time switch:

```toml
# Without features: minimal build
tokio = "1"

# With specific features
tokio = { version = "1", features = ["rt", "net", "time"] }

# "full" is a convenience feature that enables everything
tokio = { version = "1", features = ["full"] }
```

Feature flags let you opt into optional functionality (async runtimes, serialization, TLS backends) without paying the compile-time and binary-size cost for things you don't use.

---

## Adding Dependencies

```bash
# Add the latest compatible version
cargo add serde

# Add with features
cargo add serde --features derive
cargo add tokio --features full

# Add a dev dependency
cargo add --dev rstest

# Add from a specific git repository
cargo add --git https://github.com/some/crate

# Remove a dependency
cargo remove serde
```

Find crates at [crates.io](https://crates.io) or [lib.rs](https://lib.rs) (better search). Documentation for every published crate is at [docs.rs](https://docs.rs).

---

## Common Cargo Commands

```bash
cargo build             # compile (debug mode)
cargo build --release   # compile with optimizations

cargo run               # compile and run
cargo run -- arg1 arg2  # pass arguments to your program

cargo check             # type-check without producing output (fast)
cargo test              # run all tests
cargo test test_name    # run tests matching a name pattern

cargo clippy            # run the linter
cargo fmt               # format all source files
cargo fmt --check       # check formatting without modifying (CI)

cargo doc               # generate documentation
cargo doc --open        # generate and open in browser

cargo clean             # remove the target/ directory
cargo update            # update dependencies within version constraints
```

`cargo check` is the fastest way to verify your code compiles — use it constantly while writing code instead of `cargo build`.

---

## Cargo.lock

Cargo generates a `Cargo.lock` file that records the exact version of every dependency (including transitive dependencies). This ensures reproducible builds.

**Commit `Cargo.lock` for binaries and applications.** This guarantees everyone gets identical builds.

**Add `Cargo.lock` to `.gitignore` for libraries.** Libraries are consumed by other projects that have their own `Cargo.lock`, so the library's lock file is ignored by consumers anyway.

---

## Workspaces

A workspace is a collection of related Rust crates in one repository, sharing a single `Cargo.lock` and `target/` directory.

Root `Cargo.toml`:

```toml
[workspace]
members = [
    "api-server",
    "database",
    "shared-types",
]
resolver = "2"

# Shared dependency versions — members use workspace.dependencies
[workspace.dependencies]
tokio = { version = "1", features = ["full"] }
serde = { version = "1", features = ["derive"] }
sqlx = { version = "0.7", features = ["sqlite", "runtime-tokio-native-tls", "macros"] }
```

Member `Cargo.toml`:

```toml
[package]
name = "api-server"
version = "0.1.0"
edition = "2021"

[dependencies]
tokio.workspace = true   # use the version from workspace
serde.workspace = true
database = { path = "../database" }  # local crate dependency
```

Workspace benefits:
- Single `cargo test` runs all crates
- Dependencies are deduplicated
- Faster compile times (shared target directory)

---

## cargo-watch

`cargo-watch` rebuilds and reruns your project automatically when files change — like `nodemon` for Node.js.

```bash
cargo install cargo-watch

cargo watch -x run          # rerun on file change
cargo watch -x test         # rerun tests on change
cargo watch -x "clippy -- -D warnings"
cargo watch -x check -x test -x run   # chain commands
```

---

## Cargo Aliases

Define short aliases for common commands in `.cargo/config.toml`:

```toml
[alias]
lint = "clippy -- -D warnings"
cov  = "tarpaulin --out Html"
```

Then `cargo lint` runs Clippy with warnings-as-errors.

---

## What's Next?

With Cargo set up, the next step is version control — getting your project into Git and GitHub so you can collaborate and track history.

[← Previous: Installation](./02-installation.md) | [Back to README](./README.md) | [Next: Version Control →](./04-version-control.md)
