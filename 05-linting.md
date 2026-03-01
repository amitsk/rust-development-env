# Chapter 5: Linting with Clippy

[← Previous: Version Control](./04-version-control.md) | [Back to README](./README.md) | [Next: Code Formatting →](./06-formatting.md)

---

## What is Clippy?

Clippy is Rust's official linter. It ships with rustup and is maintained by the Rust team. Clippy goes beyond what the compiler checks — it catches suspicious patterns, unnecessary code, performance pitfalls, and style issues that are technically valid Rust but probably not what you intended.

Clippy has over 700 lints, organized into categories. It's one of the most capable linters in any language ecosystem.

---

## Running Clippy

```bash
# Run Clippy on your project
cargo clippy

# Treat all warnings as errors (recommended for CI)
cargo clippy -- -D warnings

# Check a specific package in a workspace
cargo clippy -p my-package

# Check all targets (tests, benches, examples)
cargo clippy --all-targets -- -D warnings
```

Clippy runs your code through the compiler, then applies its own lint passes. The output looks like compiler errors and warnings — same format, same colors.

---

## Lint Categories

Clippy organizes lints into groups. You can allow or deny entire groups:

| Group | Description |
|---|---|
| `clippy::all` | All enabled-by-default lints |
| `clippy::pedantic` | Stricter lints, not enabled by default |
| `clippy::nursery` | Experimental lints being developed |
| `clippy::cargo` | Checks `Cargo.toml` (missing metadata, etc.) |
| `clippy::restriction` | Opinionated lints; cherry-pick rather than enable all |

### Enabling pedantic lints

```bash
cargo clippy -- -D clippy::pedantic
```

Or in code:

```rust
#![warn(clippy::pedantic)]
```

`pedantic` catches real issues but also produces false positives. Enable it, then silence the ones that don't apply to your project.

---

## Common Lints

### `clippy::unwrap_used`

```rust
// Flagged — panics if None
let x = some_option.unwrap();

// Better
let x = some_option.expect("should always be Some because ...");
// Or handle the None case
let x = some_option.unwrap_or_default();
```

### `clippy::clone_on_ref_ptr`

```rust
// Flagged — Arc::clone is clearer than .clone()
let shared = my_arc.clone();

// Better — makes it obvious you're cloning a reference count
let shared = Arc::clone(&my_arc);
```

### `clippy::needless_pass_by_value`

```rust
// Flagged — takes ownership but doesn't need to
fn print_name(name: String) {
    println!("{}", name);
}

// Better — borrow instead
fn print_name(name: &str) {
    println!("{}", name);
}
```

### `clippy::match_wildcard_for_single_variants`

```rust
enum Color { Red, Green, Blue }

// Flagged — wildcard hides future variants
match color {
    Color::Red => "red",
    _ => "other",
}

// Better — exhaustive match, compiler warns when you add a variant
match color {
    Color::Red => "red",
    Color::Green => "green",
    Color::Blue => "blue",
}
```

### `clippy::inefficient_to_string`

```rust
// Flagged — allocates unnecessarily
let s = format!("{}", my_string);

// Better
let s = my_string.to_string();
// or if borrowing is enough
let s: &str = &my_string;
```

---

## Configuring Clippy

### In `Cargo.toml` (workspace or package level)

```toml
[lints.clippy]
pedantic = "warn"
unwrap_used = "deny"
expect_used = "warn"
```

This is the modern, recommended approach — no extra files needed.

### In `.clippy.toml` (project-level configuration)

For lints that accept configuration options:

```toml
# .clippy.toml
msrv = "1.70.0"          # minimum supported Rust version
cognitive-complexity-threshold = 30
too-many-arguments-threshold = 8
```

---

## Suppressing Individual Lints

Sometimes Clippy is wrong, or you have a good reason for the flagged pattern. Suppress with `#[allow]`:

```rust
// Suppress for a single expression
#[allow(clippy::unwrap_used)]
let config = std::env::var("DATABASE_URL").unwrap();

// Suppress for a function
#[allow(clippy::too_many_arguments)]
fn build_query(a: i32, b: i32, c: i32, d: i32, e: i32, f: i32, g: i32, h: i32) -> String {
    // ...
}
```

Add a comment explaining why when suppressing:

```rust
// SAFETY: we validate the index before this call
#[allow(clippy::indexing_slicing)]
let item = slice[index];
```

---

## Clippy in VS Code

With rust-analyzer installed, Clippy runs automatically as you type (configurable). To use Clippy instead of just the compiler for in-editor diagnostics:

In `.vscode/settings.json`:
```json
{
    "rust-analyzer.check.command": "clippy"
}
```

This replaces `cargo check` with `cargo clippy` for real-time error highlighting.

---

## Recommended CI Configuration

```bash
cargo clippy --all-targets --all-features -- -D warnings
```

- `--all-targets`: checks tests, benches, and examples too
- `--all-features`: checks all feature flag combinations
- `-D warnings`: fails if any lint fires

---

## What's Next?

With Clippy catching logic errors and bad patterns, the next step is rustfmt — ensuring your code is consistently formatted so that style debates never slow down code review.

[← Previous: Version Control](./04-version-control.md) | [Back to README](./README.md) | [Next: Code Formatting →](./06-formatting.md)
