+++
date = '2026-12-18T23:52:53Z'
draft = false
title = 'Learning Rust phase1 module 2'
tags = ['Learn', 'rust']
+++

# Module 2: Ownership and Borrowing

This is the most important module in the course. Ownership is the feature that makes Rust different from Java and every other mainstream language. If it feels uncomfortable at first, that's expected. Once it clicks, the rest of Rust gets much easier.

---

## 1. The Problem Ownership Solves

In Java, the **garbage collector** manages memory. You create objects freely, many variables can point to the same object, and the GC frees each object once nothing points to it anymore. This is convenient, but it has costs: GC pauses, extra memory use, and no compile-time protection against problems like two threads modifying the same object at once.

C and C++ make you free memory by hand, which leads to use-after-free, double-free, and memory leaks.

Rust takes a third approach. The compiler tracks who owns each piece of memory and frees it automatically when the owner goes out of scope. This happens at compile time, with no garbage collector and no runtime cost.

### Stack vs heap (quick refresher)

- **Stack:** fast, fixed-size values like `i32`, `bool`, `char`, and fixed-size arrays and tuples of those.
- **Heap:** data that can grow or whose size is only known at runtime, like `String` and `Vec<T>`.

A `String` is really a small struct on the stack (a pointer, a length, and a capacity) that points to the actual characters on the heap. Keep this picture in mind for what follows.

---

## 2. The Three Ownership Rules

1. Every value has exactly one **owner** (a variable).
2. There can only be one owner at a time.
3. When the owner goes out of scope, the value is **dropped** (freed).

```rust
fn main() {
    {
        let s = String::from("hello");   // s owns the heap data
        println!("{s}");
    }   // s goes out of scope → memory freed here, automatically
    // println!("{s}");  // error: s doesn't exist here
}
```

There's no `free()` call and no GC. The memory is freed exactly at the closing brace.

---

## 3. Move Semantics (the First Big Surprise for Java Developers)

In Java, this code gives you two references to the **same** object:

```java
String s1 = "hello";
String s2 = s1;          // both point to the same object
System.out.println(s1);  // fine
```

In Rust, assignment **moves** ownership:

```rust
let s1 = String::from("hello");
let s2 = s1;             // ownership MOVES from s1 to s2
println!("{s1}");        // ERROR E0382: borrow of moved value: `s1`
```

**Why?** If `s1` and `s2` both owned the heap data, both would try to free it when they went out of scope. That's a double-free bug. Rust prevents it by making `s1` invalid after the move. Only `s2` owns the data now.

### Moving into functions

Passing a value to a function moves it too:

```rust
fn consume(s: String) {
    println!("{s}");
}   // s dropped here

fn main() {
    let name = String::from("Ferris");
    consume(name);       // name moved into the function
    // println!("{name}"); // ERROR: name was moved
}
```

This is the biggest change from Java, where passing an object to a method never makes your variable unusable.

### `Copy` types: the exception

Simple stack-only types are **copied** instead of moved, because copying them is cheap and nothing needs freeing:

```rust
let a = 5;
let b = a;          // a is copied
println!("{a} {b}"); // fine, both valid
```

The `Copy` types include all integers, floats, `bool`, `char`, and tuples or arrays made only of `Copy` types. `String`, `Vec`, and most other heap-owning types are **not** `Copy`.

### `clone()`: explicit deep copy

If you really want two independent copies, ask for one:

```rust
let s1 = String::from("hello");
let s2 = s1.clone();       // deep copy of the heap data
println!("{s1} {s2}");     // fine
```

Rust makes expensive copies visible on purpose. A beginner habit to avoid is adding `.clone()` everywhere to quiet the compiler. It works, but it usually means you should be **borrowing** instead.

---

## 4. Borrowing: Using Data Without Owning It

Passing ownership back and forth would be tedious. Instead, you can **borrow** a value by passing a reference:

```rust
fn length(s: &String) -> usize {   // borrows, does not own
    s.len()
}   // nothing dropped; we never owned it

fn main() {
    let name = String::from("Ferris");
    let n = length(&name);          // lend it out
    println!("{name} has {n} chars"); // name still valid!
}
```

`&` creates an **immutable reference**. The function can read the data but not change it.

### Mutable borrowing

```rust
fn shout(s: &mut String) {
    s.push_str("!!!");
}

fn main() {
    let mut msg = String::from("hello");  // the variable must be mut
    shout(&mut msg);                      // lend it mutably
    println!("{msg}");                    // "hello!!!"
}
```

### The borrowing rules (memorize these)

At any given moment, you can have **either**:

- **any number of immutable references** (`&T`), **or**
- **exactly one mutable reference** (`&mut T`),

but **never both at the same time**. Also, references must always point to valid data.

Think of it as a read-write lock that the compiler checks: many readers or one writer.

```rust
let mut s = String::from("hi");

let r1 = &s;
let r2 = &s;           // fine: multiple readers
println!("{r1} {r2}");

let r3 = &mut s;       // fine: r1 and r2 are no longer used after this point
r3.push('!');
```

The compiler is smart about scope here. A borrow lasts only until the reference's **last use**, not until the end of the block. This feature is called _non-lexical lifetimes_ (NLL).

### Why the rules matter: an example you've seen in Java

```rust
let mut v = vec![1, 2, 3];
let first = &v[0];     // immutable borrow
v.push(4);             // ERROR E0502: mutable borrow while immutable borrow is active
println!("{first}");
```

`push` might need to reallocate the vector to a bigger memory block, which would leave `first` pointing at freed memory. In Java, the equivalent situation is modifying a list while iterating over it, which throws `ConcurrentModificationException` **at runtime**. Rust catches it **at compile time**.

These same rules also prevent data races between threads. We'll see that in Phase 4.

---

## 5. Dangling References Are Impossible

```rust
fn dangle() -> &String {          // ERROR E0106: missing lifetime specifier
    let s = String::from("hi");
    &s                            // s is dropped at the end of the function!
}
```

The returned reference would point to freed memory, so Rust refuses to compile it. The fix is to return the owned value instead, which moves ownership to the caller:

```rust
fn no_dangle() -> String {
    String::from("hi")
}
```

The word "lifetime" in that error message refers to how long a reference stays valid. The compiler usually works lifetimes out by itself. You'll write lifetime annotations by hand in Module 8.

---

## 6. Slices: Borrowing Part of a Collection

A **slice** is a reference to a contiguous part of a collection. It doesn't own anything.

### String slices: `&str`

```rust
let s = String::from("hello world");
let hello: &str = &s[0..5];
let world: &str = &s[6..];
```

Now you can understand Rust's two main string types:

| Type     | What it is                       | Java analogy                                  |
| -------- | -------------------------------- | --------------------------------------------- |
| `String` | Owned, growable, heap-allocated  | `StringBuilder`, but it owns its data         |
| `&str`   | A borrowed view into string data | A read-only window into someone else's string |

String literals like `"hello"` have type `&str`. They point to text stored inside your compiled program.

**Warning about indexing:** Rust strings are UTF-8, while Java's are UTF-16. You **cannot** write `s[0]` to get a character, because characters can be 1 to 4 bytes long. Use `s.chars()` to iterate over characters, or `s.bytes()` if you know the text is ASCII. Byte-range slicing like `&s[0..3]` panics if the range cuts a character in half.

### Array and Vec slices: `&[T]`

```rust
let v = vec![10, 20, 30, 40, 50];
let middle: &[i32] = &v[1..4];   // [20, 30, 40]
```

### Writing good function signatures

Prefer slices over references to the owned type:

```rust
fn count_vowels(s: &str) -> usize { ... }   // ✅ accepts &String AND &str
fn count_vowels(s: &String) -> usize { ... } // ❌ less flexible

fn sum(nums: &[i32]) -> i32 { ... }         // ✅ accepts &Vec, arrays, slices
fn sum(nums: &Vec<i32>) -> i32 { ... }      // ❌ less flexible
```

A `&String` converts to `&str` automatically (and a `&Vec<T>` to `&[T]`) through a feature called _deref coercion_.

---

## 7. The Decision Rule for Function Parameters

When you write a function, ask what it needs to do with the data:

| The function needs to...         | Take                   | Example                                  |
| -------------------------------- | ---------------------- | ---------------------------------------- |
| Only read it                     | `&T` / `&str` / `&[T]` | `fn print_report(data: &[i32])`          |
| Modify it in place               | `&mut T` / `&mut [T]`  | `fn sort(data: &mut [i32])`              |
| Keep it, store it, or consume it | `T` (by value)         | `fn add_user(db: &mut Db, name: String)` |

Default to `&T`. Move up to `&mut T` or `T` only when you need to.

---

## 8. Compiler Errors You'll Meet This Week

| Code  | Message                                                           | Usual fix                                                                     |
| ----- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| E0382 | use of moved value                                                | Borrow with `&` instead of moving, or `.clone()` if you truly need a copy     |
| E0499 | cannot borrow as mutable more than once                           | Restructure the code so the first `&mut` is finished before the second starts |
| E0502 | cannot borrow as mutable because it is also borrowed as immutable | Finish using the immutable reference before mutating                          |
| E0596 | cannot borrow as mutable                                          | Declare the variable with `let mut`                                           |
| E0106 | missing lifetime specifier                                        | Usually you're returning a reference to a local; return an owned value        |

You can run `rustc --explain E0502` to get a detailed explanation of any error code.

---

## Exercises

### Part A: Predict, then verify

For each snippet, decide whether it compiles **before** running it. If it doesn't compile, explain why and fix it without using `.clone()`.

```rust
// A1
let v = vec![1, 2, 3];
let w = v;
println!("{:?}", v);

// A2
let x = 42;
let y = x;
println!("{x} {y}");

// A3
let mut s = String::from("abc");
let r1 = &mut s;
let r2 = &mut s;
r1.push('d');
r2.push('e');

// A4
let mut s = String::from("abc");
let len = s.len();
s.push_str("def");
println!("{len} {s}");

// A5
fn takes(v: Vec<i32>) -> usize { v.len() }
let nums = vec![1, 2, 3];
let n = takes(nums);
println!("{n} {:?}", nums);
```

### Part B: DSA with borrowing (two pointers and sliding window)

Don't use built-in shortcuts like `.reverse()` or `.windows()` for these. The point is to practice the borrowing yourself.

1. **Reverse in place:** `fn reverse_in_place(arr: &mut [i32])`. Use two pointers and `arr.swap(i, j)`.
2. **Palindrome check:** `fn is_palindrome(s: &str) -> bool`, ignoring case and non-alphanumeric characters. `"A man, a plan, a canal: Panama"` should return `true`. Hint: collect the filtered characters with `let chars: Vec<char> = s.chars().filter(...).collect();`, then use two pointers.
3. **Two-sum on a sorted array:** `fn two_sum_sorted(arr: &[i32], target: i32) -> Option<(usize, usize)>`. Use two pointers moving inward. Watch out for `usize` underflow again.
4. **Maximum sum of a window:** `fn max_window_sum(arr: &[i32], k: usize) -> Option<i32>`. Use an O(n) sliding window. Return `None` if `k` is 0 or larger than the array.
5. **First word:** `fn first_word(s: &str) -> &str`. Return a slice of the input, not a new `String`. Then think about why the return type can be `&str` here without any lifetime annotation, even though `dangle()` above failed.
6. **Stretch, longest substring without repeating characters:** `fn longest_unique(s: &str) -> usize` using a sliding window. You can use `std::collections::HashMap` (methods `insert` and `get`) or an array `[Option<usize>; 128]` if you assume ASCII.

Write at least two `#[test]` functions for each problem:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn reverses_odd_length() {
        let mut a = [1, 2, 3];
        reverse_in_place(&mut a);
        assert_eq!(a, [3, 2, 1]);
    }
}
```

Run them with `cargo test`.

---

## Project: Word Frequency Counter

Build a CLI tool that reads a text file and reports the most frequent words:

```bash
cargo run -- book.txt 10
```

**Requirements:**

- Read the file path and an optional N (default 10) from the command line.
- Normalize words to lowercase and split on anything that isn't alphanumeric, so `"Hello,"` and `"hello"` count as the same word.
- Count words using `HashMap`. This previews Module 4; you only need `entry`, explained below.
- Print the top N words, sorted by count descending, with ties broken alphabetically.
- Print the total word count and the number of unique words.
- Show a clear error if the file is missing instead of crashing with a panic.

**Starter recipes:**

```rust
use std::collections::HashMap;
use std::env;
use std::fs;

fn main() {
    let args: Vec<String> = env::args().collect();
    // args[0] is the program name; args[1] is the file path
    let path = &args[1];  // borrow, don't move! (also handle a missing argument)

    let text = match fs::read_to_string(path) {
        Ok(t) => t,
        Err(e) => {
            eprintln!("Could not read {path}: {e}");
            std::process::exit(1);
        }
    };

    let mut counts: HashMap<String, usize> = HashMap::new();
    // for each word:
    //     *counts.entry(word).or_insert(0) += 1;

    // Sorting hint (closures come in Module 6):
    // let mut entries: Vec<_> = counts.into_iter().collect();
    // entries.sort_by(|a, b| b.1.cmp(&a.1).then(a.0.cmp(&b.0)));
}
```

**Structure:** split the logic into functions with careful signatures. For example, `fn count_words(text: &str) -> HashMap<String, usize>` and `fn top_n(counts: &HashMap<String, usize>, n: usize) -> Vec<(&String, &usize)>`. Picking the right parameter types is the real exercise here.

**Ownership challenge (stretch):** make the map a `HashMap<&str, usize>`, where the keys borrow directly from the text buffer instead of allocating a new `String` for every word. To do that, lowercase the whole text once first, then split it. Then ask yourself: why must `text` outlive `counts`? What happens if you try to return the map from a function that also creates the text?

**You're done when:** it works on a real book (Project Gutenberg has free plain-text books), all tests pass, `cargo clippy` is clean, and you've used `.clone()` no more than once or twice, with a reason for each one.

---
