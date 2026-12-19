+++
date = '2026-11-12T01:04:44Z'
draft = false 
title = 'Learning Rust Introduction'
tags = ['Learn', 'Rust']
+++

# Rust Mastery Course: From Fundamentals to Networked Systems

## How the Course Works

The course has six phases. Each module covers three things: **Rust concepts**, **DSA practice** that uses those concepts, and a **project** with clear completion criteria. You won't move on until the project works, has tests, and passes `cargo clippy` with no warnings.

For each module, I'll explain the concepts with examples and give you exercises.

**Core resources to keep alongside this course:** _The Rust Programming Language_ ("the Book"), _Rust by Example_, Rustlings (small exercises), and the standard library docs at doc.rust-lang.org/std. Later on, add _Learning Rust With Entirely Too Many Linked Lists_, _Rust for Rustaceans_, _Rust Atomics and Locks_, and _Zero to Production in Rust_.

---

## Phase 0: Setup (1–2 days)

Install the toolchain with `rustup`. Learn the basic `cargo` commands: `new`, `build`, `run`, `test`, `check`, and `doc`. Set up `rust-analyzer` in your editor, and make `rustfmt` and `clippy` part of your normal workflow. Get in the habit of reading compiler errors carefully. Rust's compiler is the best teacher you'll have.

---

## Phase 1: Foundations (Weeks 1–3)

| Module                                | Rust Concepts                                                                                               | DSA Practice                                                      | Project                                                   |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------- |
| **1. Syntax & Basics**                | Variables, mutability, shadowing, scalar/compound types, control flow, functions, expressions vs statements | Arrays, linear search, binary search                              | Number-guessing game + unit converter CLI                 |
| **2. Ownership & Borrowing** ⭐       | Ownership rules, move vs copy, references, `&` vs `&mut`, slices, `String` vs `&str`                        | Two pointers, string reversal, palindrome check, sliding window   | Word frequency counter that reads a text file             |
| **3. Structs, Enums & Errors**        | Structs, methods, enums with data, `match`, `if let`, `Option`, `Result`, the `?` operator                  | Stack and queue using `Vec`/`VecDeque`, balanced-brackets checker | Todo CLI that saves to a file and handles errors properly |
| **4. Collections, Modules & Testing** | `Vec`, `HashMap`, `HashSet`, `BTreeMap`, modules, visibility, crates, unit/integration tests, doc tests     | Two-sum, group anagrams, top-K frequent elements                  | Inventory manager library with a full test suite          |

Module 2 is the most important one in the whole course. Ownership is what makes Rust different from every language you already know, so we'll spend extra time here.

---

## Phase 2: Core Abstractions + Data Structures (Weeks 4–7)

| Module                      | Rust Concepts                                                                                                                                                     | DSA Practice                                                                                            | Project                                          |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| **5. Generics & Traits**    | Generics, trait bounds, `impl Trait`, `derive`, standard traits (`Debug`, `Display`, `Clone`, `PartialEq`, `Ord`, `From`/`Into`, `Default`), operator overloading | Generic `Stack<T>`, `Queue<T>`, binary heap from scratch                                                | Generic `Matrix<T>` with `+` and `*` operators   |
| **6. Closures & Iterators** | `Fn`/`FnMut`/`FnOnce`, implementing `Iterator`, iterator adapters, laziness                                                                                       | Sorting algorithms written generically over `&mut [T] where T: Ord`: insertion, merge, quick, heap sort | Log file analyzer built from iterator chains     |
| **7. Smart Pointers**       | `Box`, `Rc`, `RefCell`, `Weak`, `Deref`, `Drop`, interior mutability                                                                                              | Singly linked list (`Box`), doubly linked list (`Rc<RefCell>`), binary search tree, trie                | Autocomplete engine using a trie                 |
| **8. Lifetimes & Graphs**   | Lifetime annotations, elision, structs that hold references, `thiserror`/`anyhow`                                                                                 | Adjacency-list graph, BFS, DFS, Dijkstra (`BinaryHeap`), topological sort, union-find                   | Route planner over a city map loaded from a file |

In Module 7 you'll find out why linked lists are famously hard in Rust. Working through that difficulty teaches you more about ownership than anything else in the course. In Module 8 you'll learn the **index/arena pattern**, which is the idiomatic way to build graphs in Rust.

---

## Phase 3: Small Projects (Weeks 8–11)

Each project is a cargo workspace with tests, docs, and a CLI built with `clap`.

1. **LRU Cache.** Build it twice: first with `HashMap` and `Rc<RefCell>` nodes, then with an index-based slab that avoids `Rc`. Make it generic over keys and values, then benchmark both versions with `criterion`.
2. **TinyURL Generator.** Implement base62 encoding, hashing with collision handling, and a `Storage` trait with in-memory and file-backed implementations. Validate input properly.
3. **Expression Calculator.** Write a tokenizer and a recursive-descent parser that produces an AST represented as enums, and support variables.
4. **Rate Limiter.** Implement token bucket and sliding window algorithms behind a shared trait.
5. **grep Clone.** Search files with regex, walk directories recursively, and add colored output.
6. **Persistent Key-Value Store.** Use a log-structured file format with `serde`, rebuild an in-memory index on startup, and implement log compaction.
7. **Bloom Filter + Consistent Hashing Ring.** These are probabilistic and distributed-systems building blocks you'll reuse later.

---

## Phase 4: Concurrency & Async (Weeks 12–15)

| Module             | Concepts                                                                                           | Project                                                             |
| ------------------ | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| **9. Threads**     | `thread::spawn`, scoped threads, `Arc`, `Mutex`, `RwLock`, `mpsc` channels, `Send`/`Sync`, `rayon` | A thread pool from scratch; a parallel file hasher                  |
| **10. Atomics**    | Atomic types, memory ordering, lock-free basics                                                    | A sharded concurrent LRU cache; an SPSC queue                       |
| **11. Async Rust** | Futures, `async`/`await`, the `tokio` runtime, tasks, `select!`, async channels, cancellation      | An async web crawler with a concurrency limit and politeness delays |

---

## Phase 5: Networking & Web (Weeks 16–22)

1. **TCP Chat Server.** Build it first with `std::net` and threads, then rewrite it with `tokio`. Add multiple rooms and graceful shutdown.
2. **HTTP/1.1 Server from Scratch.** Parse raw requests from a `TcpStream`, then add routing, static files, and your thread pool from Module 9.
3. **Redis Clone.** Implement the RESP protocol and the GET, SET, DEL, EXPIRE, and pub/sub commands on `tokio`.
4. **TinyURL as a Production Service.** Use `axum` + `sqlx` + PostgreSQL. Include migrations, password hashing with `argon2`, token auth, config loaded from environment variables (never hardcoded secrets), `tracing` for logging, integration tests, and a Dockerfile.
5. **Real-Time WebSocket App.** Build a collaborative todo board or chat with broadcast to connected clients.
6. **gRPC Microservice.** Use `tonic` and `protobuf`, and make it talk to your Redis clone.

---

## Phase 6: Expert Level (Week 23 onward)

| Module                 | Concepts                                                                                               | Project                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------- |
| **12. Advanced Types** | Associated types, GATs, `PhantomData`, the typestate pattern, trait objects vs generics, object safety | A type-safe state machine API (e.g., an HTTP request builder) |
| **13. Macros**         | `macro_rules!`, procedural derive macros with `syn`/`quote`                                            | A `#[derive(Builder)]` macro                                  |
| **14. Unsafe & FFI**   | Raw pointers, `unsafe` invariants, `Miri`, calling C code                                              | Your own `Vec<T>` (following the Rustonomicon)                |
| **15. Performance**    | Profiling, flamegraphs, reducing allocations, `criterion`                                              | Optimize one of your earlier projects and measure the results |

**Capstone (pick one):**

- A distributed KV store using the Raft consensus algorithm.
- A mini database with a B-tree storage engine and a SQL parser.
- A reverse proxy / load balancer with health checks.
- An interpreter for a small programming language.

---

## Your Weekly Rhythm

Aim for roughly 8–12 hours a week:

1. **Learn the concepts (~30%).** Read my lesson and the matching Book chapter.
2. **Practice with exercises and DSA problems (~30%).** Rustlings works well alongside Phases 1–2.
3. **Build the project (~40%).** Send me your code for review.

Expect to fight the borrow checker during the first month. That's normal, and once it clicks, Rust becomes very enjoyable to write.
