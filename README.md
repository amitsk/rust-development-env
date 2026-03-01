# Rust Development Environment Setup Guide

A comprehensive guide for developers who want to set up a professional, modern Rust development environment from scratch. Whether you're coming from Python, JavaScript, or another language, this guide walks you through everything you need — toolchain management, linting, formatting, testing, databases, and web APIs.

## About This Guide

This is **not** a Rust language tutorial. It assumes you have some programming experience and are ready to set up a professional Rust environment.

If you need to learn the language itself, these are excellent resources:

- [The Rust Book](https://doc.rust-lang.org/book/) — the official, comprehensive guide, free online
- [Rustlings](https://github.com/rust-lang/rustlings) — small exercises to get used to Rust syntax
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/) — learn by reading annotated examples

What this guide **is**: a practical walkthrough of the professional tools, workflows, and practices that Rust developers use every day.

## What You'll Learn

- How to install Rust and manage toolchains with rustup
- How to use Cargo to manage projects and dependencies
- How to use Git for version control in Rust projects
- How to catch bugs early with Clippy, Rust's official linter
- How to format code consistently with rustfmt
- How to write unit, integration, and doc tests
- How to handle errors idiomatically with thiserror and anyhow
- How to add structured logging with tracing
- How to query databases safely with sqlx
- How to build REST APIs with Axum
- How to automate testing and builds with GitHub Actions CI/CD
- How to use AI tools to navigate Rust's learning curve
- How to bring all these tools together into a complete project

## Table of Contents

1. [Chapter 1: Introduction](./01-introduction.md)
   - What Rust is and why it matters
   - Software engineering best practices overview
   - The Rust ecosystem and tools we'll use

2. [Chapter 2: Installation & Toolchains](./02-installation.md)
   - Installing Rust with rustup
   - Stable vs nightly toolchains
   - Managing components and targets

3. [Chapter 3: Cargo and Project Management](./03-cargo.md)
   - Cargo as build system and package manager
   - Cargo.toml anatomy and dependency management
   - Workspaces for multi-crate projects

4. [Chapter 4: Version Control](./04-version-control.md)
   - Git for Rust projects
   - .gitignore patterns for Rust
   - When to commit Cargo.lock

5. [Chapter 5: Linting with Clippy](./05-linting.md)
   - What Clippy catches beyond the compiler
   - Running Clippy and configuring lint levels
   - Common lints with before/after examples

6. [Chapter 6: Code Formatting with rustfmt](./06-formatting.md)
   - Running rustfmt and checking in CI
   - rustfmt.toml configuration
   - Editor integration with rust-analyzer

7. [Chapter 7: Testing](./07-testing.md)
   - Unit tests, integration tests, and doc tests
   - Running and filtering tests with cargo test
   - Useful testing crates: rstest, mockall, fake

8. [Chapter 8: Error Handling](./08-error-handling.md)
   - Result<T, E> and the ? operator
   - Custom error types with thiserror
   - Ergonomic application errors with anyhow

9. [Chapter 9: Logging](./09-logging.md)
   - The log facade and env_logger for simple apps
   - The tracing ecosystem for async applications
   - Structured fields, spans, and JSON output

10. [Chapter 10: Database with sqlx](./10-database.md)
    - Async, compile-time verified SQL queries
    - Migrations with sqlx-cli
    - Full CRUD example with offline mode for CI

11. [Chapter 11: Web APIs with Axum](./11-axum.md)
    - Type-safe routing and extractors
    - JSON APIs with serde, shared state with Arc
    - Complete CRUD API backed by sqlx

12. [Chapter 12: CI/CD](./12-ci-cd.md)
    - GitHub Actions for Rust with cargo caching
    - Cross-platform matrix builds
    - Security scanning with cargo-audit

13. [Chapter 13: LLMs and AI-Powered Development](./13-llms.md)
    - How AI tools help with Rust's learning curve
    - Cursor, Claude Code, and GitHub Copilot
    - Practical prompts for borrow checker errors and lifetimes

14. [Chapter 14: Putting It All Together](./14-putting-it-together.md)
    - A complete tasks REST API from scratch
    - Full source: Axum + sqlx + tracing + thiserror
    - Daily workflow and next learning steps

## Prerequisites

- Basic programming experience in any language
- Comfort using a terminal/command line
- A computer running macOS, Linux, or Windows

## Getting Started

Start with [Chapter 1: Introduction](./01-introduction.md).

## Contributing

Found a mistake or want to suggest an improvement? Open an issue or pull request.

When contributing:
- Keep the tone accessible to developers new to Rust
- Test all code examples
- Follow the existing chapter structure

## License

This guide is released under the [MIT License](./LICENSE). You are free to use, share, and adapt it — just include attribution.
