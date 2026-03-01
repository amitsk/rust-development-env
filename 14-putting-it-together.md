# Chapter 14: Putting It All Together

[← Previous: LLMs and AI-Powered Development](./13-llms.md) | [Back to README](./README.md)

---

## Overview

This chapter walks through setting up a complete Rust project from scratch, using all the tools covered in this guide. We'll build a small REST API with a database — the kind of thing you'd actually build in a real job.

By the end, you'll have a project with:
- Cargo project structure and workspace conventions
- Git repository with a `.gitignore`
- Clippy and rustfmt configured
- Unit and integration tests
- Structured error handling with thiserror/anyhow
- Logging with tracing
- SQLite database with sqlx and migrations
- Axum REST API
- GitHub Actions CI/CD

---

## Step 1: Create the Project

```bash
# Create a new binary project
cargo new todo-api
cd todo-api

# Initialize Git (cargo new does this automatically)
git status
```

Verify your Rust toolchain:

```bash
rustc --version    # e.g. rustc 1.78.0
cargo --version    # e.g. cargo 1.78.0
```

---

## Step 2: Pin the Toolchain

Create `rust-toolchain.toml` to ensure everyone uses the same Rust version:

```toml
[toolchain]
channel = "stable"
components = ["rustfmt", "clippy", "rust-analyzer"]
```

---

## Step 3: Add Dependencies

```bash
# Runtime dependencies
cargo add axum
cargo add tokio --features full
cargo add sqlx --features sqlite,runtime-tokio-native-tls,macros
cargo add serde --features derive
cargo add serde_json
cargo add tracing
cargo add tracing-subscriber --features env-filter,fmt
cargo add anyhow
cargo add thiserror

# Dev dependencies
cargo add --dev rstest
cargo add --dev tokio --features test-util
cargo add --dev tower --features util
```

Your `Cargo.toml` should look like:

```toml
[package]
name = "todo-api"
version = "0.1.0"
edition = "2021"

[dependencies]
anyhow = "1"
axum = "0.7"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
sqlx = { version = "0.7", features = ["sqlite", "runtime-tokio-native-tls", "macros"] }
thiserror = "1"
tokio = { version = "1", features = ["full"] }
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "fmt"] }

[dev-dependencies]
rstest = "0.21"
tokio = { version = "1", features = ["test-util"] }
tower = { version = "0.4", features = ["util"] }
```

---

## Step 4: Set Up the Database

Install sqlx-cli:

```bash
cargo install sqlx-cli --no-default-features --features sqlite
```

Create the database and first migration:

```bash
export DATABASE_URL="sqlite:./todo.db"
sqlx database create
sqlx migrate add create_todos
```

Edit `migrations/TIMESTAMP_create_todos.sql`:

```sql
CREATE TABLE todos (
    id          INTEGER  PRIMARY KEY AUTOINCREMENT,
    title       TEXT     NOT NULL,
    completed   BOOLEAN  NOT NULL DEFAULT false,
    created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Run the migration:

```bash
sqlx migrate run
```

Prepare offline query cache (for CI):

```bash
cargo sqlx prepare
git add .sqlx
```

---

## Step 5: Project Structure

```
todo-api/
├── .github/
│   └── workflows/
│       └── ci.yml
├── .sqlx/               # committed query cache
├── migrations/
│   └── 20240501_create_todos.sql
├── src/
│   ├── main.rs          # startup, tracing init, serve
│   ├── db.rs            # sqlx queries
│   ├── error.rs         # AppError with thiserror
│   ├── models.rs        # Todo struct, CreateTodo
│   └── routes/
│       ├── mod.rs       # router assembly
│       └── todos.rs     # handler functions
├── tests/
│   └── api_tests.rs     # integration tests
├── .gitignore
├── Cargo.toml
├── rust-toolchain.toml
└── README.md
```

---

## Step 6: Write the Code

### `src/models.rs`

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, sqlx::FromRow)]
pub struct Todo {
    pub id: i64,
    pub title: String,
    pub completed: bool,
}

#[derive(Debug, Deserialize)]
pub struct CreateTodo {
    pub title: String,
}

#[derive(Debug, Deserialize)]
pub struct UpdateTodo {
    pub completed: bool,
}
```

### `src/error.rs`

```rust
use axum::{http::StatusCode, response::IntoResponse, Json};
use serde_json::json;
use thiserror::Error;

#[derive(Debug, Error)]
pub enum ApiError {
    #[error("not found")]
    NotFound,

    #[error("database error: {0}")]
    Database(#[from] sqlx::Error),

    #[error("internal error: {0}")]
    Internal(#[from] anyhow::Error),
}

impl IntoResponse for ApiError {
    fn into_response(self) -> axum::response::Response {
        let (status, message) = match &self {
            ApiError::NotFound => (StatusCode::NOT_FOUND, "not found".to_string()),
            ApiError::Database(e) => {
                tracing::error!("Database error: {:?}", e);
                (StatusCode::INTERNAL_SERVER_ERROR, "database error".to_string())
            }
            ApiError::Internal(e) => {
                tracing::error!("Internal error: {:?}", e);
                (StatusCode::INTERNAL_SERVER_ERROR, "internal error".to_string())
            }
        };
        (status, Json(json!({"error": message}))).into_response()
    }
}
```

### `src/routes/todos.rs`

```rust
use axum::{
    extract::{Path, State},
    http::StatusCode,
    Json,
};
use sqlx::SqlitePool;
use tracing::instrument;

use crate::{error::ApiError, models::{CreateTodo, Todo, UpdateTodo}};

#[instrument(skip(pool))]
pub async fn list_todos(State(pool): State<SqlitePool>) -> Result<Json<Vec<Todo>>, ApiError> {
    let todos = sqlx::query_as!(Todo, "SELECT id, title, completed FROM todos ORDER BY id")
        .fetch_all(&pool)
        .await?;
    Ok(Json(todos))
}

#[instrument(skip(pool))]
pub async fn create_todo(
    State(pool): State<SqlitePool>,
    Json(payload): Json<CreateTodo>,
) -> Result<(StatusCode, Json<Todo>), ApiError> {
    let id = sqlx::query_scalar!(
        "INSERT INTO todos (title) VALUES (?) RETURNING id",
        payload.title,
    )
    .fetch_one(&pool)
    .await?;

    let todo = Todo { id, title: payload.title, completed: false };
    Ok((StatusCode::CREATED, Json(todo)))
}

#[instrument(skip(pool))]
pub async fn update_todo(
    Path(id): Path<i64>,
    State(pool): State<SqlitePool>,
    Json(payload): Json<UpdateTodo>,
) -> Result<Json<Todo>, ApiError> {
    sqlx::query!(
        "UPDATE todos SET completed = ? WHERE id = ?",
        payload.completed,
        id,
    )
    .execute(&pool)
    .await?;

    let todo = sqlx::query_as!(Todo, "SELECT id, title, completed FROM todos WHERE id = ?", id)
        .fetch_optional(&pool)
        .await?
        .ok_or(ApiError::NotFound)?;

    Ok(Json(todo))
}

#[instrument(skip(pool))]
pub async fn delete_todo(
    Path(id): Path<i64>,
    State(pool): State<SqlitePool>,
) -> Result<StatusCode, ApiError> {
    sqlx::query!("DELETE FROM todos WHERE id = ?", id)
        .execute(&pool)
        .await?;
    Ok(StatusCode::NO_CONTENT)
}
```

### `src/routes/mod.rs`

```rust
use axum::{routing::{delete, get, post, put}, Router};
use sqlx::SqlitePool;

mod todos;

pub fn router(pool: SqlitePool) -> Router {
    Router::new()
        .route("/todos",     get(todos::list_todos).post(todos::create_todo))
        .route("/todos/:id", put(todos::update_todo).delete(todos::delete_todo))
        .with_state(pool)
}
```

### `src/main.rs`

```rust
mod error;
mod models;
mod routes;

use anyhow::Result;
use sqlx::SqlitePool;
use tracing::info;

#[tokio::main]
async fn main() -> Result<()> {
    tracing_subscriber::fmt()
        .with_env_filter(
            tracing_subscriber::EnvFilter::try_from_default_env()
                .unwrap_or_else(|_| "todo_api=debug,info".into()),
        )
        .init();

    let database_url = std::env::var("DATABASE_URL")
        .unwrap_or_else(|_| "sqlite:./todo.db".to_string());

    let pool = SqlitePool::connect(&database_url).await?;
    sqlx::migrate!("./migrations").run(&pool).await?;

    let app = routes::router(pool)
        .layer(tower_http::trace::TraceLayer::new_for_http());

    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await?;
    info!("Listening on {}", listener.local_addr()?);
    axum::serve(listener, app).await?;
    Ok(())
}
```

---

## Step 7: Run and Test

```bash
# Run the server
DATABASE_URL="sqlite:./todo.db" cargo run

# In another terminal:
# Create a todo
curl -X POST http://localhost:3000/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn Rust"}'

# List todos
curl http://localhost:3000/todos

# Mark as complete
curl -X PUT http://localhost:3000/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"completed": true}'

# Run all checks
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

---

## Step 8: Set Up CI/CD

Create `.github/workflows/ci.yml` (from [Chapter 12](./12-ci-cd.md)):

```yaml
name: CI
on:
  push:    { branches: [main] }
  pull_request: { branches: [main] }

env:
  CARGO_TERM_COLOR: always
  SQLX_OFFLINE: true

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with: { components: "clippy, rustfmt" }
      - uses: Swatinem/rust-cache@v2
      - run: cargo fmt --check
      - run: cargo clippy --all-targets -- -D warnings
      - run: cargo test
```

---

## Step 9: Push to GitHub

```bash
# Create a GitHub repository, then:
git add .
git commit -m "Initial todo API with Axum, sqlx, and tests"

gh repo create todo-api --public --source=. --push
# or manually:
git remote add origin git@github.com:yourusername/todo-api.git
git branch -M main
git push -u origin main
```

---

## The Complete Workflow

Every day in a Rust project looks like this:

```bash
# Before starting work
git pull
cargo check              # quick type-check

# While developing
cargo watch -x check     # continuous type-checking
cargo test               # run tests

# Before committing
cargo fmt
cargo clippy -- -D warnings
cargo test
git commit -m "Add feature X"
git push
# CI runs automatically — green means it's good
```

---

## What You've Learned

Working through this guide, you now have:

| Tool | What it does |
|---|---|
| **rustup** | Manages Rust toolchains and components |
| **cargo** | Builds, tests, and manages dependencies |
| **Clippy** | Catches bugs and suspicious patterns |
| **rustfmt** | Enforces consistent formatting |
| **thiserror** | Ergonomic custom error types for libraries |
| **anyhow** | Ergonomic error propagation for applications |
| **tracing** | Structured, async-aware logging |
| **sqlx** | Async, compile-time verified SQL |
| **Axum** | Type-safe web framework on Tower + Hyper |
| **GitHub Actions** | Automated CI for every push |

These tools are used together in production Rust services at companies like Cloudflare, Discord, and Figma. Once you're comfortable with them, you're writing professional Rust.

Happy building.

[← Previous: LLMs and AI-Powered Development](./13-llms.md) | [Back to README](./README.md)
