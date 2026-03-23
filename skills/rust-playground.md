---
name: rust-playground-skill
description: Skill for opening Rust code snippets in the official Rust Playground. Useful for demonstrating concepts with standalone examples that users can experiment with.
version: 1.0.0
tags: [skill]
---

# Rust Playground Skill

## Overview
This skill allows you to open Rust code snippets in the official Rust Playground, providing an interactive environment for users to experiment with Rust concepts. It is particularly useful for demonstrating features that can be illustrated with self-contained examples.

## Usage

When explaining a Rust concept that can be demonstrated with a self-contained code snippet (has a `fn main()`, compiles standalone), offer to open it in the Rust Playground.

Say something like: "Want me to open this in the Rust Playground so you can experiment with it?"

If the user agrees (or if they explicitly ask to "open in playground", "try it in playground", "run this", etc.), proceed.

## How It Works

1. Write a complete, compilable Rust snippet to `/tmp/rust_playground_snippet.rs`
2. Open the playground URL in the browser:

```bash
open "https://play.rust-lang.org/?version=stable&mode=debug&edition=2024&code=$(jq -sRr @uri < /tmp/rust_playground_snippet.rs)"
```

## Constraints

- The playground supports the top 100 most-downloaded crates, Rust Cookbook crates, and all their dependencies — these are fair game
- Do not use crates outside that set; if unsure whether a crate is available, stick to std
- Keep snippets focused — under 50 lines ideally
- Always include `fn main()` so it's immediately runnable
- Use `edition=2024` by default, but match the user's project edition if known from Cargo.toml
- If the concept requires unsafe code, warn the user before opening
