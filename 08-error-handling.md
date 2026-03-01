# Chapter 8: Error Handling

[← Previous: Testing](./07-testing.md) | [Back to README](./README.md) | [Next: Logging →](./09-logging.md)

---

## Rust's Approach to Errors

Rust has no exceptions. Errors are values — they are returned as part of the function's return type, and the compiler forces you to handle them. This makes error paths visible and explicit.

The core type is `Result<T, E>`:

```rust
enum Result<T, E> {
    Ok(T),   // success, contains the value
    Err(E),  // failure, contains the error
}
```

A function that can fail returns `Result`:

```rust
fn parse_number(s: &str) -> Result<i32, std::num::ParseIntError> {
    s.parse::<i32>()
}
```

The caller must handle both variants:

```rust
match parse_number("42") {
    Ok(n) => println!("Got: {}", n),
    Err(e) => eprintln!("Failed: {}", e),
}
```

---

## The `?` Operator

The `?` operator propagates errors upward: if the expression is `Err`, it returns early from the function with that error. If it's `Ok`, it unwraps the value.

```rust
use std::fs;
use std::io;

fn read_config(path: &str) -> Result<String, io::Error> {
    let content = fs::read_to_string(path)?;  // returns early on error
    Ok(content)
}
```

`?` works in any function returning `Result` (or `Option`). It's the standard way to handle errors in Rust — clean, explicit, and propagates context.

---

## Defining Custom Error Types

For libraries and complex applications, define your own error types:

```rust
use std::fmt;

#[derive(Debug)]
pub enum AppError {
    Io(std::io::Error),
    Parse(std::num::ParseIntError),
    NotFound(String),
}

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            AppError::Io(e) => write!(f, "IO error: {}", e),
            AppError::Parse(e) => write!(f, "Parse error: {}", e),
            AppError::NotFound(name) => write!(f, "Not found: {}", name),
        }
    }
}

impl std::error::Error for AppError {}

// Implement From to enable ? operator conversions
impl From<std::io::Error> for AppError {
    fn from(e: std::io::Error) -> Self {
        AppError::Io(e)
    }
}

impl From<std::num::ParseIntError> for AppError {
    fn from(e: std::num::ParseIntError) -> Self {
        AppError::Parse(e)
    }
}
```

Writing this boilerplate manually is tedious. Two crates eliminate it.

---

## `thiserror` — Ergonomic Custom Errors

[thiserror](https://github.com/dtolnay/thiserror) is a derive macro that generates the `Display` and `From` implementations for you. Use it when writing a **library** — it keeps your error types clean without leaking implementation details.

```bash
cargo add thiserror
```

```rust
use thiserror::Error;

#[derive(Debug, Error)]
pub enum AppError {
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),

    #[error("parse error: {0}")]
    Parse(#[from] std::num::ParseIntError),

    #[error("not found: {0}")]
    NotFound(String),

    #[error("database error: {message} (code: {code})")]
    Database { message: String, code: u32 },
}
```

The `#[error("...")]` attribute becomes the `Display` implementation. `#[from]` generates the `From` conversion and enables `?` on that error type.

Using `AppError`:

```rust
fn load_config(path: &str) -> Result<Config, AppError> {
    let content = std::fs::read_to_string(path)?;  // io::Error → AppError::Io via From
    let port = content.trim().parse::<u16>()?;      // ParseIntError → AppError::Parse via From
    Ok(Config { port })
}
```

---

## `anyhow` — Ergonomic Error Handling for Applications

[anyhow](https://github.com/dtolnay/anyhow) takes a different approach: instead of a custom enum, it uses a single opaque `anyhow::Error` type that can hold any error. Use it when writing an **application** — the main value is convenience, not a structured error API for callers.

```bash
cargo add anyhow
```

```rust
use anyhow::{Context, Result};

fn load_config(path: &str) -> Result<Config> {  // anyhow::Result<T> = Result<T, anyhow::Error>
    let content = std::fs::read_to_string(path)
        .with_context(|| format!("Failed to read config file: {}", path))?;

    let port: u16 = content.trim().parse()
        .context("Config file must contain a valid port number")?;

    Ok(Config { port })
}
```

`Context::with_context` adds a human-readable message wrapping the original error — so when the error is displayed, you see both the context and the underlying cause:

```
Error: Failed to read config file: /etc/myapp/config.toml

Caused by:
    No such file or directory (os error 2)
```

### Error chains

```rust
use anyhow::{anyhow, bail, ensure, Result};

fn connect(url: &str) -> Result<Connection> {
    // bail! is equivalent to return Err(anyhow!(...))
    if url.is_empty() {
        bail!("URL cannot be empty");
    }

    // ensure! is like assert! but returns Err instead of panicking
    ensure!(url.starts_with("https://"), "URL must use HTTPS, got: {}", url);

    // anyhow! creates an error from a string
    Err(anyhow!("Connection failed: timeout"))
}
```

### Downcasting

```rust
use anyhow::Result;

fn handle_error(result: Result<()>) {
    if let Err(e) = result {
        // Check if the underlying error is a specific type
        if let Some(io_err) = e.downcast_ref::<std::io::Error>() {
            eprintln!("IO error: {}", io_err);
        } else {
            eprintln!("Unknown error: {}", e);
        }
    }
}
```

---

## thiserror vs anyhow

| | `thiserror` | `anyhow` |
|---|---|---|
| **Use case** | Libraries | Applications |
| **Error type** | Custom enum | Opaque `anyhow::Error` |
| **Callers can match** | Yes — typed variants | No — opaque |
| **Context messages** | Manual | `.context()` / `.with_context()` |
| **`?` operator** | Yes | Yes |
| **Error chains** | Via `#[source]` | Automatic |
| **Compile-time overhead** | Minimal | Minimal |

The canonical pattern:
- **Library crate**: use `thiserror` so callers can match on specific error variants
- **Application / binary**: use `anyhow` so you can add context at every call site

Many projects use both: `thiserror` in the domain/library layer, `anyhow` in the application/CLI layer.

---

## Error Handling in `main()`

`main()` can return `Result`:

```rust
use anyhow::Result;

fn main() -> Result<()> {
    let config = load_config("config.toml")?;
    let db = connect(&config.database_url)?;
    run_server(db).await?;
    Ok(())
}
```

If an error propagates to `main()`, Rust prints it and exits with a non-zero code. With `anyhow`, the full error chain is printed:

```
Error: Failed to connect to database

Caused by:
    0: Connection refused (os error 111)
```

---

## What's Next?

With error handling covered, the next chapter looks at logging — how to emit structured, leveled output from your Rust application so that problems are easy to diagnose in production.

[← Previous: Testing](./07-testing.md) | [Back to README](./README.md) | [Next: Logging →](./09-logging.md)
