# rs-interpreter: the Rust interpreter on its own (library and CLI)

[日本語](library.md)

This is the same engine as the RsVisualizer screen, packaged so it can be used without the screen. It runs a Rust program inside JavaScript and gives you its output, errors and an execution record (the trace).

- `rs-interpreter-0.2.13.js`: a single ES module for browsers (it loads no other files). Node can `import` it too
- `rs-interpreter.js`: a copy with the same content as the latest released version
- `rs-interpreter-cli-0.2.13.mjs`: a command-line interface (Node 22 or later; one file with the library inside)
- `example.html`: an example (one HTML page that runs your code and shows the trace as a table)

The Rust it supports is the same as the screen (what introductory books teach, plus forms commonly used in development). For forms it does not support, it never silently gives a different result: it stops with an error whose `error.type` is `Unsupported`.

## Usage

### Browser

```html
<script type="module">
import { run, traceToJSON } from './rs-interpreter.js';

const result = run('fn main() {\n    let x = 2 + 3;\n    println!("{}", x);\n}\n');
console.log(result.status);        // 'ok'
console.log(result.stdout);        // '5\n'
console.log(traceToJSON(result.trace).length);   // number of events
</script>
```

Some browsers do not load ES modules from files opened directly (`file://`). Serve them over HTTP (for example `python3 -m http.server`). The same applies to `example.html`.

### Node

```js
import { run } from './rs-interpreter-0.2.13.js';
const r = run(source, { stdin: '3 4\n', lang: 'en' });
if (r.status !== 'ok') console.error(r.error.message);
```

### CLI

```
node rs-interpreter-cli-0.2.13.mjs [options] program.rs [input.txt]
```

- The program's output goes to standard output; the error message (`error.message`) and thread panics go to standard error
- `input.txt` is passed as standard input. If it is omitted, standard input (a pipe or redirect) is read **only when the program's source contains the word `stdin` (in any case)**; a terminal gives empty input. A program that does not use standard input finishes without waiting for it (so it does not hang where standard input is never closed)

| Option | Meaning |
|---|---|
| `--lang en\|ja` | language of error messages (default `ja`; `--lang=en` also works) |
| `--max-steps N` | stop after N recorded steps (default 50000; `0` = no limit) |
| `--trace FILE` | write `{ version, status, output, error, exitCode, trace }` as JSON to FILE (`trace` in the `traceToJSON` format, `exitCode` from the `run` result), even when the program stops with an error |
| `--no-env` | leave out the variables of each step in the `--trace` output (does nothing without `--trace`) |
| `--version` | print one line `rs-interpreter 0.2.13 (core …, commit …)` and exit |
| `--help`, `-h` | print usage and exit |

Exit codes (the same as running a program built with `rustc`; endings that real Rust does not have use `1`):

| Code | When |
|---|---|
| `0` | `status` is `ok` (also `--version` and `--help`) |
| `1` | syntax error, compile error, borrow error, a form not supported yet, `Err` from main, or the step limit |
| `101` | a panic (`error.type` starts with `Panic`) |
| `134` | too deep recursion (`error.type` is `StackOverflow`) |
| `2` | usage error: `program.rs` missing or unreadable, unknown option, missing or invalid option value (`--lang fr`, `--max-steps -1`), too many arguments, cannot write the `--trace` FILE |
| `70` | an internal error of the interpreter (`status` is `internal-error`) |

The `status` and `error.type` in the `--trace` output tell which ending it was.

## API

There are 8 exports.

| Export | What it does |
|---|---|
| `run(source, options?)` | runs the program and returns the result. It does **not throw** on Rust errors (it throws only `TypeError` for misuse, such as a non-string `source`) |
| `createDebugger(result)` | makes a step-by-step debugger from a `run` result, stopping where the screen's "step" stops (without running again) |
| `toJSON(value)` | turns one value of the trace into a JSON-ready object |
| `repr(value)` | the `{:?}` (Debug) string of a value |
| `typeName(value)` | the type name of a value |
| `traceToJSON(trace, options?)` | turns the whole trace into a JSON-ready array |
| `VERSION` | the version string (`'0.2.13'`) |
| `BUILD` | build information (a frozen object) |

### Options of `run`

| Option | Default | Meaning |
|---|---|---|
| `stdin` | `''` | standard input as a string |
| `lang` | `'ja'` | language of `error.message`: `'ja'` (explanation for beginners plus the real message) or `'en'` (the same message as real Rust). Other values throw `TypeError` |
| `maxSteps` | `50000` | maximum number of recorded events; `0` = no limit. Must be an integer >= 0, otherwise `TypeError` |

### Result of `run`

```js
{
  status,        // one of the 5 values in the table below
  output,        // standard output as an array of lines (without newlines)
  stdout,        // standard output as it is
  stderr,        // standard error (thread panic messages; errors of main go to error)
  error,         // null when status is 'ok'; otherwise the shape below
  exitCode,      // 0 when status is 'ok'; null when the program stopped with an error
  trace,         // the trace (pass it to createDebugger / traceToJSON; its inner shape is not promised)
  steps,         // trace.length
  threadPanics,  // list of thread panics ([] if none)
  version,       // VERSION
}
```

When the program stops with an error, `output`, `stdout` and `trace` still hold everything up to that point. `status`, the 4 common fields of `error` (`type`, `message`, `line`, `column`) and `exitCode` have the same shape as the interpreters for the other languages.

### Values of `status`

| `status` | When | `error.type` |
|---|---|---|
| `ok` | ran to the end (also `ok` when a thread panicked but main finished) | (`error` is `null`) |
| `syntax-error` | stopped before running: syntax error, type and other compile errors, borrow errors, a form not supported yet (the trace is empty) | `SyntaxError`, `CompileError`, `BorrowError`, `Unsupported` |
| `runtime-error` | stopped while running: a panic, `Err` from main, too deep recursion, a form not supported yet | names starting with `Panic`, `MainError`, `StackOverflow`, `Unsupported` |
| `step-limit` | more events than `maxSteps` | `null` |
| `internal-error` | an error inside the interpreter (a bug of this tool; returned, not thrown) | `null` |

### Values of `error.type`

| `error.type` | When | Real Rust |
|---|---|---|
| `SyntaxError` | syntax error | `rustc` exits with 1 |
| `CompileError` | type and other compile errors (also lints such as `arithmetic_overflow`) | `rustc` exits with 1 |
| `BorrowError` | borrow errors (`code` is `E0373`, `E0381`, `E0382`, `E0384`, `E0499`, `E0502`, `E0503`, `E0505`, `E0506`, `E0507`, `E0515`, `E0596`, `E0597` or `E0716`) | `rustc` exits with 1 |
| `Unsupported` | a form this tool does not support yet (`syntax-error` before running, `runtime-error` while running) | (may run in real Rust) |
| `Panic:IndexOutOfBounds` | index out of bounds (`v[i]`, a slice out of range) | exit code 101 |
| `Panic:Unwrap` | `unwrap()` on `None` or `Err` | exit code 101 |
| `Panic:Overflow` | integer overflow (`attempt to add with overflow`, …) | exit code 101 |
| `Panic:DivideByZero` | division or remainder by zero | exit code 101 |
| `Panic:Assertion` | `assert!`, `assert_eq!`, `assert_ne!` | exit code 101 |
| `Panic:BorrowError` | overlapping borrows of a `RefCell` (`already borrowed`) | exit code 101 |
| `Panic` | any other panic (`panic!`, `expect`, `unreachable!`, `todo!`, …) | exit code 101 |
| `MainError` | main returned `Err` | exit code 1, `Error: …` on standard error |
| `StackOverflow` | recursion too deep | exit code 134 |

Every panic can be recognized with `error.type.startsWith('Panic')`.

### Shape of `error`

```js
{
  type,      // error.type from the table above; null for step-limit and internal-error
  message,   // the full text in the chosen lang (the same as the screen's error box)
  line,      // line that real Rust points at (from 1), or null
  column,    // column that real Rust points at (from 1), or null
  code,      // error code such as 'E0382'; null when there is none (panic, limits, ...)
  title,     // the heading sentence of real Rust (e.g. 'borrow of moved value: `s`', 'index out of bounds: the len is 1 but the index is 3'); null for internal-error
  ja,        // full text in Japanese (explanation for beginners + the real message)
  en,        // full text in English (the same as real Rust)
}
```

The first 4 fields (`type`, `message`, `line`, `column`) are shared with the other languages; the last 4 (`code`, `title`, `ja`, `en`) are for Rust.

Examples of `en`:

- borrow error: `error[E0382]: borrow of moved value: \`s\`` followed by a ` --> src/main.rs:L:C` line
- panic: `thread 'main' panicked at src/main.rs:L:C:` followed by the message (without the thread id and the `note: run with RUST_BACKTRACE…` line)
- `MainError`: `Error: ParseIntError { kind: InvalidDigit }`
- `StackOverflow`: `thread 'main' has overflowed its stack` and `fatal runtime error: stack overflow, aborting`
- `step-limit`: `Execution stopped: exceeded the maximum of 50000 steps` (the number is `maxSteps`)
- `Unsupported`: real Rust has no such message, so this tool's own English message
- `internal-error`: `internal error: …` (a bug of this tool; please report it)

### `createDebugger(result)`

Returns a stepping debugger that stops where the screen's "step" stops. It also works on results that stopped with an error. If the trace is empty (compile errors and so on), it returns a debugger with 0 events (`isDone()` is `true`). Promised methods: `humanStep()`, `humanStepBack()`, `stepIn()`, `stepOver()`, `stepOut()`, `stepBack()`, `continue(breakpoints)`, `isDone()`, `getCurrentEvent()`, `getCallStack()`, `getVariables()`, `getConsoleOutput()`.

```js
const d = createDebugger(run(source));
let n = 0;
while (!d.isDone()) { d.humanStep(); n++; }   // as many as the screen's steps
console.log(n, d.getConsoleOutput());
```

### `repr(value)` and `typeName(value)`

- `repr` is the same string as real `format!("{:?}", value)` (`1.0`, `'a'`, `"hi"`, `[1, 2]`, `Some(3)`, `P { x: 1, y: 2.0 }`, `RefCell { value: 7 }`). It is not `{}` because real `{}` cannot format `Vec`, `Option`, structs and so on. Only closures have no `{:?}` in real Rust, so it returns the same name as the screen (`main::{closure#0}`)
- `typeName` is the type name as written in source, without paths (`i32`, `&str`, `&mut Vec<i32>`, `[u8; 3]`, `Option<i32>`, `Rc<RefCell<i32>>`, `HashMap<i32, &str>`; closures are `{closure}`). Parts that the value alone cannot tell are `_` (`Option<_>`)

## JSON shape of values (`toJSON`)

Every value becomes an object `{ kind, type, repr, … }`. `type` is `typeName` and `repr` is the `repr` string. Inner values have the same shape.

| Rust value | `kind` | Other keys |
|---|---|---|
| integers (`i8`–`i128`, `isize`, `u8`–`u128`, `usize`) | `int` | `value`: a number, or a decimal string if it is not a safe integer |
| floats (`f32`, `f64`) | `float` | `value`: a number; `NaN`, `inf`, `-inf` as strings |
| `bool` | `bool` | `value` |
| `char` | `char` | `value`: a one-character string |
| `()` | `unit` | none |
| `String`, `&str` | `string` | `value`, `len` (bytes); `String` also has `capacity` |
| references (`&T`, `&mut T`) | `ref` | `mut`, `target` (the variable pointed to, `{ variable, frame }`, or `null`), `value` (current value pointed to) |
| `Vec<T>` | `vec` | `len`, `capacity`, `items` |
| arrays `[T; N]` | `array` | `items` |
| tuples | `tuple` | `items` |
| structs | `struct` | `name`, and `fields` (named) or `items` (tuple structs) |
| enums (also `Option`, `Result`) | `enum` | `name`, `variant`, contents in `items` or `fields` |
| `Box<T>` | `box` | `value` |
| `Rc<T>`, `Arc<T>` | `rc` | `id` (same box, same number), `strong`, `value`. A box that a `Weak` was made from also has `weak` (the number of `Weak`s). When the same box appears a second time inside itself, `cycle: true` instead of `value` |
| `Weak<T>` | `weak` | `id` (the number of the `Rc` box it points to, or `null` if there is none), `alive` (whether the value still exists). The value itself is not written |
| `RefCell<T>` | `refcell` | `borrow` (number of shared borrows, or `'mut'`), `value` |
| `Mutex<T>` | `mutex` | `locked`, `value` |
| `HashMap`, `BTreeMap` | `map` | `entries`: an array of `[key, value]` |
| `HashSet` | `set` | `items` |
| closures | `closure` | `name` |
| others (function values, `VecDeque`, …) | `other` | none (use `repr`) |

Example: `{ kind: 'vec', type: 'Vec<i32>', repr: '[1, 2]', len: 2, capacity: 2, items: [{ kind: 'int', type: 'i32', repr: '1', value: 1 }, …] }`

The order of `HashMap` and `HashSet` changes on every run in real Rust. Here it is the same order as the screen (insertion order).

## Shape of trace events (`traceToJSON`)

`traceToJSON(trace, { variables = true } = {})` returns an array of events (it comes back the same after `JSON.stringify` and `JSON.parse`).

```js
{
  index,                 // position in the trace (from 0)
  phase,                 // 'enter' | 'exit'
  node,                  // kind of node ('LetDeclaration', 'CallExpression', ...)
  line, column,          // start (from 1)
  endLine, endColumn,    // end (including the last character)
  depth, callDepth,      // node depth and call depth
  frames: [              // the call stack (outermost first)
    { name, callId, line, vars }   // vars: variable name -> toJSON value
  ],
  value,                 // toJSON value for 'exit' events of nodes with a value; the key is absent otherwise
}
```

With `variables: false`, `vars` is left out of each element of `frames` (for large traces, or when only the flow of lines matters).

## Versioning

- The current version is `0.2.13`. The version is in `VERSION` and in the names of the files
- While the version is 0.x, **the trace shape and the JSON shape of values may change, with the second number raised (0.2.0 → 0.3.0)**. Changing the keys of the `run` result, the values of `status`, or the CLI options and exit codes also raises the second number. The third number (0.2.1, 0.2.2, 0.2.3, 0.2.4, 0.2.5, 0.2.6, 0.2.7, 0.2.8, 0.2.9, 0.2.10, 0.2.11, 0.2.12, 0.2.13) is only for fixes that keep the existing shapes (support for code that used to stop may add a new value shape, such as `Weak` in `0.2.9`)
- Changes from `0.1.0` (in `0.2.0`): `status` now takes the 5 values above; `error.kind` is gone and the kind of error is in `error.type`; the result has `exitCode`; the CLI exit codes follow real Rust (101 for a panic, 134 for too deep recursion, 70 for an internal error); and errors inside the interpreter are returned as `internal-error` instead of thrown
- Changes in `0.2.1`: the shapes are unchanged; field methods, writes and moves through `Box` and `Rc`, index writes into a `Box<Vec<T>>`, and `Box` methods on receivers that are not variables now give the same results as real Rust
- Changes in `0.2.2`: the shapes are unchanged; forms common in linked lists and trees (assigning `None` to an `Option` field and `as_ref`, `take` and `as_mut` on it, walking by reference with `match &cur.next` and `while let Some(b) = &cur.next`, passing a `&Box<T>` where a `&T` is needed, and `cur = cur.next.as_mut().unwrap()`) now give the same results as real Rust
- Changes in `0.2.3`: the shapes are unchanged; borrowing an `Rc` with `&` and using it as the type inside (`let a: &P = &rc`, `show(&rc)`), and borrowing the contents of a `Box` or `Rc` variable with `&*b` and `&*rc`, now give the same results as real Rust (before, they stopped with a type mismatch error or “… is not supported yet”). The fix that makes the memory tab draw the arrow of a reference into a box to the heap box does not change the shape of references in `traceToJSON`
- Changes in `0.2.4`: the shapes are unchanged; `div_euclid` on integers now works (before, it stopped with “… is not supported yet”)
- Changes in `0.2.5`: the shapes are unchanged; `for` can now take elements apart with a pattern (`for (a, b) in [(1, 2)]`, `for &(a, b) in &v`, `for (i, (a, b)) in v.iter().enumerate()` and so on), loop over a reference to a temporary array (`for x in &[1, 2]`), loop over a `HashMap` by value, and use `v.iter()` on a reference parameter. Dropping elements looped over by value, `Rc` counts, and patterns with the same name twice (E0416) now also match real Rust
- Changes in `0.2.6`: the shapes are unchanged. Now supported: patterns with `..` and `_` (`let (a, ..) = t`, `Some((a, _))`), taking a reference apart with `let (a, b) = &t`, `iter()` and `into_iter()` with adapters on `VecDeque`, `BinaryHeap`, `HashSet`, `HashMap` and `BTreeMap`, `q[i]`, `clone()` of nested collections, `Option` and so on, `max_by_key`, `min_by_key` and `find`, and `use std::collections::{…}`. Borrows through a `&mut` parameter while looping over it, borrows held by references stored in a collection, and `drop` of a `Box` whose contents are borrowed now give the same error codes as real Rust (some of these used to run)
- Changes in `0.2.7`: the shapes are unchanged. Comparisons (`==`, `!=`, `<` and so on) now follow real Rust. Now supported: comparing a `Vec` with an array or a slice (`vec![6] == [6]`), `!(&b)`, and methods such as `last()`, `get()` and `iter()` on a reference to a temporary value (`p(&f())`). Comparisons that silently gave a wrong result are fixed too (for example, `==` between two `Vec`s was always `true` and `<` was always `false`). Borrowing a temporary whose cleanup changes the output or a reference count (a value that implements `Drop`, an `Rc` and so on) now stops with "not supported yet"; it used to run with the cleanup missing
- Changes in `0.2.8`: the shapes are unchanged. Values that are never put in a variable are now cleaned up as in real Rust. Values that implement `Drop`, and `Rc`s, are dropped at the end of the statement, condition and so on (`g();`, `f().len()`, `v.pop();`, `v.clear()`, `match o() { Some(_) => … }`); the `drop` output and the change in the `Rc` count used to be missing. `p(&f())` and `p(&Rc::new(5))`, which `0.2.7` stopped on, now run. `if c.borrow().len() == 2 { c.borrow_mut().push(3); }` no longer panics by mistake. `drop` output during a panic is printed too. If the number of cleaned-up values does not add up, the program stops with "not supported yet" instead of returning wrong output
- Changes in `0.2.9`: `Weak` is supported. The value shapes gained `kind: 'weak'` and, for an `Rc` that a `Weak` was made from, `weak` (the other shapes are unchanged). These forms, which `0.2.8` stopped on, now run: `let r = &f();` (a temporary that lives as long as the variable; forms that are not extended give E0716), partly built values such as `vec![D(1), panic!()]`, and receivers that are not variables (`f().pop()`, `for d in f()`, `D(1).get()`). Writing through `borrow_mut()` or an element also runs (`a.borrow_mut().next = …`, `t.borrow_mut().kids.push(k)`, `self.nodes[i].next.push(j)`). Fixed: when a struct inside an `Rc` had a `RefCell` field, the trace kept showing the old value after a write. Fixed: `fn name(&self) -> &str { &self.name }` was wrongly rejected with E0308
- Changes in `0.2.10`: the shapes are unchanged. Now supported: `swap_remove`, `drain`, `split_off`, `last_mut`, `sort` on `&mut [T]`, `Rc::try_unwrap`, `get_mut` and `make_mut`, `Rc<str>`, `a[0]` on an `Rc<Vec<T>>`, `let Point { x, .. } = p;`, `std::mem::take` and more. **Fixed: when the right side of an assignment changed the same variable as the left side (`v[0] = v.pop().unwrap();`), that change was silently lost.** `v[v.len() - 1] = 5;`, `v.swap(0, v.len() - 1);` and `v.push(v.pop().unwrap());` now give the same borrow errors as real Rust (E0502, E0499); they used to run
- Changes in `0.2.11`: the shapes are unchanged. Now supported: `#[derive(Default)]`, `impl Default` and `T::default()`, `..S::new()`, changing one field while another is borrowed, `&mut *r`, `Rc::new_cyclic`, `HashMap::from([…])`, `with_capacity`, `resize`, `insert_str`, `for_each`, `unwrap_err` and more. **Fixed: borrows of fields through `&mut self` were not checked.** `for x in &self.v { self.add(*x); }`, `let mut it = s.chars(); s.push('c'); it.next();` and `for x in &b` (where `b` is a `Box<Vec<T>>`) now give the same errors as real Rust (E0502, E0502, E0277); they used to run
- Changes in `0.2.12`: the shapes are unchanged. **Fixed: using a `..=` range as an iterator (`(1..=3).map(…)`, `sum()`, `count()` and so on) dropped the last element** (up to `0.2.11` this gave a wrong result with no error; `for i in 1..=3` was always right). Now supported: passing a received closure on to another function as `&F` or `&mut F` and calling it there, passing it on by value, closures that call `parse` given to `map` (this overflowed the stack inside a function), an untyped `let v = ….collect();` whose type comes from its later use (a function argument, the tail expression, `return`), `HashMap::<K, V>` in type position, a set of chars (`&[char]`, `[char; N]`) given to `find`, `contains`, `starts_with` and `ends_with` of strings, and `let m: &[char] = &[';', ','];`. `g(|x| x + v[0], &mut v)` is now E0502 as with the real compiler (it used to run)
- Changes in `0.2.13`: the shapes are unchanged. Fixed an internal error when a function with both a type parameter `T` and a closure (`fn g<T, F>(o: &F, a: T) where F: Fn(T) -> bool`) receives a closure passed on by reference (`&F`, `&mut F`) from another function (closure parameter types that use the type parameter, such as `Fn(T)`, `Fn(&T)` and `Fn(&T, &T)`). Passing a received closure on by value to such a function (`g(o, a)`) and calls like `g(3, &|x| x + 1)` are supported too
- `rs-interpreter.js` has the same content as the latest released version. To be safe from shape changes, load the versioned file (`rs-interpreter-0.2.13.js`)
- `BUILD` is `{ version, core, commit, rustc, date }`: `core` is the version of the shared core inside, `commit` the commit it was built from (40 hex digits), `rustc` the version of real `rustc` the results were compared with, and `date` the build date
