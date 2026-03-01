# Chapter 7: Testing

[← Previous: Code Formatting](./06-formatting.md) | [Back to README](./README.md) | [Next: Error Handling →](./08-error-handling.md)

---

## Rust's Built-in Test Framework

Rust has a test framework built into the language and compiler. No external library is needed to write and run tests — just `cargo test`.

```bash
cargo test                     # run all tests
cargo test test_name           # run tests matching a pattern
cargo test -- --nocapture      # show println! output during tests
cargo test -- --test-thread=1  # run tests sequentially (no parallelism)
```

---

## Unit Tests

Unit tests live in the same file as the code they test, inside a `#[cfg(test)]` module:

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn divide(a: f64, b: f64) -> Option<f64> {
    if b == 0.0 {
        None
    } else {
        Some(a / b)
    }
}

#[cfg(test)]
mod tests {
    use super::*;  // import everything from the parent module

    #[test]
    fn test_add() {
        assert_eq!(add(2, 3), 5);
    }

    #[test]
    fn test_add_negative() {
        assert_eq!(add(-1, 1), 0);
    }

    #[test]
    fn test_divide_normal() {
        assert_eq!(divide(10.0, 2.0), Some(5.0));
    }

    #[test]
    fn test_divide_by_zero() {
        assert_eq!(divide(10.0, 0.0), None);
    }
}
```

The `#[cfg(test)]` attribute means this module is compiled only during `cargo test` — it adds no overhead to your release binary.

---

## Assertions

```rust
// Basic equality
assert_eq!(left, right);
assert_ne!(left, right);

// Boolean assertion
assert!(condition);
assert!(condition, "custom message: {}", value);

// Custom message on failure
assert_eq!(result, expected, "Expected {} but got {}", expected, result);
```

All assertions include the values in the failure message:
```
thread 'tests::test_add' panicked at 'assertion `left == right` failed:
  left: 4
 right: 5'
```

---

## Testing Errors and Panics

### Expected panics

```rust
#[test]
#[should_panic(expected = "divide by zero")]
fn test_panics_on_zero() {
    let _ = 10 / 0;
}
```

The `expected` string is matched against the panic message.

### Testing Result types

```rust
use anyhow::Result;

fn parse_port(s: &str) -> Result<u16> {
    Ok(s.parse::<u16>()?)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_valid_port() -> Result<()> {
        let port = parse_port("8080")?;
        assert_eq!(port, 8080);
        Ok(())  // returning Result from a test — failure == test failure
    }

    #[test]
    fn test_invalid_port() {
        assert!(parse_port("not-a-number").is_err());
    }

    #[test]
    fn test_overflow() {
        assert!(parse_port("99999").is_err());
    }
}
```

Returning `Result<()>` from a test function is idiomatic — the `?` operator propagates errors as test failures with full context.

---

## Integration Tests

Integration tests live in a `tests/` directory at the project root. Each file is compiled as a separate crate:

```
my-app/
├── src/
│   └── lib.rs
└── tests/
    ├── api_tests.rs
    └── database_tests.rs
```

```rust
// tests/api_tests.rs
use my_app::Client;  // uses the public API of your library

#[test]
fn test_client_connects() {
    let client = Client::new("http://localhost:8080");
    assert!(client.health_check().is_ok());
}
```

Integration tests only access your crate's public API — they test the library from the outside, the same way a consumer would use it.

---

## Doc Tests

Code examples in documentation comments are automatically tested:

```rust
/// Adds two numbers together.
///
/// # Examples
///
/// ```
/// use my_crate::add;
///
/// let result = add(2, 3);
/// assert_eq!(result, 5);
/// ```
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

`cargo test` picks these up and runs them. If your example in the docs is wrong, the test fails — keeping documentation and code in sync.

---

## Test Organization

For large modules, organize tests to mirror the module structure:

```rust
// src/user.rs
pub struct User { pub name: String, pub age: u32 }

impl User {
    pub fn new(name: &str, age: u32) -> Self { ... }
    pub fn is_adult(&self) -> bool { self.age >= 18 }
    pub fn greeting(&self) -> String { format!("Hello, {}!", self.name) }
}

#[cfg(test)]
mod tests {
    use super::*;

    mod new {
        use super::*;

        #[test]
        fn creates_user_with_correct_fields() {
            let user = User::new("Alice", 30);
            assert_eq!(user.name, "Alice");
            assert_eq!(user.age, 30);
        }
    }

    mod is_adult {
        use super::*;

        #[test]
        fn returns_true_for_age_18() {
            let user = User::new("Bob", 18);
            assert!(user.is_adult());
        }

        #[test]
        fn returns_false_for_age_17() {
            let user = User::new("Charlie", 17);
            assert!(!user.is_adult());
        }
    }
}
```

---

## rstest — Parameterized Tests

[rstest](https://github.com/la10736/rstest) adds parameterized tests, fixtures, and table-driven tests:

```bash
cargo add --dev rstest
```

### Parameterized tests

```rust
use rstest::rstest;

fn is_even(n: i32) -> bool {
    n % 2 == 0
}

#[rstest]
#[case(0, true)]
#[case(2, true)]
#[case(4, true)]
#[case(1, false)]
#[case(3, false)]
fn test_is_even(#[case] input: i32, #[case] expected: bool) {
    assert_eq!(is_even(input), expected);
}
```

Each `#[case]` generates a separate test with its own name.

### Fixtures

```rust
use rstest::{fixture, rstest};

struct Config { max_connections: u32 }

#[fixture]
fn default_config() -> Config {
    Config { max_connections: 10 }
}

#[rstest]
fn test_uses_config(default_config: Config) {
    assert_eq!(default_config.max_connections, 10);
}
```

---

## Async Tests

For async code (tokio), use the `#[tokio::test]` attribute:

```bash
cargo add --dev tokio --features test-util
```

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn test_async_fetch() {
        let result = fetch_data("https://example.com").await;
        assert!(result.is_ok());
    }
}
```

---

## Test Coverage with cargo-tarpaulin

[cargo-tarpaulin](https://github.com/xd009642/tarpaulin) measures how much of your code is covered by tests:

```bash
cargo install cargo-tarpaulin

# Generate coverage report
cargo tarpaulin

# HTML report
cargo tarpaulin --out Html

# Fail if coverage drops below 80%
cargo tarpaulin --fail-under 80
```

---

## What's Next?

With testing in place, the next topic is error handling — one of Rust's most distinctive features. Rust's type system makes it impossible to silently ignore errors, and the ecosystem has excellent crates for making error handling ergonomic.

[← Previous: Code Formatting](./06-formatting.md) | [Back to README](./README.md) | [Next: Error Handling →](./08-error-handling.md)
