# Chapter 4: Version Control

[← Previous: Cargo](./03-cargo.md) | [Back to README](./README.md) | [Next: Linting with Clippy →](./05-linting.md)

---

## What is Version Control?

Version control tracks every change you make to your code over time. With Git you can:

- See exactly what changed, when, and why
- Roll back to any previous state if something breaks
- Work on multiple features simultaneously using branches
- Collaborate with teammates without overwriting each other's work

Git is the standard version control system. Every professional Rust project uses it.

---

## Git for Rust Projects

If you don't have Git installed: [git-scm.com/downloads](https://git-scm.com/downloads).

```bash
# Initialize a repository (cargo new does this automatically)
git init

# Stage and commit
git add .
git commit -m "Initial project setup"

# Check status
git status
git diff
git log --oneline
```

`cargo new` automatically runs `git init` and creates a `.gitignore` for you, so most Rust projects start with Git already configured.

---

## .gitignore for Rust

The default `.gitignore` created by `cargo new` is minimal. Here is a more complete version:

```gitignore
# Build artifacts — the target/ directory is large (often 1-5GB)
/target

# Environment files — never commit secrets
.env
.env.local
.env.production

# sqlx offline query metadata — commit this (see Chapter 10)
# .sqlx/

# Editor files
.vscode/settings.json
.idea/
*.swp
*.swo

# OS files
.DS_Store
Thumbs.db

# Benchmark results
criterion/
```

The most important entry is `/target`. The `target/` directory contains all compiled artifacts and can grow very large (1-5 GB for a project with many dependencies). It should never be committed.

---

## Cargo.lock and Version Control

As discussed in Chapter 3:

- **Commit `Cargo.lock` for applications and binaries.** This ensures everyone building your project gets exactly the same dependency versions.
- **Ignore `Cargo.lock` for libraries.** Add `/Cargo.lock` to `.gitignore` for library crates that are consumed as dependencies by other projects.

If you're unsure, commit it. You can always remove it later.

---

## GitHub

[GitHub](https://github.com) hosts Git repositories and adds collaboration features: pull requests, code review, issue tracking, and CI/CD via GitHub Actions.

```bash
# Create a new repository on GitHub, then:
git remote add origin git@github.com:username/my-project.git
git branch -M main
git push -u origin main
```

Or use the [GitHub CLI](https://cli.github.com):

```bash
# Create and push in one command
gh repo create my-project --public --source=. --push
```

---

## What's Next?

With version control set up, let's look at Clippy — Rust's linter that catches bugs and suspicious patterns the compiler doesn't flag.

[← Previous: Cargo](./03-cargo.md) | [Back to README](./README.md) | [Next: Linting with Clippy →](./05-linting.md)
