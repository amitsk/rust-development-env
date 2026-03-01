# Chapter 11: Web APIs with Axum

[← Previous: Database with sqlx](./10-database.md) | [Back to README](./README.md) | [Next: CI/CD →](./12-ci-cd.md)

---

## What is Axum?

[Axum](https://github.com/tokio-rs/axum) is a web framework for Rust, maintained by the Tokio team. It's built on [Tower](https://github.com/tower-rs/tower) (a library for composable async services) and [Hyper](https://hyper.rs/) (a fast HTTP implementation). Axum focuses on type safety and composability: extractors pull data from requests in a type-safe way, and any Tower middleware works with any Axum application.

```bash
cargo add axum
cargo add tokio --features full
cargo add serde --features derive
cargo add serde_json
```

---

## A Minimal Server

```rust
use axum::{routing::get, Router};

#[tokio::main]
async fn main() {
    let app = Router::new()
        .route("/", get(root))
        .route("/health", get(health));

    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
    println!("Listening on {}", listener.local_addr().unwrap());
    axum::serve(listener, app).await.unwrap();
}

async fn root() -> &'static str {
    "Hello, World!"
}

async fn health() -> &'static str {
    "OK"
}
```

---

## Routing

```rust
use axum::routing::{delete, get, post, put};

let app = Router::new()
    .route("/users",        get(list_users).post(create_user))
    .route("/users/:id",    get(get_user).put(update_user).delete(delete_user))
    .route("/users/:id/posts", get(list_user_posts));
```

---

## Extractors

Extractors are types that implement `FromRequestParts` or `FromRequest`. Axum uses them to pull typed data out of the request automatically.

### Path parameters

```rust
use axum::extract::Path;

async fn get_user(Path(user_id): Path<u64>) -> String {
    format!("User {}", user_id)
}

// Multiple path parameters
async fn get_post(Path((user_id, post_id)): Path<(u64, u64)>) -> String {
    format!("User {} Post {}", user_id, post_id)
}
```

### Query parameters

```rust
use axum::extract::Query;
use serde::Deserialize;

#[derive(Deserialize)]
struct Pagination {
    page: Option<u32>,
    limit: Option<u32>,
}

async fn list_users(Query(pagination): Query<Pagination>) -> String {
    let page = pagination.page.unwrap_or(1);
    let limit = pagination.limit.unwrap_or(20);
    format!("page={} limit={}", page, limit)
}
```

### JSON body

```rust
use axum::{extract::Json, http::StatusCode};
use serde::{Deserialize, Serialize};

#[derive(Deserialize)]
struct CreateUser {
    name: String,
    email: String,
}

#[derive(Serialize)]
struct UserResponse {
    id: u64,
    name: String,
    email: String,
}

async fn create_user(
    Json(payload): Json<CreateUser>,
) -> (StatusCode, Json<UserResponse>) {
    // In a real app, insert into database
    let user = UserResponse {
        id: 1,
        name: payload.name,
        email: payload.email,
    };
    (StatusCode::CREATED, Json(user))
}
```

If the JSON is invalid or missing required fields, Axum returns a `422 Unprocessable Entity` automatically.

### Shared state

Pass shared state (database pool, config) to handlers using `State`:

```rust
use axum::extract::State;
use sqlx::SqlitePool;

#[derive(Clone)]
struct AppState {
    db: SqlitePool,
}

async fn list_users(State(state): State<AppState>) -> Json<Vec<User>> {
    let users = get_all_users(&state.db).await.unwrap();
    Json(users)
}

// When building the router, attach the state:
let state = AppState { db: pool };
let app = Router::new()
    .route("/users", get(list_users))
    .with_state(state);
```

`AppState` must implement `Clone`. Wrapping expensive resources in `Arc` is common — `SqlitePool` already clones cheaply (it's internally an `Arc`).

---

## Response Types

Axum's `IntoResponse` trait lets handlers return many types:

```rust
use axum::{
    http::StatusCode,
    response::{IntoResponse, Json, Response},
};
use serde_json::json;

// String
async fn hello() -> &'static str { "hello" }

// Status code only
async fn no_content() -> StatusCode { StatusCode::NO_CONTENT }

// JSON with status
async fn created() -> (StatusCode, Json<serde_json::Value>) {
    (StatusCode::CREATED, Json(json!({"id": 1})))
}

// Custom response with headers
async fn with_headers() -> Response {
    (
        StatusCode::OK,
        [("X-Custom-Header", "value")],
        "body",
    ).into_response()
}
```

---

## Error Handling

Define an application error type that implements `IntoResponse`:

```rust
use axum::{http::StatusCode, response::IntoResponse, Json};
use serde_json::json;

#[derive(Debug)]
enum ApiError {
    NotFound(String),
    Internal(anyhow::Error),
}

impl IntoResponse for ApiError {
    fn into_response(self) -> axum::response::Response {
        let (status, message) = match &self {
            ApiError::NotFound(msg) => (StatusCode::NOT_FOUND, msg.clone()),
            ApiError::Internal(e) => {
                tracing::error!("Internal error: {:?}", e);
                (StatusCode::INTERNAL_SERVER_ERROR, "Internal server error".to_string())
            }
        };
        (status, Json(json!({"error": message}))).into_response()
    }
}

// Handlers return Result<_, ApiError>
async fn get_user(
    Path(id): Path<u64>,
    State(state): State<AppState>,
) -> Result<Json<User>, ApiError> {
    let user = find_user(&state.db, id)
        .await
        .map_err(ApiError::Internal)?
        .ok_or_else(|| ApiError::NotFound(format!("User {} not found", id)))?;

    Ok(Json(user))
}
```

---

## Middleware

Axum uses Tower middleware. The most common patterns:

### Request tracing

```bash
cargo add tower-http --features trace
```

```rust
use tower_http::trace::TraceLayer;

let app = Router::new()
    .route("/users", get(list_users))
    .layer(TraceLayer::new_for_http());
```

This automatically logs every request and response with Axum's `tracing` integration.

### CORS

```bash
cargo add tower-http --features cors
```

```rust
use tower_http::cors::{Any, CorsLayer};

let cors = CorsLayer::new()
    .allow_origin(Any)
    .allow_methods([axum::http::Method::GET, axum::http::Method::POST])
    .allow_headers(Any);

let app = Router::new()
    .route("/api/data", get(handler))
    .layer(cors);
```

### Request timeout

```bash
cargo add tower --features timeout
```

```rust
use std::time::Duration;
use tower::timeout::TimeoutLayer;

let app = Router::new()
    .route("/slow", get(slow_handler))
    .layer(TimeoutLayer::new(Duration::from_secs(30)));
```

---

## Putting It Together — A Full CRUD API

```rust
use anyhow::Result;
use axum::{
    extract::{Path, State},
    http::StatusCode,
    response::Json,
    routing::{delete, get, post, put},
    Router,
};
use serde::{Deserialize, Serialize};
use sqlx::SqlitePool;
use tower_http::trace::TraceLayer;
use tracing::info;

#[derive(Clone)]
struct AppState {
    db: SqlitePool,
}

#[derive(Debug, Serialize, sqlx::FromRow)]
struct User {
    id: i64,
    name: String,
    email: String,
}

#[derive(Deserialize)]
struct CreateUser {
    name: String,
    email: String,
}

async fn list_users(State(s): State<AppState>) -> Json<Vec<User>> {
    let users = sqlx::query_as!(User, "SELECT id, name, email FROM users")
        .fetch_all(&s.db)
        .await
        .unwrap_or_default();
    Json(users)
}

async fn get_user(Path(id): Path<i64>, State(s): State<AppState>) -> Result<Json<User>, StatusCode> {
    sqlx::query_as!(User, "SELECT id, name, email FROM users WHERE id = ?", id)
        .fetch_optional(&s.db)
        .await
        .ok()
        .flatten()
        .map(Json)
        .ok_or(StatusCode::NOT_FOUND)
}

async fn create_user(
    State(s): State<AppState>,
    Json(payload): Json<CreateUser>,
) -> (StatusCode, Json<User>) {
    let id = sqlx::query_scalar!(
        "INSERT INTO users (name, email) VALUES (?, ?) RETURNING id",
        payload.name,
        payload.email,
    )
    .fetch_one(&s.db)
    .await
    .unwrap();

    let user = User { id, name: payload.name, email: payload.email };
    (StatusCode::CREATED, Json(user))
}

async fn delete_user(Path(id): Path<i64>, State(s): State<AppState>) -> StatusCode {
    sqlx::query!("DELETE FROM users WHERE id = ?", id)
        .execute(&s.db)
        .await
        .ok();
    StatusCode::NO_CONTENT
}

#[tokio::main]
async fn main() -> Result<()> {
    tracing_subscriber::fmt().with_env_filter("info").init();

    let pool = SqlitePool::connect("sqlite:./app.db").await?;
    sqlx::migrate!("./migrations").run(&pool).await?;

    let state = AppState { db: pool };

    let app = Router::new()
        .route("/users",     get(list_users).post(create_user))
        .route("/users/:id", get(get_user).delete(delete_user))
        .layer(TraceLayer::new_for_http())
        .with_state(state);

    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await?;
    info!("Listening on {}", listener.local_addr()?);
    axum::serve(listener, app).await?;
    Ok(())
}
```

---

## Testing Axum Handlers

Axum integrates with `tower`'s `ServiceExt` for in-process testing — no HTTP server needed:

```bash
cargo add --dev tower --features util
cargo add --dev http-body-util
```

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use axum::body::Body;
    use axum::http::{Request, StatusCode};
    use tower::ServiceExt; // for `.oneshot()`

    #[tokio::test]
    async fn test_health_endpoint() {
        let app = Router::new().route("/health", get(health));

        let response = app
            .oneshot(Request::builder().uri("/health").body(Body::empty()).unwrap())
            .await
            .unwrap();

        assert_eq!(response.status(), StatusCode::OK);
    }
}
```

---

## What's Next?

With a working Axum API, the next step is CI/CD — automating builds, tests, linting, and formatting checks so that every push to GitHub is verified automatically.

[← Previous: Database with sqlx](./10-database.md) | [Back to README](./README.md) | [Next: CI/CD →](./12-ci-cd.md)
