# Chapter 10: Database with sqlx

[← Previous: Logging](./09-logging.md) | [Back to README](./README.md) | [Next: Web APIs with Axum →](./11-axum.md)

---

## What is sqlx?

[sqlx](https://github.com/launchbadge/sqlx) is an async, compile-time verified SQL library for Rust. Its key feature: your SQL queries are checked against the actual database schema at compile time. Typos in column names, wrong argument types, and missing fields become compiler errors — not runtime surprises.

sqlx supports PostgreSQL, MySQL, and SQLite. It works with async runtimes (tokio, async-std).

```bash
cargo add sqlx --features sqlite,runtime-tokio-native-tls,macros
# or for PostgreSQL:
cargo add sqlx --features postgres,runtime-tokio-native-tls,macros
```

---

## Connecting to a Database

```rust
use sqlx::SqlitePool;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let database_url = std::env::var("DATABASE_URL")
        .unwrap_or_else(|_| "sqlite:./app.db".to_string());

    let pool = SqlitePool::connect(&database_url).await?;

    // Run migrations (covered below)
    sqlx::migrate!("./migrations").run(&pool).await?;

    println!("Connected to database");
    Ok(())
}
```

For PostgreSQL, replace `SqlitePool` with `PgPool` and `sqlite:./app.db` with `postgres://user:password@localhost/mydb`.

---

## Connection Pooling

sqlx manages a pool of connections automatically. Cloning a pool is cheap — all clones share the same underlying connection pool:

```rust
use sqlx::PgPool;

// Typically created once in main() and passed to handlers
let pool = PgPool::connect_with(
    sqlx::postgres::PgConnectOptions::new()
        .host("localhost")
        .port(5432)
        .username("myuser")
        .password("mypassword")
        .database("mydb"),
)
.await?;

// Configure pool limits
let pool = sqlx::postgres::PgPoolOptions::new()
    .max_connections(10)
    .min_connections(2)
    .acquire_timeout(std::time::Duration::from_secs(5))
    .connect(&database_url)
    .await?;
```

---

## Compile-Time Verified Queries with `query!`

The `query!` macro is sqlx's killer feature. It connects to the database at compile time, runs `EXPLAIN` on your query, and verifies column names and types:

```rust
use sqlx::SqlitePool;

#[derive(Debug)]
struct User {
    id: i64,
    name: String,
    email: String,
    active: bool,
}

async fn get_user(pool: &SqlitePool, user_id: i64) -> sqlx::Result<Option<User>> {
    sqlx::query_as!(
        User,
        "SELECT id, name, email, active FROM users WHERE id = ?",
        user_id
    )
    .fetch_optional(pool)
    .await
}
```

If you misspell a column name (`SELCT`, `naem`), the build fails with a clear error. No more runtime panics from bad SQL.

### Query methods

```rust
// Zero or one row
let user = sqlx::query_as!(User, "SELECT * FROM users WHERE id = $1", id)
    .fetch_optional(pool).await?;

// Exactly one row (error if not found)
let user = sqlx::query_as!(User, "SELECT * FROM users WHERE id = $1", id)
    .fetch_one(pool).await?;

// Multiple rows
let users = sqlx::query_as!(User, "SELECT * FROM users WHERE active = true")
    .fetch_all(pool).await?;

// Stream rows (for large result sets)
let mut rows = sqlx::query_as!(User, "SELECT * FROM users")
    .fetch(pool);  // returns Stream

while let Some(user) = rows.next().await.transpose()? {
    process_user(user).await;
}
```

---

## Inserting and Updating Data

```rust
async fn create_user(
    pool: &SqlitePool,
    name: &str,
    email: &str,
) -> sqlx::Result<i64> {
    let result = sqlx::query!(
        "INSERT INTO users (name, email, active) VALUES (?, ?, true)",
        name,
        email,
    )
    .execute(pool)
    .await?;

    Ok(result.last_insert_rowid())  // SQLite; use result.rows_affected() or RETURNING for Postgres
}

async fn update_user_email(
    pool: &SqlitePool,
    user_id: i64,
    new_email: &str,
) -> sqlx::Result<()> {
    sqlx::query!(
        "UPDATE users SET email = ? WHERE id = ?",
        new_email,
        user_id,
    )
    .execute(pool)
    .await?;
    Ok(())
}

async fn delete_user(pool: &SqlitePool, user_id: i64) -> sqlx::Result<()> {
    sqlx::query!("DELETE FROM users WHERE id = ?", user_id)
        .execute(pool)
        .await?;
    Ok(())
}
```

For PostgreSQL, use `$1, $2, ...` placeholders and `RETURNING id` for the inserted ID:

```rust
let id: i64 = sqlx::query_scalar!(
    "INSERT INTO users (name, email) VALUES ($1, $2) RETURNING id",
    name, email,
)
.fetch_one(pool)
.await?;
```

---

## Transactions

```rust
async fn transfer_funds(
    pool: &SqlitePool,
    from_id: i64,
    to_id: i64,
    amount: i64,
) -> sqlx::Result<()> {
    let mut tx = pool.begin().await?;

    sqlx::query!(
        "UPDATE accounts SET balance = balance - ? WHERE id = ?",
        amount, from_id
    )
    .execute(&mut *tx)
    .await?;

    sqlx::query!(
        "UPDATE accounts SET balance = balance + ? WHERE id = ?",
        amount, to_id
    )
    .execute(&mut *tx)
    .await?;

    tx.commit().await?;  // if we reach here, both updates committed atomically
    Ok(())               // if any error occurs above, tx is rolled back on drop
}
```

---

## Migrations with sqlx-cli

sqlx has a command-line tool for creating and running migrations:

```bash
cargo install sqlx-cli --no-default-features --features sqlite
# or for PostgreSQL:
cargo install sqlx-cli --no-default-features --features postgres
```

```bash
# Set the database URL
export DATABASE_URL="sqlite:./app.db"

# Create the database
sqlx database create

# Create a new migration
sqlx migrate add create_users_table
# Creates: migrations/20240501120000_create_users_table.sql

# Apply all pending migrations
sqlx migrate run

# Revert the most recent migration
sqlx migrate revert

# Check migration status
sqlx migrate info
```

Migration files are plain SQL:

```sql
-- migrations/20240501120000_create_users_table.sql
CREATE TABLE users (
    id      INTEGER PRIMARY KEY AUTOINCREMENT,
    name    TEXT    NOT NULL,
    email   TEXT    NOT NULL UNIQUE,
    active  BOOLEAN NOT NULL DEFAULT true,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users (email);
```

In your application, run migrations at startup:

```rust
sqlx::migrate!("./migrations").run(&pool).await?;
```

---

## Offline Mode

The `query!` macro needs a live database at compile time. In CI or environments without a database, use offline mode:

```bash
# Prepare query cache (run on a machine with DB access)
cargo sqlx prepare

# This creates .sqlx/ directory — commit it to version control
git add .sqlx
git commit -m "Add sqlx query metadata"
```

With `.sqlx/` committed, builds succeed without a database connection. Enable this in CI:

```yaml
env:
  SQLX_OFFLINE: true
```

---

## Runtime Queries (No Macro)

For dynamic queries where you can't use the compile-time macro:

```rust
use sqlx::Row;

async fn search_users(pool: &SqlitePool, query: &str) -> sqlx::Result<Vec<String>> {
    let rows = sqlx::query("SELECT name FROM users WHERE name LIKE ?")
        .bind(format!("%{}%", query))
        .fetch_all(pool)
        .await?;

    Ok(rows.iter().map(|row| row.get("name")).collect())
}
```

The lowercase `query` (no `!`) skips compile-time verification. Use `query!` where possible, `query` when you need dynamic SQL.

---

## What's Next?

With database access covered, the next chapter builds on it by constructing a full web API using Axum — wiring together routing, request extraction, database queries, and JSON responses.

[← Previous: Logging](./09-logging.md) | [Back to README](./README.md) | [Next: Web APIs with Axum →](./11-axum.md)
