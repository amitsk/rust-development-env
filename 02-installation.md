# Chapter 2: Installation & Toolchains

[← Previous: Introduction](./01-introduction.md) | [Back to README](./README.md) | [Next: Cargo and Project Management →](./03-cargo.md)

---

## rustup — The Rust Toolchain Installer

[rustup](https://rustup.rs) is the official installer and version manager for Rust. It plays the same role as `nvm` for Node.js or `pyenv` for Python — it lets you install multiple Rust toolchains and switch between them.

Everything you need is installed through rustup: the compiler (`rustc`), the build system (`cargo`), the formatter (`rustfmt`), the linter (`clippy`), and the language server (`rust-analyzer`).

---

## Installing Rust

### macOS and Linux

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Follow the prompts. The installer modifies your shell profile to add `~/.cargo/bin` to your `PATH`. After installation, either restart your terminal or run:

```bash
source ~/.cargo/env
```

### Windows

Download and run `rustup-init.exe` from [rustup.rs](https://rustup.rs). Or use `winget`:

```powershell
winget install Rustlang.Rustup
```

Windows also requires the [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) (or a full Visual Studio installation) for the MSVC linker.

### Verify the Installation

```bash
rustc --version    # e.g. rustc 1.78.0 (9b00956e5 2024-04-29)
cargo --version    # e.g. cargo 1.78.0 (94ab26474 2024-03-31)
rustup --version   # e.g. rustup 1.27.1 (54dd3d00f 2024-04-24)
```

---

## Stable vs Nightly Toolchains

Rust releases follow a train model: a new stable release ships every six weeks.

| Channel | Description | Use case |
|---|---|---|
| **stable** | Latest official release | Production code, almost everything |
| **beta** | Next stable, in testing | Testing compatibility before it stabilizes |
| **nightly** | Built daily from the main branch | Unstable features, some tooling (miri, rustdoc options) |

**Use stable for everything unless you have a specific reason to use nightly.** A handful of crates or tools (like the `rocket` web framework historically, or the `miri` interpreter) require nightly features — they'll tell you in their documentation.

---

## Managing Toolchains

```bash
# Update all installed toolchains
rustup update

# See all installed toolchains
rustup toolchain list

# Install a specific toolchain
rustup toolchain install nightly

# Set the default toolchain
rustup default stable

# Use a different toolchain for a single command
cargo +nightly build
```

### Pinning a Toolchain Per Project

Create a `rust-toolchain.toml` file in your project root to specify the exact toolchain for everyone working on the project:

```toml
[toolchain]
channel = "stable"
# Or pin to a specific version:
# channel = "1.78.0"
components = ["rustfmt", "clippy", "rust-analyzer"]
```

When this file is present, `cargo` and `rustup` automatically use the specified toolchain — no manual switching needed.

---

## Components

Rust components are additional tools that ship with rustup:

```bash
# Install essential components (usually pre-installed)
rustup component add rustfmt       # code formatter
rustup component add clippy        # linter
rustup component add rust-analyzer # language server for your editor
rustup component add rust-src      # Rust source code (needed by some IDE features)

# See what's installed
rustup component list --installed
```

Most components are installed automatically with the default profile. If you installed with `--profile minimal`, you may need to add them manually.

---

## Targets and Cross-Compilation

A **target** is a combination of CPU architecture, OS, and ABI that Rust can compile for. Your default target is your current machine (`x86_64-unknown-linux-gnu` on 64-bit Linux, for example).

```bash
# See all available targets
rustup target list

# Add a target
rustup target add wasm32-unknown-unknown    # compile to WebAssembly
rustup target add aarch64-apple-darwin      # compile for Apple Silicon Mac
rustup target add x86_64-unknown-linux-musl # statically linked Linux binary

# Build for a different target
cargo build --target wasm32-unknown-unknown
cargo build --target x86_64-unknown-linux-musl --release
```

Cross-compilation is common in Rust for building:
- **WebAssembly** — run Rust in the browser or in serverless edge runtimes
- **Linux static binaries** — via the musl target, single-binary deploys with no runtime dependencies
- **Embedded systems** — `thumbv7em-none-eabihf` and similar bare-metal targets

---

## Updating Rust

```bash
rustup update
```

That's the only command you need. It updates all installed toolchains, components, and rustup itself. Rust releases every six weeks and updating is safe — there are very few breaking changes between stable releases.

---

## What's Next?

With Rust installed, the next step is understanding Cargo — the build system and package manager that you'll use for every single Rust project.

[← Previous: Introduction](./01-introduction.md) | [Back to README](./README.md) | [Next: Cargo and Project Management →](./03-cargo.md)
