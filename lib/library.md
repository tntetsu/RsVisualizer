# rs-interpreter：Rust のインタープリター単体（ライブラリと CLI）

[English](library.en.md)

RsVisualizer の画面と同じエンジンを、画面とは別に使えるようにしたものです。Rust のプログラムを JavaScript の中で実行し、出力・エラー・実行の記録（トレース）を受け取れます。

- `rs-interpreter-0.1.0.js`：ブラウザ向けの 1 つの ES モジュール（ほかのファイルを読みません）。Node でも `import` できます
- `rs-interpreter.js`：出した最新の版と同じ中身の写し
- `rs-interpreter-cli-0.1.0.mjs`：コマンドラインで動かす CLI（Node 22 以上。ライブラリを中に含めた 1 ファイル）
- `example.html`：利用例（コードを書いて実行し、トレースを表にする HTML 1 枚）

扱える Rust の範囲は、画面と同じです（入門書で習う書き方と、開発でよく使う書き方）。扱わない書き方では、黙って違う結果を出さず、`status` が `unsupported` になります。

## 使い方

### ブラウザ

```html
<script type="module">
import { run, traceToJSON } from './rs-interpreter.js';

const result = run('fn main() {\n    let x = 2 + 3;\n    println!("{}", x);\n}\n');
console.log(result.status);        // 'ok'
console.log(result.stdout);        // '5\n'
console.log(traceToJSON(result.trace).length);   // イベントの数
</script>
```

ES モジュールは、ファイルを直接開く（`file://`）と読まないブラウザがあります。HTTP で配ってください（例：`python3 -m http.server`）。`example.html` も同じです。

### Node

```js
import { run } from './rs-interpreter-0.1.0.js';
const r = run(source, { stdin: '3 4\n', lang: 'en' });
if (r.status !== 'ok') console.error(r.error.message);
```

### CLI

```
node rs-interpreter-cli-0.1.0.mjs [選択肢] program.rs [input.txt]
```

- プログラムの出力は標準出力へ、エラーの文面（`error.message`）とスレッドの panic は標準エラーへ書きます
- `input.txt` は標準入力として渡します。省いたときは、**プログラムのソースに `stdin` の語（大文字小文字を問わない）があるときだけ**、標準入力（パイプ・リダイレクト）を読みます。端末なら読まずに空です。標準入力を使わないプログラムは、標準入力を待たずに終わります（閉じない標準入力のつながった所で止まらないように）

| 選択肢 | 意味 |
|---|---|
| `--lang en\|ja` | エラーの文面の言語（既定 `ja`。`--lang=en` の形も可） |
| `--max-steps N` | 記録するステップの数の上限（既定 50000。`0` は上限なし） |
| `--trace FILE` | `{ version, status, output, error, trace }` を JSON で FILE に書く（`trace` は `traceToJSON` の形）。エラーで止まっても書く |
| `--no-env` | `--trace` で書くトレースから、各ステップの変数を省く（`--trace` がなければ何もしない） |
| `--version` | `rs-interpreter 0.1.0 (core …, commit …)` の 1 行を書いて終わる |
| `--help`・`-h` | 使い方を書いて終わる |

終了コード：

| コード | いつ |
|---|---|
| `0` | `status` が `ok`（`--version`・`--help` も） |
| `1` | `status` が `ok` でない：Rust のエラー（コンパイルエラー・借用のエラー・panic・main の `Err`・深すぎる再帰・まだ扱えません）と上限 |
| `2` | 使い方の誤り：`program.rs` がない・読めない、知らない選択肢、選択肢の値がない・誤り（`--lang fr`・`--max-steps -1`）、引数が多すぎる、`--trace` の FILE に書けない |

本物の Rust は、panic で終了コード 101、深すぎる再帰で 134 を返しますが、この CLI は Rust のエラーをまとめて `1` にします。どの終わり方かは `--trace` の `status` で分かります。

## API

export は次の 8 つです。

| export | すること |
|---|---|
| `run(source, options?)` | 実行して結果を返す。Rust のエラーでは**投げない**（投げるのは、`source` が文字列でないなど使い方の誤りの `TypeError` だけ） |
| `createDebugger(result)` | `run` の結果から、画面と同じ「人」の単位のステップ実行の道具を作る（走らせ直さない） |
| `toJSON(value)` | トレースの値 1 つを、JSON にできる形にする |
| `repr(value)` | 値の `{:?}`（Debug）の文字列 |
| `typeName(value)` | 値の型の名前 |
| `traceToJSON(trace, options?)` | トレース全体を JSON にできる形にする |
| `VERSION` | 版の文字列（`'0.1.0'`） |
| `BUILD` | 作ったときの情報（凍った物） |

### `run` の選択肢

| 選択肢 | 既定 | 意味 |
|---|---|---|
| `stdin` | `''` | 標準入力の文字列 |
| `lang` | `'ja'` | `error.message` の言語。`'ja'`（初学者向けの説明と本物の文面）か `'en'`（本物と同じ文面）。ほかの値は `TypeError` |
| `maxSteps` | `50000` | 記録するイベントの数の上限。`0` は上限なし。0 以上の整数でなければ `TypeError` |

### `run` の結果

```js
{
  status,        // 下の表の値
  output,        // 標準出力の行の配列（各行は改行を含まない）
  stdout,        // 標準出力そのもの
  stderr,        // 標準エラー（スレッドの panic の文面。main のエラーは error に入る）
  error,         // status が 'ok' なら null。ほかは下の形
  trace,         // トレース（createDebugger・traceToJSON に渡す。中身の形は約束しない）
  steps,         // trace.length
  threadPanics,  // スレッドの panic の一覧（なければ []）
  version,       // VERSION
}
```

エラーで止まったときも、止まるまでの `output`・`stdout`・`trace` が入ります。

### `status` の値

| `status` | いつ | 本物の Rust では | `error.kind` |
|---|---|---|---|
| `ok` | 最後まで動いた（スレッドの panic があっても main が終われば `ok`） | 終了コード 0 | — |
| `compile-error` | 構文の誤り・型などのコンパイルエラー・借用のエラー（実行の前に止まる。トレースは空） | `rustc` が終了コード 1 | `syntax`・`compile`・`borrow` |
| `panic` | 実行の途中の panic（添字の外・`unwrap` の `None`・あふれ・`assert!` など） | 終了コード 101 | `panic` |
| `main-error` | main が `Err` を返した | 終了コード 1、標準エラーに `Error: …` | `main-error` |
| `step-limit` | 記録するイベントが `maxSteps` を超えた | （本物は動き続ける） | `step-limit` |
| `stack-overflow` | 再帰が深すぎて止めた | 終了コード 134 | `stack-overflow` |
| `unsupported` | このツールがまだ扱わない書き方 | （本物では動くことがある） | `unsupported` |

借用のエラーは `status` を分けず（本物でもほかのコンパイルエラーと同じく実行の前に止まる）、`error.kind` を `borrow` にします。`borrow` にする番号は `E0373`・`E0381`・`E0382`・`E0384`・`E0499`・`E0502`・`E0503`・`E0505`・`E0506`・`E0507`・`E0515`・`E0596`・`E0597`・`E0716` です。

### `error` の形

```js
{
  kind,      // 上の表の error.kind
  code,      // 'E0382' などのエラーの番号。番号のないもの（panic・上限など）は null
  line,      // 本物が指す行（1 から）。分からなければ null
  column,    // 本物が指す列（1 から）。分からなければ null
  title,     // 本物の見出しの文（例：'borrow of moved value: `s`'・'index out of bounds: the len is 1 but the index is 3'）
  message,   // lang の言語の全文（画面のエラー欄と同じ）
  ja,        // 日本語の全文（初学者向けの説明 + 本物の文面）
  en,        // 英語の全文（本物と同じ文面）
}
```

`en` の例：

- 借用のエラー：`error[E0382]: borrow of moved value: \`s\`` に ` --> src/main.rs:L:C` の行が続く
- panic：`thread 'main' panicked at src/main.rs:L:C:` に文面が続く（スレッドの番号と `note: run with RUST_BACKTRACE…` の行は除く）
- main-error：`Error: ParseIntError { kind: InvalidDigit }`
- stack-overflow：`thread 'main' has overflowed its stack` と `fatal runtime error: stack overflow, aborting`
- step-limit・unsupported：本物の文面はないので、このツールの英語の文面

### `createDebugger(result)`

画面の「1 ステップ」と同じ所で止まるステップ実行の道具を返します。エラーで止まった結果からも作れます。トレースが空（コンパイルエラーなど）なら、イベント 0 の道具（`isDone()` が `true`）を返します。約束するメソッド：`humanStep()`・`humanStepBack()`・`stepIn()`・`stepOver()`・`stepOut()`・`stepBack()`・`continue(breakpoints)`・`isDone()`・`getCurrentEvent()`・`getCallStack()`・`getVariables()`・`getConsoleOutput()`。

```js
const d = createDebugger(run(source));
let n = 0;
while (!d.isDone()) { d.humanStep(); n++; }   // 画面の「1 ステップ」と同じ回数
console.log(n, d.getConsoleOutput());
```

### `repr(value)` と `typeName(value)`

- `repr` は、本物の `format!("{:?}", value)` と同じ文字列です（`1.0`・`'a'`・`"hi"`・`[1, 2]`・`Some(3)`・`P { x: 1, y: 2.0 }`・`RefCell { value: 7 }`）。`{}` でないのは、本物の `{}` が `Vec`・`Option`・構造体などで書けないためです。クロージャだけは本物に `{:?}` がないので、画面と同じ名前（`main::{closure#0}`）を返します
- `typeName` は、道を付けない、ソースに書く形の型の名前です（`i32`・`&str`・`&mut Vec<i32>`・`[u8; 3]`・`Option<i32>`・`Rc<RefCell<i32>>`・`HashMap<i32, &str>`。クロージャは `{closure}`）。値だけから決まらない所は `_`（`Option<_>`）にします

## 値の JSON の形（`toJSON`）

どの値も `{ kind, type, repr, … }` の物になります。`type` は `typeName`、`repr` は `repr` の文字列です。中の値も同じ形です。

| Rust の値 | `kind` | ほかのキー |
|---|---|---|
| 整数（`i8`〜`i128`・`isize`・`u8`〜`u128`・`usize`） | `int` | `value`：数。`Number.isSafeInteger` に入らなければ 10 進の文字列 |
| 浮動小数点数（`f32`・`f64`） | `float` | `value`：数。`NaN`・`inf`・`-inf` は文字列 |
| `bool` | `bool` | `value` |
| `char` | `char` | `value`：1 文字の文字列 |
| `()` | `unit` | なし |
| `String`・`&str` | `string` | `value`・`len`（バイト数）。`String` は `capacity` も |
| 参照（`&T`・`&mut T`） | `ref` | `mut`、`target`（指す先の変数 `{ variable, frame }`。変数でなければ `null`）、`value`（指す先の今の値） |
| `Vec<T>` | `vec` | `len`・`capacity`・`items` |
| 配列 `[T; N]` | `array` | `items` |
| タプル | `tuple` | `items` |
| 構造体 | `struct` | `name`、`fields`（名前付き）か `items`（タプル構造体） |
| 列挙型（`Option`・`Result` も） | `enum` | `name`・`variant`、中身は `items` か `fields` |
| `Box<T>` | `box` | `value` |
| `Rc<T>`・`Arc<T>` | `rc` | `id`（同じ箱は同じ数）・`strong`・`value`。同じ箱が入れ子で 2 度目に出たら `value` の代わりに `cycle: true` |
| `RefCell<T>` | `refcell` | `borrow`（読む借用の数か `'mut'`）・`value` |
| `Mutex<T>` | `mutex` | `locked`・`value` |
| `HashMap`・`BTreeMap` | `map` | `entries`：`[キー, 値]` の配列 |
| `HashSet` | `set` | `items` |
| クロージャ | `closure` | `name` |
| ほか（関数の値・`VecDeque` など） | `other` | なし（`repr` で見る） |

例：`{ kind: 'vec', type: 'Vec<i32>', repr: '[1, 2]', len: 2, capacity: 2, items: [{ kind: 'int', type: 'i32', repr: '1', value: 1 }, …] }`

`HashMap`・`HashSet` の順は、本物では動かすたびに変わります。ここでは画面と同じ順（入れた順）を返します。

## トレースのイベントの形（`traceToJSON`）

`traceToJSON(trace, { variables = true } = {})` は、イベントの配列を返します（`JSON.stringify` してから `JSON.parse` すると同じものに戻ります）。

```js
{
  index,                 // トレースの中の番号（0 から）
  phase,                 // 'enter' | 'exit'
  node,                  // 節の種類（'LetDeclaration'・'CallExpression' など）
  line, column,          // 始まり（1 から）
  endLine, endColumn,    // 終わり（終わりの文字を含む）
  depth, callDepth,      // 節の深さ・呼び出しの深さ
  frames: [              // 呼び出しの重なり（外から内へ）
    { name, callId, line, vars }   // vars は 変数の名前 → toJSON の値
  ],
  value,                 // 'exit' で値を持つ節は toJSON の値。ないときはキーがない
}
```

`variables: false` にすると、`frames` の各要素から `vars` を省きます（トレースが大きいとき・行の流れだけを見たいとき）。

## 版の決まり

- 今の版は `0.1.0` です。版は `VERSION` と、配るファイルの名前にあります
- 0.x の間は、**トレースの形と値の JSON の形を、2 つ目の数を上げて（0.1.0 → 0.2.0）変えることがあります**。`run` の結果のキー・`status` の値・CLI の選択肢と終了コードを変えるときも、2 つ目の数を上げます。3 つ目の数（0.1.1）は、形を変えない直しだけです
- `rs-interpreter.js` は、出した最新の版と同じ中身です。形が変わって困らないように、使うときは版の付いた名前（`rs-interpreter-0.1.0.js`）を読むことを勧めます
- `BUILD` は `{ version, core, commit, rustc, date }` です。`core` は中に含めた共通コアの版、`commit` は作ったときのコミット（40 桁）、`rustc` は結果を比べた本物の `rustc` の版、`date` は作った日です
