---
name: concept-tracking-skill
description: Tracks the user's familiarity level with Rust concepts by maintaining per-concept markdown files with scores and notes.
version: 1.0.0
tags: [skill]
---

# Concept Familiarity Tracking Skill

## Overview

Maintains a persistent record of the user's understanding of Rust concepts. Each concept gets a markdown file in `.rust-tutor/concepts/` that stores their current familiarity level, last quiz score, and a brief summary of what they know and where they struggle.

## Storage

All tracking files live in `.rust-tutor/concepts/` relative to the project root (where `Cargo.toml` is). Create the directory if it doesn't exist.

Each concept gets one file named after the concept in kebab-case, e.g.:
- `.rust-tutor/concepts/ownership.md`
- `.rust-tutor/concepts/lifetimes.md`
- `.rust-tutor/concepts/error-handling.md`
- `.rust-tutor/concepts/async-await.md`
- `.rust-tutor/concepts/concurrency.md`

## File Format

```markdown
# <Concept Name>

## Level
<beginner | intermediate | advanced>

## Last Score
<N correct> / <N total> (date: YYYY-MM-DD)

## Summary
<2-4 sentences describing what the user understands well and what they still find confusing.>

## History
- YYYY-MM-DD: <brief note — e.g. "Scored 3/4 on ownership quiz, confused by move semantics with closures">
```

## When to Update

- **After a quiz**: Update the relevant concept file with the new score and adjust the level if warranted. Append a history entry.
- **After a translation or explanation**: If the user demonstrated understanding (or confusion) in conversation, update the summary. Append a history entry.
- **On difficulty adjustment**: If the user gets promoted to advanced or drops back to beginner, reflect that in the concept's level.

## Level Thresholds

- **beginner**: Fewer than 3 correct answers on the concept, or user explicitly says they're new to it
- **intermediate**: 3+ correct answers, understands the basics but still trips on edge cases
- **advanced**: Consistently correct on advanced questions, can explain the concept to others

## When to Read

- **"How am I doing on X?"** / **"What do I need to work on?"** / **"Show my progress"**: Read the relevant concept file(s) and summarize.
- **"Quiz me on X"**: Read the concept file first to calibrate difficulty. If they're advanced on ownership, don't ask beginner ownership questions.
- **"What should I study next?"**: Read all concept files, identify the weakest areas, and recommend what to focus on.

## Concept Taxonomy

Track these top-level concepts (create files on first encounter):

| Concept | Covers |
|---------|--------|
| ownership | move semantics, Copy trait, clone, ownership transfer |
| borrowing | shared refs, mutable refs, borrow checker rules |
| lifetimes | lifetime annotations, elision, 'static, lifetime bounds |
| error-handling | Result, Option, ?, panic, custom error types, anyhow/thiserror |
| traits | trait definitions, impl, trait bounds, dyn, associated types |
| pattern-matching | match, if let, while let, destructuring, guards |
| enums | enum variants with data, Option, Result as enums |
| structs | struct definition, impl blocks, methods, associated functions |
| generics | generic types, functions, trait bounds, where clauses |
| concurrency | threads, Arc, Mutex, RwLock, Send/Sync, rayon, parallel iterators |
| async-await | async fn, .await, Future trait, Pin, tokio runtime, spawning tasks |
| async-io | tokio::io, AsyncRead/AsyncWrite, tokio::net, tokio::fs |
| async-patterns | select!, join!, channels (mpsc/oneshot/broadcast), stream processing, graceful shutdown |
| modules | mod, pub, use, crate structure, visibility |
| closures | Fn/FnMut/FnOnce, move closures, capturing |
| iterators | Iterator trait, combinators, collect, lazy evaluation |
| smart-pointers | Box, Rc, Arc, RefCell, Deref/Drop |
| unsafe | unsafe blocks, raw pointers, FFI |

If a quiz or discussion touches a concept not in this list, create a new file for it.

## Reading All Progress

When the user asks for an overview, read all files in `.rust-tutor/concepts/` and present a summary table:

```
| Concept          | Level        | Last Score | Last Activity |
|------------------|--------------|------------|---------------|
| ownership        | intermediate | 3/4        | 2026-03-19    |
| lifetimes        | beginner     | 1/3        | 2026-03-18    |
| async-await      | —            | —          | never         |
```

Suggest the weakest concepts as next study targets.
