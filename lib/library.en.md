# rs-interpreter: the Rust interpreter on its own (library and CLI)

[日本語](library.md)

This is the same engine as the RsVisualizer screen, packaged so it can be used without the screen. It runs a Rust program inside JavaScript and gives you its output, errors and an execution record (the trace).

- `rs-interpreter-0.1.0.js`: a single ES module for browsers (it loads no other files). Node can `import` it too
- `rs-interpreter.js`: a copy with the same content as the latest released version
- `rs-interpreter-cli-0.1.0.mjs`: a command-line interface (Node 22 or later; one file with the library inside)
- `example.html`: an example (one HTML page that runs your code and shows the trace as a table)

The Rust it supports is the same as the screen (what introductory books teach, plus forms commonly used in development). For forms it does not support, it never silently gives a different result: `status` becomes `unsupported`.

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
import { run } from './rs-interpreter-0.1.0.js';
const r = run(source, { stdin: '3 4\n', lang: 'en' });
if (r.status !== 'ok') console.error(r.error.message);
```

### CLI

```
node rs-interpreter-cli-0.1.0.mjs [options] program.rs [input.txt]
```

- The program's output goes to standard output; the error message (`error.message`) and thread panics go to standard error
- `input.txt` is passed as standard input. If it is omitted, standard input (a pipe or redirect) is read **only when the program's source contains the word `stdin` (in any case)**; a terminal gives empty input. A program that does not use standard input finishes without waiting for it (so it does not hang where standard input is never closed)

| Option | Meaning |
|---|---|
| `--lang en\|ja` | language of error messages (default `ja`; `--lang=en` also works) |
| `--max-steps N` | stop after N recorded steps (default 50000; `0` = no limit) |
| `--trace FILE` | write `{ version, status, output, error, trace }` as JSON to FILE (`trace` in the `traceToJSON` format), even when the program stops with an error |
| `--no-env` | leave out the variables of each step in the `--trace` output (does nothing without `--trace`) |
| `--version` | print one line `rs-interpreter 0.1.0 (core …, commit …)` and exit |
| `--help`, `-h` | print usage and exit |

Exit codes:

| Code | When |
|---|---|
| `0` | `status` is `ok` (also `--version` and `--help`) |
| `1` | `status` is not `ok`: a Rust error (compile error, borrow error, panic, `Err` from main, too deep recursion, not supported yet) or the step limit |
| `2` | usage error: `program.rs` missing or unreadable, unknown option, missing or invalid option value (`--lang fr`, `--max-steps -1`), too many arguments, cannot write the `--trace` FILE |

Real Rust exits with 101 on a panic and 134 on a stack overflow; this CLI uses `1` for every Rust error. The `status` in the `--trace` output tells which one it was.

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
| `VERSION` | the version string (`'0.1.0'`) |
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
  status,        // a value from the table below
  output,        // standard output as an array of lines (without newlines)
  stdout,        // standard output as it is
  stderr,        // standard error (thread panic messages; errors of main go to error)
  error,         // null when status is 'ok'; otherwise the shape below
  trace,         // the trace (pass it to createDebugger / traceToJSON; its inner shape is not promised)
  steps,         // trace.length
  threadPanics,  // list of thread panics ([] if none)
  version,       // VERSION
}
```

When the program stops with an error, `output`, `stdout` and `trace` still hold everything up to that point.

### Values of `status`

| `status` | When | Real Rust | `error.kind` |
|---|---|---|---|
| `ok` | ran to the end (also `ok` when a thread panicked but main finished) | exit code 0 | — |
| `compile-error` | syntax error, type and other compile errors, borrow errors (stops before running; the trace is empty) | `rustc` exits with 1 | `syntax`, `compile`, `borrow` |
| `panic` | a panic while running (index out of bounds, `unwrap` on `None`, overflow, `assert!`, …) | exit code 101 | `panic` |
| `main-error` | main returned `Err` | exit code 1, `Error: …` on standard error | `main-error` |
| `step-limit` | more events than `maxSteps` | (real Rust keeps running) | `step-limit` |
| `stack-overflow` | recursion too deep | exit code 134 | `stack-overflow` |
| `unsupported` | a form this tool does not support yet | (may run in real Rust) | `unsupported` |

Borrow errors do not get their own `status` (real Rust also stops them before running, like other compile errors); instead `error.kind` is `borrow`. These codes are `borrow`: `E0373`, `E0381`, `E0382`, `E0384`, `E0499`, `E0502`, `E0503`, `E0505`, `E0506`, `E0507`, `E0515`, `E0596`, `E0597`, `E0716`.

### Shape of `error`

```js
{
  kind,      // error.kind from the table above
  code,      // error code such as 'E0382'; null when there is none (panic, limits, ...)
  line,      // line that real Rust points at (from 1), or null
  column,    // column that real Rust points at (from 1), or null
  title,     // the heading sentence of real Rust (e.g. 'borrow of moved value: `s`', 'index out of bounds: the len is 1 but the index is 3')
  message,   // the full text in the chosen lang (the same as the screen's error box)
  ja,        // full text in Japanese (explanation for beginners + the real message)
  en,        // full text in English (the same as real Rust)
}
```

Examples of `en`:

- borrow error: `error[E0382]: borrow of moved value: \`s\`` followed by a ` --> src/main.rs:L:C` line
- panic: `thread 'main' panicked at src/main.rs:L:C:` followed by the message (without the thread id and the `note: run with RUST_BACKTRACE…` line)
- main-error: `Error: ParseIntError { kind: InvalidDigit }`
- stack-overflow: `thread 'main' has overflowed its stack` and `fatal runtime error: stack overflow, aborting`
- step-limit, unsupported: real Rust has no such message, so this tool's own English message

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
| `Rc<T>`, `Arc<T>` | `rc` | `id` (same box, same number), `strong`, `value`. When the same box appears a second time inside itself, `cycle: true` instead of `value` |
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

- The current version is `0.1.0`. The version is in `VERSION` and in the names of the files
- While the version is 0.x, **the trace shape and the JSON shape of values may change, with the second number raised (0.1.0 → 0.2.0)**. Changing the keys of the `run` result, the values of `status`, or the CLI options and exit codes also raises the second number. The third number (0.1.1) is only for fixes that keep the shapes
- `rs-interpreter.js` has the same content as the latest released version. To be safe from shape changes, load the versioned file (`rs-interpreter-0.1.0.js`)
- `BUILD` is `{ version, core, commit, rustc, date }`: `core` is the version of the shared core inside, `commit` the commit it was built from (40 hex digits), `rustc` the version of real `rustc` the results were compared with, and `date` the build date
