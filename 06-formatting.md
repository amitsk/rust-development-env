# Chapter 6: Code Formatting with rustfmt

[← Previous: Linting with Clippy](./05-linting.md) | [Back to README](./README.md) | [Next: Testing →](./07-testing.md)

---

## What is rustfmt?

rustfmt is Rust's official code formatter. Like Clippy, it ships with rustup and is maintained by the Rust team. It enforces a single, canonical Rust style — there is no configuration for tabs vs spaces, brace placement, or line length debates. You run `cargo fmt` and the code is formatted correctly. Every Rust project uses it.

This matters for teams: code review focuses on logic, not style. It matters for individuals: you stop thinking about formatting entirely.

---

## Running rustfmt

```bash
# Format all files in the project
cargo fmt

# Check formatting without modifying files (for CI)
cargo fmt --check

# Format a specific file
rustfmt src/main.rs

# Show what would change without writing
cargo fmt -- --check
```

`cargo fmt --check` exits with a non-zero code if any file is not formatted, making it easy to fail a CI job.

---

## What rustfmt Does

rustfmt handles:

- **Indentation**: 4 spaces (always)
- **Line length**: wraps at 100 characters by default
- **Brace style**: opening brace on the same line as the declaration
- **Import organization**: groups and sorts `use` statements
- **Trailing commas**: added in multi-line contexts
- **Blank lines**: normalizes spacing between items
- **String formatting**: no changes (preserves string literals)

```rust
// Before formatting
fn greet(name:&str)->String{
    format!("Hello, {}!",name)
}

use std::io;
use std::fmt;

// After formatting
use std::fmt;
use std::io;

fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}
```

---

## Configuration with `rustfmt.toml`

The defaults are excellent. Most projects use zero configuration. When you do need to adjust:

```toml
# rustfmt.toml (in project root)
edition = "2021"          # Rust edition (default: 2015)
max_width = 100           # Line width (default: 100)
tab_spaces = 4            # Indentation (default: 4; don't change this)
newline_style = "Unix"    # LF vs CRLF

# Import organization
imports_granularity = "Module"  # Group imports by module
group_imports = "StdExternalCrate"  # std, then external, then crate

# Useful for codebases with many structs
struct_field_align_threshold = 20  # align field types up to this width
```

Common configuration for a production codebase:

```toml
# rustfmt.toml
edition = "2021"
imports_granularity = "Module"
group_imports = "StdExternalCrate"
```

---

## Import Grouping

With `group_imports = "StdExternalCrate"`, rustfmt organizes imports into three sections separated by blank lines:

```rust
// Standard library
use std::collections::HashMap;
use std::path::PathBuf;

// External crates
use anyhow::Result;
use serde::{Deserialize, Serialize};
use tokio::sync::RwLock;

// Internal modules
use crate::config::Config;
use crate::db::Database;
```

---

## Editor Integration

### VS Code

rust-analyzer formats on save automatically. In `.vscode/settings.json`:

```json
{
    "[rust]": {
        "editor.defaultFormatter": "rust-lang.rust-analyzer",
        "editor.formatOnSave": true
    }
}
```

With this in place, you never need to run `cargo fmt` manually — every save formats the file.

### Format on save globally

If you want format-on-save for Rust across all projects, add the above to your global VS Code settings.

---

## Suppressing Formatting

For generated code or intentionally formatted blocks, use `#[rustfmt::skip]`:

```rust
#[rustfmt::skip]
let matrix = [
    1, 0, 0,
    0, 1, 0,
    0, 0, 1,
];

// Or for an entire function
#[rustfmt::skip]
fn hand_formatted() {
    // rustfmt won't touch this
}
```

Use this sparingly — it usually signals that the code structure should be reconsidered.

---

## rustfmt in CI

```yaml
- name: Check formatting
  run: cargo fmt --check
```

This is a fast check (no compilation required) that should always be the first step in CI.

---

## What's Next?

With code quality tools in place — Clippy catching bugs and rustfmt ensuring consistency — the next step is testing. Rust's built-in test framework is powerful and requires no external dependencies.

[← Previous: Linting with Clippy](./05-linting.md) | [Back to README](./README.md) | [Next: Testing →](./07-testing.md)
