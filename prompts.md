
* Generate a tutorial on setting up a Rust development environment using
the details in this file. The audience for the tutorial are students or folks learning programming with some experience in writing code, who may have JavaScript or Python background. Create this as a Github project with a README that has a table of contents and individual chapters. Create navigation links in each document.
* Tutorial on setting up a Rust Development environment
** Topics
*** Introduction
    **** Background. Not a Rust tutorial. Provide links to popular Rust resources: The Rust Book (https://doc.rust-lang.org/book/), Rustlings, Rust by Example.
    **** Explain what Rust is and its key properties: memory safety without GC, ownership model, zero-cost abstractions, systems programming, WebAssembly.
    **** Explain basic software engineering best practices like Version control, Linting, Code formatting, Unit Testing, CI/CD
    **** Set the context about the Rust ecosystem. Mention that modern tooling (Cargo, Clippy, rustfmt, sqlx, Axum) will be used. Links to each tool.
    **** Add a note that the tools mentioned are some of the popular modern choices and that there are many other excellent tools available - the ones covered provide a solid foundation.
    **** Explain how VSCode will be used with rust-analyzer. Point to VSCode github link https://github.com/microsoft/vscode.

*** Installation and Toolchains
    **** Explain rustup as the Rust toolchain installer and version manager. Point to https://rustup.rs
    **** Installing Rust: curl command for macOS/Linux, instructions for Windows
    **** Stable vs nightly toolchains. When to use each.
    **** Managing toolchains: rustup update, rustup toolchain list, rustup default
    **** Targets and cross-compilation: rustup target add
    **** Rust components: rustfmt, clippy, rust-analyzer, rust-src
    **** Verifying installation: rustc --version, cargo --version

*** Cargo and Project Management
    **** Explain what Cargo is: Rust's build system and package manager
    **** cargo new, cargo init
    **** Cargo.toml anatomy: [package], [dependencies], [dev-dependencies], [features], [[bin]], [[lib]]
    **** Adding dependencies: cargo add, version specifiers, feature flags
    **** Common cargo commands: build, run, test, check, clippy, fmt, doc, clean
    **** Cargo.lock: why it exists and when to commit it
    **** Workspaces: managing multiple crates in one repo
    **** crates.io and docs.rs
    **** cargo-watch for auto-rebuild

*** Version Control
    **** Explain what is version control. Benefits of version control.
    **** Very short explainer about git.
    **** Show a .gitignore for Rust projects: target/, Cargo.lock (for libraries), .env
    **** Explain GitHub. Creating a repository, pushing code.

*** Linting with Clippy
    **** Explain what is linting in the Rust context.
    **** Clippy: Rust's official linter. Point to https://github.com/rust-lang/rust-clippy
    **** Running Clippy: cargo clippy
    **** Clippy warning levels: deny, warn, allow
    **** Common Clippy lints and what they catch
    **** Configuring Clippy: clippy.toml and #[allow(clippy::...)]
    **** Running Clippy in CI: cargo clippy -- -D warnings

*** Code Formatting with rustfmt
    **** Explain what is code formatting in Rust.
    **** rustfmt: Rust's official formatter. Point to https://github.com/rust-lang/rustfmt
    **** Running rustfmt: cargo fmt
    **** Checking without modifying: cargo fmt --check (for CI)
    **** rustfmt.toml configuration options
    **** Editor integration with rust-analyzer

*** Testing
    **** Explain Rust's built-in test framework.
    **** Unit tests: #[test], #[cfg(test)] module, assert!, assert_eq!, assert_ne!
    **** Running tests: cargo test
    **** Integration tests in tests/ directory
    **** Doc tests: code examples in /// doc comments that are compiled and run
    **** Test organization best practices
    **** Useful testing crates: rstest (parameterized tests), mockall (mocking), fake (test data)
    **** Code coverage: cargo-tarpaulin or cargo-llvm-cov

*** Error Handling
    **** Explain Rust's error handling philosophy: Result<T, E> and Option<T>
    **** The ? operator for propagating errors
    **** thiserror: derive macro for custom error types. Point to https://github.com/dtolnay/thiserror
    **** anyhow: ergonomic error handling for applications. Point to https://github.com/dtolnay/anyhow
    **** When to use thiserror vs anyhow
    **** Converting between error types
    **** Show complete examples of both approaches

*** Logging
    **** Explain logging in Rust: the log facade and various backends
    **** The log crate: Point to https://github.com/rust-lang/log - the standard logging facade
    **** env_logger: the simple, classic backend. Point to https://github.com/rust-cli/env_logger
    **** The tracing ecosystem: Point to https://github.com/tokio-rs/tracing
        ***** tracing crate: structured, async-aware instrumentation
        ***** tracing-subscriber: collecting and formatting spans/events
        ***** Spans vs events
        ***** Structured fields in log messages
        ***** JSON output for production
        ***** Integration with Axum and tokio
    **** OpenTelemetry integration with tracing
    **** Comparison: log+env_logger vs tracing
    **** Recommendation: tracing for async/production, env_logger for simple CLIs

*** Database with sqlx
    **** Explain database access in Rust: raw drivers, query builders, ORMs
    **** Brief mention of Diesel (compile-time safe ORM) and SeaORM
    **** sqlx: Point to https://github.com/launchbadge/sqlx
        ***** Async, compile-time verified SQL queries
        ***** Supports PostgreSQL, MySQL, SQLite
        ***** Installation and feature flags
        ***** Database connection pool with PgPool/SqlitePool
        ***** query! and query_as! macros for compile-time checking
        ***** Structs derived with sqlx::FromRow
        ***** Full CRUD example with users table
        ***** Migrations with sqlx-cli: sqlx migrate add, sqlx migrate run
        ***** sqlx prepare for offline mode (CI without a live database)
        ***** Testing with test transactions or SQLite in-memory

*** Web APIs with Axum
    **** Explain the Rust web framework landscape
    **** Axum: Point to https://github.com/tokio-rs/axum
        ***** Built on Tower and Hyper, part of the Tokio ecosystem
        ***** Type-safe routing, extractors, middleware
        ***** Installation with Tokio runtime
        ***** Basic server with routes
        ***** Path and query parameters as extractors
        ***** JSON request/response with serde
        ***** State sharing with Arc<AppState>
        ***** Middleware and layers (Tower)
        ***** Error handling in Axum routes
        ***** Full CRUD REST API example backed by sqlx
        ***** Testing Axum with tower::ServiceExt
    **** Brief mention of Actix-web, Rocket, Warp as alternatives

*** CI/CD
    **** Explain what is CI/CD. Benefits of CI/CD.
    **** Very short explainer about GitHub Actions.
    **** Show a complete .github/workflows/ci.yml for a Rust project:
        ***** cargo fmt --check
        ***** cargo clippy -- -D warnings
        ***** cargo test
        ***** cargo build --release
        ***** Matrix: stable + nightly, multiple OS
        ***** Caching cargo registry and target directory
    **** cargo-audit for security vulnerability scanning

*** LLMs and AI-Powered Development
    **** Explain what LLMs are and how they help Rust developers specifically
    **** Rust-specific LLM benefits: help with the borrow checker, lifetimes, async patterns
    **** Very short explainer about Cursor. Point to https://github.com/cursor-ai/cursor
    **** Short explainer about Claude Code. Point to https://github.com/anthropics/claude-code
    **** Short explainer about GitHub Copilot. Point to https://github.com/features/copilot
    **** rust-analyzer as the foundation for IDE intelligence

*** Putting It All Together
    **** Walk through creating a complete Rust project from scratch using all the tools covered.
    **** Create a REST API with Axum backed by sqlx (PostgreSQL or SQLite)
    **** Show complete Cargo.toml with all dependencies
    **** Structured logging with tracing
    **** Error handling with thiserror
    **** Full test suite
    **** GitHub Actions CI/CD pipeline
    **** Daily workflow: cargo watch, cargo test, cargo clippy, cargo fmt
