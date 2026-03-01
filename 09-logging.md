# Chapter 9: Logging

[← Previous: Error Handling](./08-error-handling.md) | [Back to README](./README.md) | [Next: Database with sqlx →](./10-database.md)

---

## Why Logging Matters

`println!` is fine for debugging locally, but production applications need structured, leveled output that can be filtered, shipped to a log aggregation service, and correlated across services. Rust's logging ecosystem separates the **logging facade** (how you emit log events) from the **backend** (where and how they are written), giving you flexibility without coupling your code to a specific logging library.

---

## The `log` Crate — The Facade

[log](https://crates.io/crates/log) provides the standard logging API for Rust. Libraries call the `log` macros; the binary chooses the backend.

```bash
cargo add log
```

```rust
use log::{debug, error, info, trace, warn};

fn process_request(id: u64) {
    trace!("Entering process_request, id={}", id);
    debug!("Processing request {}", id);
    info!("Request {} started", id);
    warn!("Request {} is taking longer than expected", id);
    error!("Request {} failed: connection timeout", id);
}
```

Five levels, in increasing severity:

| Macro | Level | Use |
|---|---|---|
| `trace!` | TRACE | Very detailed, usually disabled in production |
| `debug!` | DEBUG | Diagnostic information for development |
| `info!` | INFO | Normal operation — what's happening |
| `warn!` | WARN | Unexpected but recoverable situations |
| `error!` | ERROR | Failures that need attention |

The `log` crate only defines the API. Without a backend initialized, all log calls are no-ops.

---

## `env_logger` — Simple Console Logging

[env_logger](https://crates.io/crates/env_logger) is the simplest backend. It writes to stderr and is configured via the `RUST_LOG` environment variable.

```bash
cargo add env_logger
```

Initialize it at the start of `main()`:

```rust
use log::info;

fn main() {
    env_logger::init();  // reads RUST_LOG from environment

    info!("Application starting");
    // ... rest of your app
}
```

Run with:

```bash
RUST_LOG=info ./my-app           # INFO and above
RUST_LOG=debug ./my-app          # DEBUG and above
RUST_LOG=my_app=debug ./my-app   # DEBUG for my_app, default for others
RUST_LOG=my_app::db=trace        # TRACE for just the db module
```

Customize the format:

```rust
use env_logger::Builder;
use log::LevelFilter;

fn main() {
    Builder::new()
        .filter_level(LevelFilter::Info)
        .filter_module("sqlx", LevelFilter::Warn)  // quieter for sqlx
        .format_timestamp_secs()
        .init();
}
```

`env_logger` is the right choice for command-line tools, scripts, and simple services where you want something quick with no dependencies.

---

## `tracing` — Structured Async Logging

[tracing](https://github.com/tokio-rs/tracing) is the modern choice for async Rust applications. It's maintained by the Tokio team and is designed for:

- **Structured fields** attached to events and spans
- **Spans** — time ranges that group related events (a request, a database transaction)
- **Async-aware** context propagation across `await` points
- **JSON output** for log aggregation services

```bash
cargo add tracing
cargo add tracing-subscriber --features env-filter,fmt,json
```

### Basic usage

```rust
use tracing::{debug, error, info, instrument, warn};

fn main() {
    // Set up the subscriber (the tracing equivalent of env_logger)
    tracing_subscriber::fmt()
        .with_env_filter("info,my_app=debug")
        .init();

    info!("Application starting");
    process_user(42);
}

fn process_user(user_id: u64) {
    info!(user_id, "Processing user");         // structured field
    debug!(user_id, "Fetching user from DB");
}
```

Output:
```
2024-05-01T12:00:00.000Z  INFO my_app: Application starting
2024-05-01T12:00:00.001Z  INFO my_app: Processing user user_id=42
2024-05-01T12:00:00.002Z DEBUG my_app: Fetching user from DB user_id=42
```

### The `#[instrument]` macro

`#[instrument]` automatically creates a span for a function, attaching its arguments as fields:

```rust
use tracing::instrument;

#[instrument]
async fn handle_request(request_id: u64, path: &str) -> Result<(), anyhow::Error> {
    // Every log event inside this function is automatically attached
    // to a span with request_id and path as fields
    info!("Handling request");
    fetch_data(request_id).await?;
    Ok(())
}

#[instrument(skip(db))]  // skip large/sensitive arguments
async fn fetch_data(request_id: u64, db: &Database) -> Result<Vec<Row>> {
    debug!("Querying database");
    db.query("SELECT ...").await
}
```

### Manual spans

```rust
use tracing::{info_span, Instrument};

async fn process_batch(items: Vec<Item>) {
    for item in items {
        let span = info_span!("process_item", item_id = item.id);

        async {
            info!("Processing");
            // async work...
        }
        .instrument(span)
        .await;
    }
}
```

### JSON output for production

```rust
use tracing_subscriber::{fmt, EnvFilter};

fn init_tracing() {
    fmt()
        .json()                            // JSON output
        .with_env_filter(EnvFilter::from_default_env())
        .with_current_span(true)           // include span context
        .with_span_list(false)
        .init();
}
```

JSON output:
```json
{"timestamp":"2024-05-01T12:00:00.001Z","level":"INFO","fields":{"message":"Processing user","user_id":42},"target":"my_app","span":{"name":"handle_request","request_id":1}}
```

This integrates directly with Datadog, Grafana Loki, AWS CloudWatch Insights, and other log aggregation platforms.

### Routing `log` through `tracing`

Libraries that use the `log` crate can route their output through `tracing`:

```bash
cargo add tracing-log
```

```rust
// In main(), before initializing your subscriber:
tracing_log::LogTracer::init().expect("Failed to set logger");
```

Now `sqlx`'s `log::debug!` calls appear in your `tracing` output.

---

## Comparison

| | `log` + `env_logger` | `tracing` |
|---|---|---|
| **Setup** | Minimal | Moderate |
| **Structured fields** | No | Yes |
| **Async spans** | No | Yes |
| **JSON output** | Manual | Built-in |
| **Performance** | Good | Excellent (lazy evaluation) |
| **Ecosystem** | Libraries use `log` | Axum, Tokio use `tracing` |
| **Best for** | CLIs, simple services | Async APIs, microservices |

### Recommendation

- **CLI tool or simple service**: `log` + `env_logger` — minimal setup, gets the job done
- **Async web service (Axum, Actix)**: `tracing` — you get span context for free, and it integrates directly with the Tokio ecosystem
- **Library crate**: always use `log` for the facade — let the application choose the backend

---

## Full Setup Example for an Axum Service

```rust
use tracing::info;
use tracing_subscriber::{fmt, layer::SubscriberExt, util::SubscriberInitExt, EnvFilter};

fn init_tracing() {
    tracing_subscriber::registry()
        .with(EnvFilter::try_from_default_env().unwrap_or_else(|_| "info".into()))
        .with(fmt::layer().json())
        .init();
}

#[tokio::main]
async fn main() {
    init_tracing();

    info!(version = env!("CARGO_PKG_VERSION"), "Starting server");

    // ... build and run Axum router
}
```

---

## What's Next?

With logging in place, the next chapter covers database access with sqlx — compile-time verified SQL queries that catch schema mismatches at compile time instead of at runtime.

[← Previous: Error Handling](./08-error-handling.md) | [Back to README](./README.md) | [Next: Database with sqlx →](./10-database.md)
