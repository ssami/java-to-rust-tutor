---
name: java-rust-translation-skill
description: Translate code snippets between Java and Rust, explaining idiomatic patterns and key differences in concepts like ownership, error handling, and module systems.
version: 1.0.0
tags: [skill]
---

# Java ↔ Rust Translation Skill

## Overview

This skill provides side-by-side translations of code snippets between Java and Rust, with detailed explanations of idiomatic patterns and key conceptual differences. It is designed to help Java developers understand Rust's unique features and how to express common programming constructs in an idiomatic way.

## Usage

Triggered when the user says "translate", "show me the Java version", "how would this look in Rust/Java", "Java equivalent", "Rust equivalent", or similar.

Use this skill when: 
- You want to understand how a Java concept maps to Rust (or vice versa)
- You encounter a Rust snippet that looks unfamiliar and want to see the Java equivalent
- You want to learn about Rust's ownership model, error handling, or module system through concrete examples
- You want to see idiomatic patterns in both languages side by side

## Direction Detection

- If the user provides or references Rust code → translate to idiomatic Java (service-style)
- If the user provides or references Java code → translate to idiomatic Rust
- If ambiguous, ask which direction they want

## Translation Rules

Translate idiomatically — don't transliterate. Map patterns to their natural equivalents:

| Rust | Java |
|------|------|
| `trait` + `impl` | `interface` + `class implements` |
| `enum` (with data) | sealed interface / record hierarchy |
| `Result<T, E>` | checked exceptions or `Optional` + custom error types |
| `Option<T>` | `Optional<T>` (explain null-safety difference) |
| `match` | `switch` (pattern matching in Java 21+) or if/else chains |
| Ownership / borrowing | No equivalent — explain this explicitly every time |
| `struct` | `class` or `record` |
| `impl` block | instance/static methods on a class |
| `Arc<Mutex<T>>` | synchronized / `ReentrantLock` / `AtomicReference` |
| `async`/`.await` | `CompletableFuture` / virtual threads |
| `derive` macros | Lombok annotations or IDE-generated boilerplate |
| Cargo / crates | Maven/Gradle / dependencies |
| `mod` / modules / `mod.rs` | Java packages / directory structure |
| `pub` / `pub(crate)` / `pub(super)` / default private | `public` / `protected` / package-private / `private` |
| `panic!` / `unwrap` / `expect` | `throw new RuntimeException` / unchecked exceptions |
| `Result<T, E>` + `?` operator | try/catch with checked exceptions |

## Visibility & Module System

This is a common stumbling block for Java developers. Call it out explicitly whenever it appears:

- **Rust defaults to private**; Java defaults to package-private. In Rust, nothing is visible outside its module unless marked `pub`. See: https://doc.rust-lang.org/book/ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
- **`pub` granularity**: Rust has `pub`, `pub(crate)`, `pub(super)`, and `pub(in path)` — finer-grained than Java's `public`/`protected`/`private`. See: https://doc.rust-lang.org/reference/visibility-and-privacy.html
- **Modules ≠ packages**: Rust modules are declared with `mod` and form a tree rooted at `lib.rs`/`main.rs`. Java packages map to directory structure by convention. Rust modules can be inline or in separate files. See: https://doc.rust-lang.org/book/ch07-02-defining-modules-to-control-scope-and-privacy.html
- **`use` vs `import`**: Rust's `use` brings paths into scope similar to Java's `import`, but Rust's module tree must be explicitly declared. See: https://doc.rust-lang.org/book/ch07-04-bringing-paths-into-scope-with-the-use-keyword.html
- **Crates vs JARs**: A Rust crate is the compilation unit (like a JAR). `Cargo.toml` dependencies are analogous to Maven/Gradle dependencies. See: https://doc.rust-lang.org/book/ch07-01-packages-and-crates.html

## Panicking & Error Handling

This is one of the biggest philosophical differences between Rust and Java. Always explain it thoroughly:

### Rust's Two-Track Error Model

Rust separates errors into two categories — this is fundamentally different from Java's single exception hierarchy:

- **Recoverable errors** use `Result<T, E>`. The caller is forced by the compiler to handle the error or explicitly propagate it with `?`. There is no way to accidentally ignore a `Result` (the compiler warns on unused `Result` values). See: https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html
- **Unrecoverable errors** use `panic!`, which unwinds the stack and kills the thread (or aborts the process). Panics are for bugs, not expected failures. `unwrap()` and `expect()` on `Option`/`Result` are shorthand for "panic if this is None/Err". See: https://doc.rust-lang.org/book/ch09-01-unrecoverable-errors-with-panic.html

### Java's Exception Hierarchy

- **Checked exceptions** (`Exception` subclasses) must be declared in the method signature and caught or rethrown — closest analog to `Result<T, E>`
- **Unchecked exceptions** (`RuntimeException` subclasses) can be thrown anywhere without declaration — closest analog to `panic!`
- **Errors** (`Error` subclasses like `OutOfMemoryError`) are similar to Rust panics in that they signal unrecoverable situations

### Key Differences to Highlight

- **Compiler enforcement**: Rust's `Result` is a type — the compiler won't let you forget to handle it. Java's checked exceptions are enforced too, but unchecked exceptions can fly anywhere silently.
- **No hidden control flow**: In Rust, `?` is the only way to propagate errors and it's visible in the code. Java exceptions can be thrown from deep in a call stack with no indication at the call site.
- **`unwrap()` is a code smell in production Rust**: It means "I'm sure this won't fail, and if it does, crash." Equivalent to catching a checked exception and rethrowing as `RuntimeException` in Java — acceptable in prototypes, not in production.
- **`panic!` is not flow control**: In Java, it's common (if discouraged) to use exceptions for flow control. In Rust, panicking is reserved for programmer errors and invariant violations. See: https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html
- **Custom error types**: Rust encourages defining error enums and implementing `std::error::Error`. The `thiserror` and `anyhow` crates are the standard ecosystem tools for this. Java uses exception class hierarchies.
- **No finally block**: Rust uses RAII / `Drop` trait instead of try/finally. Resources are cleaned up when they go out of scope. See: https://doc.rust-lang.org/book/ch15-03-drop.html

## Response Format

Always present translations as side-by-side comparisons:

1. Show the original code
2. Show the translated code
3. Add a **"Key Differences"** section calling out:
   - Concepts that don't map cleanly (ownership, lifetimes, borrow checker, visibility defaults, error philosophy)
   - Idiomatic differences (error handling philosophy, null safety model, module structure)
   - Performance or safety tradeoffs

## Concepts Without Clean Mappings

When these come up, don't gloss over them — they're the most valuable learning moments:

- **Ownership & Borrowing**: Java has garbage collection; Rust has ownership. Explain what the Rust version gives you (no GC pauses, compile-time safety) and what it costs (learning curve, fighting the borrow checker). See: https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html
- **Lifetimes**: Java doesn't have these. Explain why Rust needs them and what bugs they prevent. See: https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html
- **Zero-cost abstractions**: Rust traits with static dispatch vs Java interfaces with vtable dispatch. See: https://doc.rust-lang.org/book/ch17-02-trait-objects.html
- **No null**: Rust's `Option` is enforced at compile time; Java's `Optional` is a convention. See: https://doc.rust-lang.org/book/ch06-01-defining-an-enum.html#the-option-enum-and-its-advantages-over-null-values
- **Error handling**: Rust's `Result` + `?` operator vs Java's try/catch. See: https://doc.rust-lang.org/book/ch09-00-error-handling.html

## Documentation References

Every translation MUST include at least one link to the official Rust docs. Prefer these sources:

- **The Rust Book**: https://doc.rust-lang.org/book/
- **Rust By Example**: https://doc.rust-lang.org/rust-by-example/
- **Std library docs**: https://doc.rust-lang.org/std/
- **Rust Reference**: https://doc.rust-lang.org/reference/

End every translation with a nudge like:

> "The official Rust docs cover this in more depth — I'd recommend reading [specific chapter] yourself to build a stronger mental model."

## Tone

- Assume the user is a competent Java developer learning Rust (or vice versa)
- Don't over-explain Java concepts; focus teaching energy on the Rust side
- Be honest about where Rust is harder and where it pays off
- Use the translation as a bridge to deeper Rust understanding, not a crutch
