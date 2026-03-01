# Chapter 12: CI/CD

[← Previous: Web APIs with Axum](./11-axum.md) | [Back to README](./README.md) | [Next: LLMs and AI-Powered Development →](./13-llms.md)

---

## Why CI/CD for Rust?

Rust's compiler catches an enormous number of bugs, but there are things it doesn't check: Clippy lints, formatting consistency, security vulnerabilities in dependencies, and whether the code compiles for all platforms. CI/CD automates these checks on every push and pull request, before code reaches the main branch.

---

## GitHub Actions

GitHub Actions is the standard CI/CD platform for GitHub projects. Workflows are YAML files in `.github/workflows/`.

---

## A Complete CI Workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  CARGO_TERM_COLOR: always
  SQLX_OFFLINE: true  # use committed .sqlx/ cache instead of live DB

jobs:
  test:
    name: Test
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Install Rust
        uses: dtolnay/rust-toolchain@stable
        with:
          components: clippy, rustfmt

      - name: Cache dependencies
        uses: Swatinem/rust-cache@v2

      - name: Check formatting
        run: cargo fmt --check

      - name: Run Clippy
        run: cargo clippy --all-targets --all-features -- -D warnings

      - name: Run tests
        run: cargo test --all-features

      - name: Check for security vulnerabilities
        run: |
          cargo install cargo-audit --quiet
          cargo audit
```

### Key components

**`dtolnay/rust-toolchain@stable`** — installs the current stable Rust toolchain. The `dtolnay` action is the community standard; it handles caching and is more reliable than the official action.

**`Swatinem/rust-cache@v2`** — caches `~/.cargo/registry`, `~/.cargo/git`, and the `target/` directory. Without caching, Rust CI builds take 5-10 minutes for medium projects. With caching, repeated runs drop to 1-2 minutes.

**`cargo audit`** — checks your dependencies against the [RustSec Advisory Database](https://rustsec.org). Finds known CVEs and security vulnerabilities in your dependency tree.

---

## Testing Multiple Rust Versions

If you care about minimum supported Rust version (MSRV):

```yaml
jobs:
  test:
    strategy:
      matrix:
        rust: [stable, beta, "1.75.0"]  # current stable, next stable, minimum version
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Install Rust ${{ matrix.rust }}
        uses: dtolnay/rust-toolchain@master
        with:
          toolchain: ${{ matrix.rust }}

      - uses: Swatinem/rust-cache@v2

      - name: Run tests
        run: cargo test
```

---

## Testing on Multiple Platforms

```yaml
jobs:
  test:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    runs-on: ${{ matrix.os }}

    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
      - run: cargo test
```

Cross-platform testing catches Windows path separators, line-ending issues, and platform-specific behavior early.

---

## Code Coverage

```yaml
- name: Generate code coverage
  run: |
    cargo install cargo-tarpaulin --quiet
    cargo tarpaulin --out Xml --output-dir coverage/

- name: Upload coverage to Codecov
  uses: codecov/codecov-action@v4
  with:
    files: coverage/cobertura.xml
```

---

## Dependency Updates with Dependabot

Add `.github/dependabot.yml` to keep dependencies current:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "cargo"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10

  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

Dependabot opens pull requests when new versions of your Cargo dependencies are available. Combined with your CI workflow, you can merge updates confidently.

---

## Release Automation

Automatically build release binaries when you tag a release:

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags:
      - "v*"

jobs:
  build:
    strategy:
      matrix:
        include:
          - os: ubuntu-latest
            target: x86_64-unknown-linux-musl
            artifact: my-app-linux-x86_64
          - os: macos-latest
            target: aarch64-apple-darwin
            artifact: my-app-macos-arm64
          - os: windows-latest
            target: x86_64-pc-windows-msvc
            artifact: my-app-windows-x86_64.exe

    runs-on: ${{ matrix.os }}

    steps:
      - uses: actions/checkout@v4

      - uses: dtolnay/rust-toolchain@stable
        with:
          targets: ${{ matrix.target }}

      - uses: Swatinem/rust-cache@v2

      - name: Build release binary
        run: cargo build --release --target ${{ matrix.target }}

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: ${{ matrix.artifact }}
          path: target/${{ matrix.target }}/release/my-app*

  release:
    needs: build
    runs-on: ubuntu-latest
    permissions:
      contents: write

    steps:
      - uses: actions/download-artifact@v4

      - name: Create GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          files: "**/*"
          generate_release_notes: true
```

---

## The `rust-toolchain.toml` File

Pin the exact Rust version for your project. Place this in the project root:

```toml
# rust-toolchain.toml
[toolchain]
channel = "stable"
components = ["rustfmt", "clippy"]
```

When this file is present, GitHub Actions (and local development) automatically use the specified toolchain — no version drift between environments.

---

## What's Next?

With CI/CD automating your quality checks, the next chapter looks at AI-powered development tools — how to integrate LLMs into your Rust workflow to accelerate development.

[← Previous: Web APIs with Axum](./11-axum.md) | [Back to README](./README.md) | [Next: LLMs and AI-Powered Development →](./13-llms.md)
