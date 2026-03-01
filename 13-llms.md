# Chapter 13: LLMs and AI-Powered Development

[← Previous: CI/CD](./12-ci-cd.md) | [Back to README](./README.md) | [Next: Putting It All Together →](./14-putting-it-together.md)

---

## AI Tools for Rust Development

Rust's learning curve is steep — the compiler's error messages are excellent, but ownership, lifetimes, and the type system are genuinely different from other languages. AI tools have become valuable for Rust developers at all levels: explaining compiler errors, suggesting idiomatic patterns, and accelerating unfamiliar areas of the ecosystem.

---

## rust-analyzer

Before reaching for an AI tool, make sure you have [rust-analyzer](https://rust-analyzer.github.io) fully set up (covered in [Chapter 1](./01-introduction.md)). rust-analyzer provides:

- **Inline type annotations** — see inferred types without hovering
- **Go-to-definition** — jump to any function, trait, or type
- **Rename refactoring** — safely rename identifiers across the whole project
- **Code actions** — fix suggestions for common errors
- **Inline errors** — compiler errors appear next to the offending code

AI assistants supplement rust-analyzer; they don't replace it.

---

## Claude Code

[Claude Code](https://claude.ai/claude-code) is Anthropic's AI coding assistant, available as a CLI tool. It's aware of your entire project — not just the current file — which makes it effective for Rust tasks that span multiple modules.

```bash
# Install
npm install -g @anthropic-ai/claude-code

# Run in your project root
claude
```

Useful for Rust specifically:
- **Explaining compiler errors**: paste the error and ask "What is causing this lifetime error and how do I fix it?"
- **Generating boilerplate**: "Write a thiserror enum for database, network, and parse errors"
- **Idiomatic rewrites**: "Rewrite this loop to use iterators"
- **sqlx queries**: "Write a sqlx query to fetch all active users with their last login time"
- **Trait implementations**: "Implement Display and From<io::Error> for MyError"

---

## GitHub Copilot

[GitHub Copilot](https://github.com/features/copilot) integrates directly into VS Code and provides inline completions as you type. For Rust, it's most useful for:

- Completing repetitive patterns (match arms, From implementations, test cases)
- Suggesting function bodies from signatures
- Completing struct field initializations

Enable in VS Code via the GitHub Copilot extension. It's subscription-based but widely used by professional teams.

---

## Cursor

[Cursor](https://cursor.sh) is an AI-native code editor based on VS Code. It includes:

- **Cmd+K**: Edit a selection with a natural language instruction
- **Cmd+L**: Ask questions about your codebase
- **Composer**: Make changes across multiple files at once

Cursor supports all VS Code extensions, including rust-analyzer — so you get full Rust tooling alongside AI features. Many Rust developers find Cursor's codebase-aware chat more useful than single-file completion for complex refactoring tasks.

---

## Practical Patterns

### Understanding the borrow checker

When you hit a borrow checker error, describe it to an AI:

> "I'm getting 'cannot borrow `data` as mutable because it is also borrowed as immutable'. Here's my code: [paste code]. What's wrong and what's the idiomatic fix?"

The AI can often explain the rule being violated and suggest whether the fix is cloning, restructuring the code, or using `Arc<Mutex<T>>`.

### Generating test cases

> "Write rstest parameterized tests for this function that cover: empty input, single element, normal case, and overflow."

### Exploring the ecosystem

> "I need to parse a TOML config file in Rust. What are the most popular crates and what are their trade-offs?"

### Code review assistance

> "Review this Rust function for idiomatic style, performance issues, and potential panics."

---

## Calling LLM APIs from Rust

To integrate LLM capabilities into a Rust application:

```bash
cargo add reqwest --features json
cargo add serde --features derive
cargo add serde_json
cargo add tokio --features full
```

```rust
use reqwest::Client;
use serde::{Deserialize, Serialize};

#[derive(Serialize)]
struct Message {
    role: String,
    content: String,
}

#[derive(Serialize)]
struct AnthropicRequest {
    model: String,
    max_tokens: u32,
    messages: Vec<Message>,
}

#[derive(Deserialize, Debug)]
struct ContentBlock {
    text: String,
}

#[derive(Deserialize, Debug)]
struct AnthropicResponse {
    content: Vec<ContentBlock>,
}

async fn ask_claude(prompt: &str) -> anyhow::Result<String> {
    let client = Client::new();
    let api_key = std::env::var("ANTHROPIC_API_KEY")?;

    let request = AnthropicRequest {
        model: "claude-sonnet-4-6".to_string(),
        max_tokens: 1024,
        messages: vec![Message {
            role: "user".to_string(),
            content: prompt.to_string(),
        }],
    };

    let response: AnthropicResponse = client
        .post("https://api.anthropic.com/v1/messages")
        .header("x-api-key", &api_key)
        .header("anthropic-version", "2023-06-01")
        .header("content-type", "application/json")
        .json(&request)
        .send()
        .await?
        .error_for_status()?
        .json()
        .await?;

    Ok(response.content[0].text.clone())
}

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let response = ask_claude("Explain the Rust ownership model in one paragraph.").await?;
    println!("{}", response);
    Ok(())
}
```

---

## What's Next?

In the final chapter, we put everything together: creating a new Rust project from scratch and applying all the tools and practices from this guide.

[← Previous: CI/CD](./12-ci-cd.md) | [Back to README](./README.md) | [Next: Putting It All Together →](./14-putting-it-together.md)
