# case — Experimental Stackless Coroutines in Rust

> `case` is a personal experimental project that explores **stackless coroutines** in Rust by re-implementing a
> simplified async/await model from first principles.

This project exists purely for **educational and systems-level understanding purposes**.

Instead of relying on Rust’s async runtime, `case` demonstrates how:

- coroutines are represented as **state machines**
- suspension points become **explicit states**
- `await` is fundamentally just **polling**
- futures are simply **resumable computations**

No macros.  
No runtime frameworks.  
No executors.

Just mechanics.

---

## Table of Contents

- [Overview](#overview)
- [Goals](#goals)
- [Core Idea](#core-idea)
- [Architecture](#architecture)
- [Simplified Future Trait](#simplified-future-trait)
- [Coroutine Lowering](#coroutine-lowering)
- [State Machine Model](#state-machine-model)
- [Runtime Polling Lifecycle](#runtime-polling-lifecycle)
- [HTTP Client](#http-client)
- [coroutine / wait Syntax](#coroutine--wait-syntax)
- [Preprocessor](#preprocessor)
- [Error Handling](#error-handling)
- [Why Stackless](#why-stackless)
- [Future Extensions](#future-extensions)
- [Philosophy](#philosophy)

---

## Overview

`case` manually implements the transformation normally performed by Rust’s compiler when lowering `async/await`.

Specifically, this project builds:

- A simplified `Future` trait
- A minimal HTTP client (GET only)
- Stackless coroutines expressed as explicit state machines
- A custom `coroutine / wait` syntax
- A homemade preprocessor that lowers coroutines into futures

To keep the core ideas visible, the project deliberately:

- avoids generic abstractions
- avoids error handling (failures panic)
- avoids macros
- avoids production concerns

The objective is to expose the **mechanics behind async/await**.

---

## Goals

This project prioritizes clarity over completeness.

It demonstrates:

- how locals become struct fields
- how suspension becomes enum states
- how control flow becomes `poll()`
- how async is just cooperative resumption

---

## Core Idea

Modern async/await is not magic.

It is:

> **syntax sugar over compiler-generated state machines implementing `Future`.**

`case` performs this transformation manually.

You write coroutine-like code.

The preprocessor generates:

- a state enum
- a future struct
- a `poll()` implementation

Exactly what Rust does internally.

---

## Architecture

```mermaid
flowchart LR
    A[coroutine fn] --> B[Preprocessor]
    B --> C[State Machine Struct]
    C --> D[Future::poll]
    D -->|Pending| D
    D -->|Ready| E[Result]

    subgraph Runtime
        D
    end
```

# Simplified Future Trait

case defines its own minimal Future:

```rust
trait Future {
    type Output;
    fn poll(&mut self) -> Poll<Self::Output>;
}
```

# State Machine Model
