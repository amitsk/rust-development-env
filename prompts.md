
* Generate a tutorial on setting up a Rust development environment using
the details in this file. The audience for the tutorial are students or folks learning programming with some experience in writing code, who may have JavaScript or Python background. Create this as a Github project with a README that has a table of contents and individual chapters. Create navigation links in each document.
* Tutorial on setting up a Rust Development environment
** Topics
*** Introduction
    **** Background. Not a Rust tutorial. Provide links to popular Rust resources: The Rust Book (https://doc.rust-lang.org/book/), Rustlings (https://github.com/rust-lang/rustlings), Rust by Example (https://doc.rust-lang.org/rust-by-example/), Rust by Practice (https://practice.course.rs/)
    **** Explain what Rust is and its key properties: memory safety without GC, ownership system, zero-cost abstractions, fearless concurrency
    **** Where Rust is used: Linux kernel, Android, Windows, web backends (Discord, Cloudflare), WebAssembly, CLI tools (ripgrep, exa, bat), embedded
    **** Explain basic software engineering best practices like Version control, Linting, Code formatting, Unit Testing, CI/CD
    **** Set the context about the Rust ecosystem. Mention that modern tooling (Cargo, Clippy, rustfmt, sqlx, Axum) will be used. Links to each tool.
    **** Add a note that the tools mentioned are some of the popular modern choices and that there are many other excellent tools available (Diesel, SeaORM for databases; Actix-web, Rocket, Warp for web; log+env_logger for simpler logging; clap for CLI) - the ones covered provide a solid foundation.
    **** Explain how VSCode will be used with rust-analyzer. Point to https://github.com/microsoft/vscode and https://rust-analyzer.github.io
    **** Recommended VSCode extensions table: rust-analyzer, Even Better TOML, CodeLLDB, Error Lens, GitLens

*** Installation and Toolchains
    **** Explain rustup as the Rust toolchain installer and version manager (like nvm/pyenv). Point to https://rustup.rs
    **** Installing Rust: curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh for macOS/Linux, rustup-init.exe / winget for Windows
    **** Verifying installation: rustc --version, cargo --version, rustup --version
    **** Stable vs nightly vs beta toolchains. Table of channels. Use stable for everything unless you have a reason.
    **** Managing toolchains: rustup update, rustup toolchain list, rustup toolchain install, rustup default, cargo +nightly
    **** Pinning a toolchain per project with rust-toolchain.toml: channel, components
    **** Components: rustfmt, clippy, rust-analyzer, rust-src
        ***** rustup component add, rustup component list --installed
    **** Targets and cross-compilation: rustup target list, rustup target add
        ***** Common targets: wasm32-unknown-unknown, aarch64-apple-darwin, x86_64-unknown-linux-musl
        ***** cargo build --target

*** Cargo and Project Management
    **** Explain what Cargo is: Rust's official build system and package manager (no alternative - universal)
    **** cargo new (binary and library), cargo init
    **** Cargo.toml anatomy: [package], [dependencies], [dev-dependencies], [features], [[bin]], [profile.release]
        ***** Version specifiers: "1", "1.0.100", "=1.0.100", "*"
        ***** Feature flags: tokio = { version = "1", features = ["full"] }
        ***** Annotated Cargo.toml example with serde, tokio, axum, rstest
    **** Adding dependencies: cargo add, cargo add --features, cargo add --dev, cargo remove
    **** Finding crates: crates.io, lib.rs, docs.rs
    **** Common cargo commands: build, build --release, run, run -- args, check, test, clippy, fmt, fmt --check, doc, doc --open, clean, update
        ***** cargo check is the fastest way to verify code compiles
    **** Cargo.lock: commit for applications, add to .gitignore for libraries
    **** Workspaces: [workspace] in root Cargo.toml, members, resolver = "2", [workspace.dependencies]
        ***** Member Cargo.toml using workspace.dependencies
        ***** Benefits: single cargo test, deduplication, shared target/
    **** cargo-watch: cargo watch -x run, -x test, chain commands
    **** Cargo aliases in .cargo/config.toml

*** Version Control
    **** Explain what is version control. Benefits of version control.
    **** Very short explainer about git. cargo new automatically runs git init.
    **** Show a comprehensive .gitignore for Rust: /target (can be 1-5 GB), .env, editor files, OS files, criterion/
    **** Cargo.lock policy: commit for applications/binaries, gitignore for library crates
    **** GitHub: creating a repository, git remote add origin, git push. GitHub CLI (gh repo create).

*** Linting with Clippy
    **** Explain linting in the Rust context. Clippy goes beyond the compiler.
    **** Clippy: Rust's official linter, ships with rustup. Point to https://github.com/rust-lang/rust-clippy
    **** Running: cargo clippy, cargo clippy -- -D warnings, cargo clippy --all-targets --all-features
    **** Lint categories: clippy::all, clippy::pedantic, clippy::nursery, clippy::cargo, clippy::restriction
        ***** Enabling pedantic: cargo clippy -- -D clippy::pedantic
    **** Common lints with before/after examples:
        ***** clippy::unwrap_used → .expect() or handle None
        ***** clippy::clone_on_ref_ptr → Arc::clone(&x) instead of x.clone()
        ***** clippy::needless_pass_by_value → borrow instead of taking ownership
        ***** clippy::match_wildcard_for_single_variants → exhaustive match
        ***** clippy::inefficient_to_string
    **** Configuring Clippy:
        ***** In Cargo.toml [lints.clippy] section (modern approach)
        ***** In .clippy.toml for lint configuration options (msrv, complexity thresholds)
    **** Suppressing lints: #[allow(clippy::...)] with explanatory comment
    **** VS Code: rust-analyzer.check.command = "clippy" for real-time Clippy diagnostics
    **** CI: cargo clippy --all-targets --all-features -- -D warnings

*** Code Formatting with rustfmt
    **** Explain what rustfmt does. One canonical Rust style - no debates.
    **** rustfmt ships with rustup. Point to https://github.com/rust-lang/rustfmt
    **** Running: cargo fmt, cargo fmt --check (CI), rustfmt src/main.rs
    **** What rustfmt handles: 4-space indentation, 100-char line width, brace style, import sorting, trailing commas
    **** Before/after example showing formatting of an unformatted function
    **** rustfmt.toml configuration: edition, max_width, imports_granularity, group_imports (StdExternalCrate)
    **** Import grouping: std → external crates → internal modules (separated by blank lines)
    **** VS Code integration: formatOnSave with rust-analyzer as default formatter
    **** Suppressing: #[rustfmt::skip] for generated code or intentionally formatted blocks
    **** CI: cargo fmt --check (fast, no compilation needed)

*** Testing
    **** Explain Rust's built-in test framework: no external library needed, cargo test
    **** Running tests: cargo test, cargo test pattern, cargo test -- --nocapture, --test-thread=1
    **** Unit tests: #[test], #[cfg(test)] module, use super::*
    **** Assertions: assert_eq!, assert_ne!, assert!, custom failure messages
    **** Testing errors and panics:
        ***** #[should_panic(expected = "...")]
        ***** Returning Result<()> from test functions - ? propagates as test failure
    **** Integration tests in tests/ directory: separate crates, test public API only
    **** Doc tests: code examples in /// comments are compiled and run by cargo test
    **** Test organization: nested mod structure mirroring the code being tested
    **** rstest for parameterized tests (https://github.com/la10736/rstest):
        ***** #[rstest] with #[case] for table-driven tests
        ***** #[fixture] for reusable test setup
    **** Async tests with #[tokio::test]
    **** Code coverage: cargo-tarpaulin - HTML report, --fail-under threshold

*** Error Handling
    **** Explain Rust's error handling philosophy: errors are values, no exceptions
    **** Result<T, E> enum: Ok(T) and Err(E)
    **** The ? operator: propagates Err, unwraps Ok, requires From conversion
    **** Custom error types manually: Debug, Display, std::error::Error, From impl
    **** thiserror (https://github.com/dtolnay/thiserror): derive macro for libraries
        ***** #[derive(Debug, Error)]
        ***** #[error("message {0}")] for Display
        ***** #[from] for automatic From conversions
        ***** Named fields in error messages: #[error("db error: {message} (code: {code})")]
    **** anyhow (https://github.com/dtolnay/anyhow): ergonomic errors for applications
        ***** anyhow::Result<T> = Result<T, anyhow::Error>
        ***** .context("message")? and .with_context(|| format!(...))? for error chains
        ***** anyhow!, bail!, ensure! macros
        ***** Error chain display: "Error: ...\n\nCaused by:\n    ..."
        ***** Downcasting with e.downcast_ref::<SomeError>()
    **** thiserror vs anyhow comparison table: library vs application, typed vs opaque
    **** Combined pattern: thiserror in domain layer, anyhow in application layer
    **** Error handling in main(): fn main() -> Result<()>

*** Logging
    **** Explain logging in Rust: facade/backend separation
    **** The log crate (https://crates.io/crates/log): standard logging facade for libraries
        ***** Five levels: trace!, debug!, info!, warn!, error!
        ***** Calls are no-ops without a backend initialized
    **** env_logger (https://crates.io/crates/env_logger): simple stderr backend
        ***** env_logger::init() in main()
        ***** RUST_LOG=info, RUST_LOG=my_app=debug, RUST_LOG=my_app::db=trace
        ***** Builder API: filter_level, filter_module, format_timestamp_secs
        ***** Best for: CLI tools, simple services
    **** The tracing ecosystem (https://github.com/tokio-rs/tracing): structured async logging
        ***** tracing crate: trace!, debug!, info!, warn!, error! with structured fields
        ***** tracing-subscriber: fmt() with env_filter, json format
        ***** Structured fields: info!(user_id, "Processing user")
        ***** #[instrument] macro: automatic span for function, arguments as fields
            ****** skip() for large/sensitive arguments
        ***** Manual spans: info_span!, .instrument()
        ***** JSON output: .json() sink for log aggregation (Datadog, CloudWatch, Loki)
        ***** Routing log crate output through tracing with tracing-log::LogTracer
        ***** Best for: async services, Axum APIs, microservices
    **** Comparison table: log+env_logger vs tracing
    **** Recommendation: tracing for async/Axum, env_logger for simple CLIs, log facade for libraries
    **** Full setup example for an Axum service with tracing_subscriber::registry()

*** Database with sqlx
    **** Explain database access in Rust: raw drivers, query builders, ORMs
    **** Brief mention of Diesel and SeaORM as alternatives
    **** sqlx (https://github.com/launchbadge/sqlx): async, compile-time verified SQL
        ***** Supports PostgreSQL, MySQL, SQLite
        ***** Feature flags: sqlite/postgres, runtime-tokio-native-tls, macros
    **** Connecting: SqlitePool::connect(&url), PgPool, PgPoolOptions for pool limits
        ***** max_connections, min_connections, acquire_timeout
        ***** Pool clones cheaply (Arc internally)
    **** sqlx::query_as! macro: maps rows to a struct, verifies SQL at compile time
        ***** fetch_optional (0 or 1), fetch_one (exactly 1), fetch_all, fetch (stream)
        ***** Struct must derive sqlx::FromRow
    **** sqlx::query! for INSERT/UPDATE/DELETE, .execute()
    **** sqlx::query_scalar! for RETURNING id
    **** sqlx::query (no !) for dynamic SQL at runtime
    **** Full CRUD example: users table with id, name, email
    **** Transactions: pool.begin(), tx.commit(), automatic rollback on drop
    **** Migrations with sqlx-cli:
        ***** cargo install sqlx-cli
        ***** sqlx database create, sqlx migrate add, sqlx migrate run, sqlx migrate revert
        ***** Migration files are plain SQL
        ***** sqlx::migrate!("./migrations").run(&pool).await? in main()
    **** Offline mode for CI:
        ***** cargo sqlx prepare → creates .sqlx/ directory, commit to version control
        ***** SQLX_OFFLINE=true in CI env

*** Web APIs with Axum
    **** Explain the Rust web framework landscape: Actix-web, Rocket, Warp, Axum
    **** Axum (https://github.com/tokio-rs/axum): Tokio team, built on Tower + Hyper
        ***** Type-safe extractors and composable Tower middleware
    **** Installation: axum, tokio --features full, serde --features derive, serde_json
    **** Minimal server: Router::new(), route(), axum::serve(), TcpListener::bind()
    **** Routing: get, post, put, delete, multiple methods per route
    **** Extractors:
        ***** Path: Path(id): Path<u64>, multiple params Path((u64, u64))
        ***** Query: Query(params): Query<Pagination> with #[derive(Deserialize)]
        ***** Json: Json(payload): Json<CreateUser> - auto 422 on invalid JSON
        ***** State: State(state): State<AppState> - shared database pool, config
    **** Response types: &str, StatusCode, (StatusCode, Json<T>), custom with headers
    **** Error handling: impl IntoResponse for ApiError, return Result<_, ApiError>
    **** Middleware with Tower layers:
        ***** tower-http TraceLayer for request/response logging
        ***** tower-http CorsLayer
        ***** tower TimeoutLayer
    **** Complete CRUD API example: users with list, get, create, delete, State<SqlitePool>
    **** Testing Axum with tower::ServiceExt::oneshot() - no HTTP server needed

*** CI/CD
    **** Explain what is CI/CD. Benefits of automated checks on every push.
    **** GitHub Actions: .github/workflows/ci.yml
    **** Complete CI workflow:
        ***** on: push to main + pull_request
        ***** dtolnay/rust-toolchain@stable with components: clippy, rustfmt
        ***** Swatinem/rust-cache@v2 for cargo registry + target/ caching
        ***** cargo fmt --check
        ***** cargo clippy --all-targets --all-features -- -D warnings
        ***** cargo test --all-features
        ***** cargo-audit for security vulnerability scanning (RustSec advisory DB)
        ***** SQLX_OFFLINE: true env var
    **** Matrix testing: multiple Rust versions (stable, beta, MSRV), multiple OS
    **** Cross-platform matrix: ubuntu-latest, macos-latest, windows-latest
    **** Code coverage with cargo-tarpaulin + Codecov
    **** Dependabot for automated dependency updates: cargo + github-actions
    **** Release automation on tags: build for multiple targets (musl, arm64, windows)
        ***** dtolnay/rust-toolchain with targets, cargo build --release --target
        ***** upload-artifact + softprops/action-gh-release with generate_release_notes
    **** rust-toolchain.toml pins the version for both local dev and CI

*** LLMs and AI-Powered Development
    **** Explain how AI tools help Rust developers: borrow checker, lifetimes, async patterns
    **** rust-analyzer as the essential foundation - set up first
    **** Claude Code (https://claude.ai/claude-code): CLI tool, aware of entire project
        ***** Practical use: explaining compiler errors, generating boilerplate, idiomatic rewrites
        ***** cargo add @anthropic-ai/claude-code (npm install -g)
    **** GitHub Copilot (https://github.com/features/copilot): inline completions in VS Code
        ***** Best for: repetitive patterns, match arms, From implementations, test cases
    **** Cursor (https://cursor.sh): AI-native VS Code fork
        ***** Cmd+K (edit selection), Cmd+L (codebase Q&A), Composer (multi-file changes)
        ***** Supports all VS Code extensions including rust-analyzer
    **** Practical prompts: borrow checker errors, generating test cases, ecosystem exploration, code review
    **** Calling the Anthropic API from Rust using reqwest + serde:
        ***** AnthropicRequest/AnthropicResponse structs with #[derive(Serialize, Deserialize)]
        ***** POST to https://api.anthropic.com/v1/messages with x-api-key + anthropic-version headers
        ***** Async handler with .json() serialization/deserialization
        ***** Model: claude-sonnet-4-6

*** Putting It All Together
    **** Walk through creating a complete Rust project from scratch: todo REST API
    **** Steps: cargo new, rust-toolchain.toml, cargo add all deps, sqlx-cli setup
    **** Project structure: src/main.rs, src/models.rs, src/error.rs, src/routes/
    **** Step-by-step implementation:
        ***** models.rs: Todo, CreateTodo, UpdateTodo with serde and sqlx::FromRow
        ***** error.rs: ApiError enum with thiserror, impl IntoResponse
        ***** routes/todos.rs: list, create, update, delete handlers with #[instrument]
        ***** routes/mod.rs: router assembly with with_state(pool)
        ***** main.rs: tracing init, SqlitePool::connect, migrate!, axum::serve
    **** Complete Cargo.toml with all dependencies
    **** Running locally: DATABASE_URL env var, cargo run, curl examples
    **** Full check sequence: cargo fmt --check, cargo clippy -- -D warnings, cargo test
    **** CI/CD: .github/workflows/ci.yml with SQLX_OFFLINE=true
    **** Pushing to GitHub with git remote add + git push or gh repo create
    **** Daily workflow: git pull, cargo check, cargo watch -x check, cargo test, cargo fmt, cargo clippy
    **** Summary table of all 14 tools covered
