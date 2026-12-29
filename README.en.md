# RsVisualizer

> 🚀 **[Live Demo](https://tntetsu.github.io/RsVisualizer/)** — hosted on GitHub Pages

> [日本語の README](README.md)

> 📖 **[User manual](https://tntetsu.github.io/RsVisualizer/manual.en.html)** — also opened by the “?” button at the top right of the app

A web application for programming education that visualizes, step by step, how a Rust program runs. It uses the same screen and the same **12 visualization views** as [JSVisualizer](https://github.com/tntetsu/JSVisualizer) (JavaScript), [PyVisualizer](https://github.com/tntetsu/PyVisualizer) (Python), [JavaVisualizer](https://github.com/tntetsu/JavaVisualizer) (Java), [CppVisualizer](https://github.com/tntetsu/CppVisualizer) (C/C++) and [GoVisualizer](https://github.com/tntetsu/GoVisualizer) (Go), and lets you step through Rust programs by expression, statement and function call.

![RsVisualizer running a program](manual/en/screen-run.png)

Just open it in a browser (no Rust installation needed). All code runs inside your browser and is never sent to a server.

It comes with 64 sample programs, in the order of the chapters of *The Rust Programming Language*; most are based on programs from the book.

---

## Features

### Ownership and borrowing drawn as memory diagrams

Ownership and borrowing are where Rust beginners stumble most. The Memory view draws the contents of `String`, `Vec` and `Box` as boxes on the heap, with arrows from the variables on the stack. You can see that `let s2 = s1;` moves the value and marks `s1` as moved, that a reference taken with `&` points to the original variable, how many owners share an `Rc` box (`strong`), and where values are dropped at the end of a scope.

| Move (`let s2 = s1;`) | Borrow (`&String`) | `Rc<T>` (shared ownership) |
|---|---|---|
| ![s1 is moved; an arrow from the ptr of s2 to the string on the heap](manual/en/view-memory-move.png) | ![an arrow from &String s in calculate_length to s1 in main](manual/en/view-memory-refs.png) | ![an Rc box with strong 2, pointed to from a and b](manual/en/view-memory-rc.png) |

### An interpreter written for Rust, checked against the real rustc and rust-gdb

Programs run on a built-in Rust interpreter (written in JavaScript). It behaves like real Rust: every integer type (`i8`–`i128`, `u8`–`u128`, `isize`, `usize`) with overflow panics (as in a real debug build), `f64` formatting, `String` and `&str`, `Option`, `Result` and `?`, traits, closures and lazy iterators, `Box`, `Rc` and `RefCell`, and threads with channels, `Mutex` and `Arc`.

Correctness is checked by tests that compile and run the same programs with the real `rustc` and compare them: not only the output and how the program ends (including panics), but also **the sequence of variable states taken line by line with rust-gdb**.

### Borrow checking and errors

Like the real `rustc`, the whole program is checked before it runs, catching ownership and borrowing mistakes (using a moved value `E0382`, changing something while it is borrowed `E0502`/`E0499`, assigning to a variable without `mut` `E0384`, a dangling reference `E0597`, a missing `match` arm `E0004`, and more). Errors are shown with the same text as the real `rustc` (`error[E0502]: …`); in Japanese, a beginner-friendly explanation comes first. Runtime panics (an index out of bounds, a failed `unwrap`, `already borrowed` from a `RefCell`, …) use the same text as the real Rust, too. Syntax errors such as a missing `;` get the Syntax Error badge, with the same position and text as the real `rustc` (``error: expected `;` …``).

![pushing to v while it is borrowed gives the compile error E0502](manual/en/error-borrow.png)

### Smart pointers, threads and iterators

- A `RefCell` shows its runtime borrow state (`borrow`, `borrow_mut`) in a cell
- Threads are drawn as separate tiers, showing where `join` and `recv` wait; the lock state of a `Mutex` is shown too
- Lazy evaluation of iterators can be seen in the Exec Trace view: the closures of `map` and `filter` are called alternately at `collect`

| `RefCell<T>` | Channel (`mpsc`) | `Arc<Mutex<T>>` |
|---|---|---|
| ![the borrow and value cells of a RefCell](manual/en/view-memory-refcell.png) | ![tiers for main and a thread, with arrows from rx and tx to the channel box](manual/en/view-memory-channel.png) | ![arrows from counter in two threads to an Arc box](manual/en/view-memory-mutex.png) |

### Stepping and visualization views

Stepping (four granularities — expression, human, statement and function — forward and backward) and the 12 views (Variable, Exec Trace, Call Stack, Lifetime, Memory, Expr, Subst, Control Flow, Heatmap, Call Tree, Arrays, Objects) are shared with JSVisualizer. See the [manual](https://tntetsu.github.io/RsVisualizer/manual.en.html) for details.

## Supported Rust

It covers chapters 3–6, 8–10, 13, 15 and 16 of the book.

Types (every integer type, `f32`, `f64`, `bool`, `char`, `String`, `&str`, tuples, arrays, slices, `Vec<T>`, `HashMap<K, V>`, `Option<T>`, `Result<T, E>`, `HashSet<T>`, `BTreeMap<K, V>`, `VecDeque<T>`, `BinaryHeap<T>`), `let`, `let mut`, shadowing, `const`, `if` (also as an expression), `if let`, `while`, `while let`, `loop` (returning a value with `break`), `for` (ranges, `step_by`, iterators, and taking elements apart as in `for (a, b) in &v`), `let (a, ..) = t`, labeled `break`/`continue`, `match` (guards, `|`, ranges, `@`, tuple patterns) and `matches!`, `?`, `as`, functions (including recursion), structs, enums with data, methods and associated functions in `impl`, `#[derive(Debug, Clone, PartialEq)]`, generics, traits (default methods, trait bounds, `impl Trait`, `dyn Trait`, `Display`, `Drop`), iterators on your own types (`impl Iterator`), operator overloading (`impl Add for P`, `Sub`, `Mul`, `Neg`, `AddAssign`) and `PartialOrd`, lifetime annotations, closures (`move`, `Fn`, `FnMut`, `FnOnce`, `|&x|`), iterators (`map`, `filter`, `enumerate`, `zip`, `rev`, `skip`, `fold`, `position`, `any`, `all`, `collect`, `sum`, …), reference parameters (reading and writing `&Vec<T>`, `&[T]` and `&mut [T]` by index), smart pointers (`Box<T>`, `Rc<T>`, `Weak<T>`, `RefCell<T>`), threads (`thread::spawn`, `join`, `mpsc::channel`, `Arc<T>`, `Mutex<T>`) and keyboard input (`io::stdin().read_line(&mut s)`, `io::stdin().lines()`; write the lines to read beforehand in the input box below the code).

Standard methods: numbers (`abs`, `pow`, `sqrt`, `round`, `checked_add`, `wrapping_add`, `saturating_sub`, `rem_euclid`, `div_euclid`, …; constants such as `i32::MAX`), strings (`push_str`, `chars`, `trim`, `to_uppercase`, `starts_with`, `replace`, `parse`, `is_empty`, `pop`, `find`, `repeat`, `split` (with `for`), `char_indices`, …), `char` (`is_alphabetic`, `is_ascii_digit`, …), `Vec` (`push`, `pop`, `sort`, `sort_by`, `contains`, `swap`, `insert`, `remove`, `dedup`, `binary_search`, `join`, `get_mut`, `split_at`, …), `HashMap` (`insert`, `get`, `get_mut`, `contains_key`, `remove`, `keys`, `values`, `entry(…).or_insert(…)`, `and_modify`, …), `HashSet`, `BTreeMap`, `VecDeque`, `BinaryHeap` (`contains`, `entry(…).or_insert(…)`, `push_back`, `pop_front`, `front`, `peek`, `union`, `intersection`, `difference`, …), `Option`/`Result` (`unwrap`, `expect`, `unwrap_or`, `is_some`, `is_err`, `map`, `map_err`, `and_then`, `ok_or`, …), paths (`std::mem::swap`, `std::cmp::Ordering`, `std::f64::consts::PI`, …). Output: `println!`, `print!`, `format!`, `write!`, `panic!`, `assert!`, `assert_eq!`, with `{}`, `{:?}`, `{:#?}`, `{name}` and width, precision and alignment (`{:5}`, `{:>5}`, `{:.2}`, `{:03}`, `{:x}`, …).

Not yet supported: `lines` to split a string into lines, `split` or `split_whitespace` followed by `collect` (looping over them with `for` works), `windows` and `chunks` (write a `for` loop over the indices instead), tuple patterns in function parameters (write `let (a, b) = p;` instead), `dbg!` (`println!("{:#?}", …)` shows the same), looping over a borrowed iterator of your own type with `for x in &mut c`, for your own types the `Index` operator (`p[i]`) and operators on references (`&a + &b`; references to numbers work), indexing a shared list (`Rc` holding a `Vec`: `a[0]`; `a.get(0)` and `a.len()` work), the order of `{:?}` and `iter` for a set of two or more elements, and the order of looping with `for` over the union, intersection or difference of sets (real Rust changes it on each run; RsVisualizer keeps insertion order, and a union lists the first set followed by the elements only in the second), `into_sorted_vec`, `BufRead` and `lock().lines()` (write `stdin().lines()` instead), `read_to_string`, implementing `Deref` yourself (the book’s `MyBox`; with the standard `Box`, `Rc` and `Arc`, `.` reaches the fields and methods inside directly), `Rc::get_mut` (to change the value inside, use an `Rc` holding a `RefCell`), the `Option` method `as_deref` (`as_ref` and `unwrap` work), `static`, `thread::scope`, modules, async/await, `unsafe` and defining macros. Anything outside the supported range stops with the error “… is not supported yet” (the Not Supported badge). A number type that is only decided by a later statement (for example `let x = 5;` and later adding `x` to an `i64`) gives a type mismatch error; write the type, as in `let x: i64 = 5;`.

Differences from real Rust (threads do not run at the same time, `HashMap` keeps insertion order, warnings are not shown, …) are listed in the [manual](https://tntetsu.github.io/RsVisualizer/manual.en.html#code).

## Using it as a library

The same Rust interpreter that drives the page is also available on its own, in [`lib/`](lib/). It runs a Rust program inside JavaScript and returns the output, the error and the execution record (trace).

- [`lib/rs-interpreter.js`](lib/rs-interpreter.js) (latest) and `lib/rs-interpreter-0.2.9.js` (versioned): a single ES module for the browser (it loads no other files; Node can `import` it too)
- `lib/rs-interpreter-cli-0.2.9.mjs`: a command-line tool (Node 22 or later; `node rs-interpreter-cli-0.2.9.mjs program.rs [input.txt]`)
- [`lib/example.html`](lib/example.html): an example page that runs code and shows the trace as a table ([open it on the site](https://tntetsu.github.io/RsVisualizer/lib/example.html))

```js
import { run } from './lib/rs-interpreter.js';
const result = run('fn main() {\n    println!("{}", 2 + 3);\n}\n');
console.log(result.status, result.stdout);   // 'ok' '5\n'
```

The API (`run`, `createDebugger`, `traceToJSON` and more), the error shape, the JSON shapes of values and traces, and the CLI options are described in [lib/library.en.md](lib/library.en.md).

## Running it locally

This repository holds only the built site. To run it locally, serve this directory with a web server and open it (opening the file directly does not load the script).

```bash
python3 -m http.server 8000   # http://127.0.0.1:8000/
```

## License

[MIT](LICENSE). Licenses of the bundled libraries are in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
