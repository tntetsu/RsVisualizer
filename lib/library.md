# rs-interpreter：Rust のインタープリター単体（ライブラリと CLI）

[English](library.en.md)

RsVisualizer の画面と同じエンジンを、画面とは別に使えるようにしたものです。Rust のプログラムを JavaScript の中で実行し、出力・エラー・実行の記録（トレース）を受け取れます。

- `rs-interpreter-0.2.13.js`：ブラウザ向けの 1 つの ES モジュール（ほかのファイルを読みません）。Node でも `import` できます
- `rs-interpreter.js`：出した最新の版と同じ中身の写し
- `rs-interpreter-cli-0.2.13.mjs`：コマンドラインで動かす CLI（Node 22 以上。ライブラリを中に含めた 1 ファイル）
- `example.html`：利用例（コードを書いて実行し、トレースを表にする HTML 1 枚）

扱える Rust の範囲は、画面と同じです（入門書で習う書き方と、開発でよく使う書き方）。扱わない書き方では、黙って違う結果を出さず、`error.type` が `Unsupported` のエラーで止まります。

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
import { run } from './rs-interpreter-0.2.13.js';
const r = run(source, { stdin: '3 4\n', lang: 'en' });
if (r.status !== 'ok') console.error(r.error.message);
```

### CLI

```
node rs-interpreter-cli-0.2.13.mjs [選択肢] program.rs [input.txt]
```

- プログラムの出力は標準出力へ、エラーの文面（`error.message`）とスレッドの panic は標準エラーへ書きます
- `input.txt` は標準入力として渡します。省いたときは、**プログラムのソースに `stdin` の語（大文字小文字を問わない）があるときだけ**、標準入力（パイプ・リダイレクト）を読みます。端末なら読まずに空です。標準入力を使わないプログラムは、標準入力を待たずに終わります（閉じない標準入力のつながった所で止まらないように）

| 選択肢 | 意味 |
|---|---|
| `--lang en\|ja` | エラーの文面の言語（既定 `ja`。`--lang=en` の形も可） |
| `--max-steps N` | 記録するステップの数の上限（既定 50000。`0` は上限なし） |
| `--trace FILE` | `{ version, status, output, error, exitCode, trace }` を JSON で FILE に書く（`trace` は `traceToJSON` の形、`exitCode` は `run` の結果のもの）。エラーで止まっても書く |
| `--no-env` | `--trace` で書くトレースから、各ステップの変数を省く（`--trace` がなければ何もしない） |
| `--version` | `rs-interpreter 0.2.13 (core …, commit …)` の 1 行を書いて終わる |
| `--help`・`-h` | 使い方を書いて終わる |

終了コード（`rustc` で作ったプログラムを動かしたときと同じ。本物にない終わり方は `1`）：

| コード | いつ |
|---|---|
| `0` | `status` が `ok`（`--version`・`--help` も） |
| `1` | 構文の誤り・コンパイルエラー・借用のエラー・まだ扱えない書き方・main が `Err` を返した・上限 |
| `101` | panic（`error.type` が `Panic` で始まる） |
| `134` | 深すぎる再帰（`error.type` が `StackOverflow`） |
| `2` | 使い方の誤り：`program.rs` がない・読めない、知らない選択肢、選択肢の値がない・誤り（`--lang fr`・`--max-steps -1`）、引数が多すぎる、`--trace` の FILE に書けない |
| `70` | インタープリターの内部エラー（`status` が `internal-error`） |

どの終わり方かは、`--trace` の `status` と `error.type` で分かります。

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
| `VERSION` | 版の文字列（`'0.2.13'`） |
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
  status,        // 下の表の 5 つの値のどれか
  output,        // 標準出力の行の配列（各行は改行を含まない）
  stdout,        // 標準出力そのもの
  stderr,        // 標準エラー（スレッドの panic の文面。main のエラーは error に入る）
  error,         // status が 'ok' なら null。ほかは下の形
  exitCode,      // status が 'ok' なら 0。エラーで止まったら null
  trace,         // トレース（createDebugger・traceToJSON に渡す。中身の形は約束しない）
  steps,         // trace.length
  threadPanics,  // スレッドの panic の一覧（なければ []）
  version,       // VERSION
}
```

エラーで止まったときも、止まるまでの `output`・`stdout`・`trace` が入ります。`status`・`error` の 4 つの欄（`type`・`message`・`line`・`column`）・`exitCode` は、ほかの言語のインタープリターと同じ形です。

### `status` の値

| `status` | いつ | `error.type` |
|---|---|---|
| `ok` | 最後まで動いた（スレッドの panic があっても main が終われば `ok`） | （`error` は `null`） |
| `syntax-error` | 実行の前に止まった：構文の誤り・型などのコンパイルエラー・借用のエラー・まだ扱えない書き方（トレースは空） | `SyntaxError`・`CompileError`・`BorrowError`・`Unsupported` |
| `runtime-error` | 実行の途中で止まった：panic・main が `Err` を返した・深すぎる再帰・まだ扱えない書き方 | `Panic` で始まる名前・`MainError`・`StackOverflow`・`Unsupported` |
| `step-limit` | 記録するイベントが `maxSteps` を超えた | `null` |
| `internal-error` | インタープリターの中の誤り（このツールの不具合。投げずに返す） | `null` |

### `error.type` の値

| `error.type` | いつ | 本物の Rust では |
|---|---|---|
| `SyntaxError` | 構文の誤り | `rustc` が終了コード 1 |
| `CompileError` | 型などのコンパイルエラー（`arithmetic_overflow` などの lint も） | `rustc` が終了コード 1 |
| `BorrowError` | 借用のエラー（`code` が `E0373`・`E0381`・`E0382`・`E0384`・`E0499`・`E0502`・`E0503`・`E0505`・`E0506`・`E0507`・`E0515`・`E0596`・`E0597`・`E0716`） | `rustc` が終了コード 1 |
| `Unsupported` | このツールがまだ扱わない書き方（実行の前なら `syntax-error`、途中なら `runtime-error`） | （本物では動くことがある） |
| `Panic:IndexOutOfBounds` | 添字の外（`v[i]`・範囲の外のスライス） | 終了コード 101 |
| `Panic:Unwrap` | `None` や `Err` への `unwrap()` | 終了コード 101 |
| `Panic:Overflow` | 整数のあふれ（`attempt to add with overflow` など） | 終了コード 101 |
| `Panic:DivideByZero` | 0 での割り算・余り | 終了コード 101 |
| `Panic:Assertion` | `assert!`・`assert_eq!`・`assert_ne!` | 終了コード 101 |
| `Panic:BorrowError` | `RefCell` の借用の重なり（`already borrowed`） | 終了コード 101 |
| `Panic` | ほかの panic（`panic!`・`expect`・`unreachable!`・`todo!` など） | 終了コード 101 |
| `MainError` | main が `Err` を返した | 終了コード 1、標準エラーに `Error: …` |
| `StackOverflow` | 再帰が深すぎて止めた | 終了コード 134 |

panic はどれも `error.type.startsWith('Panic')` でまとめて見分けられます。

### `error` の形

```js
{
  type,      // 上の表の error.type。step-limit・internal-error では null
  message,   // lang の言語の全文（画面のエラー欄と同じ）
  line,      // 本物が指す行（1 から）。分からなければ null
  column,    // 本物が指す列（1 から）。分からなければ null
  code,      // 'E0382' などのエラーの番号。番号のないもの（panic・上限など）は null
  title,     // 本物の見出しの文（例：'borrow of moved value: `s`'・'index out of bounds: the len is 1 but the index is 3'）。internal-error では null
  ja,        // 日本語の全文（初学者向けの説明 + 本物の文面）
  en,        // 英語の全文（本物と同じ文面）
}
```

はじめの 4 つ（`type`・`message`・`line`・`column`）はほかの言語と同じ欄、あとの 4 つ（`code`・`title`・`ja`・`en`）は Rust のための欄です。

`en` の例：

- 借用のエラー：`error[E0382]: borrow of moved value: \`s\`` に ` --> src/main.rs:L:C` の行が続く
- panic：`thread 'main' panicked at src/main.rs:L:C:` に文面が続く（スレッドの番号と `note: run with RUST_BACKTRACE…` の行は除く）
- `MainError`：`Error: ParseIntError { kind: InvalidDigit }`
- `StackOverflow`：`thread 'main' has overflowed its stack` と `fatal runtime error: stack overflow, aborting`
- `step-limit`：`Execution stopped: exceeded the maximum of 50000 steps`（数は `maxSteps`）
- `Unsupported`：本物の文面はないので、このツールの英語の文面
- `internal-error`：`internal error: …`（このツールの不具合です。知らせてもらえると助かります）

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
| `Rc<T>`・`Arc<T>` | `rc` | `id`（同じ箱は同じ数）・`strong`・`value`。`Weak` を作った箱には `weak`（`Weak` の数）も付く。同じ箱が入れ子で 2 度目に出たら `value` の代わりに `cycle: true` |
| `Weak<T>` | `weak` | `id`（指す `Rc` の箱の数。指す箱がなければ `null`）・`alive`（中身がまだあるか）。中身は書かない |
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

- 今の版は `0.2.13` です。版は `VERSION` と、配るファイルの名前にあります
- 0.x の間は、**トレースの形と値の JSON の形を、2 つ目の数を上げて（0.2.0 → 0.3.0）変えることがあります**。`run` の結果のキー・`status` の値・CLI の選択肢と終了コードを変えるときも、2 つ目の数を上げます。3 つ目の数（0.2.1・0.2.2・0.2.3・0.2.4・0.2.5・0.2.6・0.2.7・0.2.8・0.2.9・0.2.10・0.2.11・0.2.12・0.2.13）は、今までの形を変えない直しだけです（前は止めていた書き方を扱うようになり、新しい値の形が加わることはあります。`0.2.9` の `Weak` など）
- `0.1.0` からの変わり方（`0.2.0`）：`status` の値を上の 5 つにし、`error` の `kind` をなくして種類を `error.type` に入れ、結果に `exitCode` を足し、CLI の終了コードを本物に合わせ（panic は 101・深すぎる再帰は 134・内部エラーは 70）、インタープリターの中の誤りを投げずに `internal-error` で返すようにしました
- `0.2.1`：結果の形は変えず、`Box`・`Rc` を通したフィールドのメソッド・書き込み・移動、`Box<Vec<T>>` への添字の書き込み、変数でない受け手の `Box` のメソッドを、本物と同じ結果になるように直しました
- `0.2.2`：結果の形は変えず、連結リスト・木でよく書く形（フィールドの `Option` への `None` の代入と `as_ref`・`take`・`as_mut`、参照でたどる `match &cur.next`・`while let Some(b) = &cur.next`、`&Box<T>` を `&T` として渡すこと、`cur = cur.next.as_mut().unwrap()`）を、本物と同じ結果になるように直しました
- `0.2.3`：結果の形は変えず、`Rc` の値を `&` で借りて中の型として使うこと（`let a: &P = &rc`・`show(&rc)`）と、`Box`・`Rc` の変数の中身を借りる `&*b`・`&*rc` を、本物と同じ結果になるように直しました（前は型が合わないエラーか「まだ扱えません」で止まりました）。画面のメモリのタブで、箱の中を指す参照の矢印がヒープの箱を指すようにした直しは、`traceToJSON` の参照の形を変えません
- `0.2.4`：結果の形は変えず、整数の `div_euclid` を使えるようにしました（前は「まだ扱えません」で止まりました）
- `0.2.5`：結果の形は変えず、`for` の要素をパターンで分ける形（`for (a, b) in [(1, 2)]`・`for &(a, b) in &v`・`for (i, (a, b)) in v.iter().enumerate()` など）、一時の配列の参照（`for x in &[1, 2]`）、`HashMap` を値で回す形、参照の引数の `v.iter()` を使えるようにしました。値で回した要素の `drop` と `Rc` の数、同じ名前が 2 つあるパターン（E0416）も、本物と同じ結果になるように直しました
- `0.2.6`：結果の形は変えず、残っていた形を使えるようにしました。`..` と `_` のあるパターン（`let (a, ..) = t`・`Some((a, _))`）、参照を分ける `let (a, b) = &t`、`VecDeque`・`BinaryHeap`・`HashSet`・`HashMap`・`BTreeMap` の `iter()`・`into_iter()` とアダプター、`q[i]`、入れ子のコレクションや `Option` などの `clone()`、`max_by_key`・`min_by_key`・`find`、`use std::collections::{…}` です。`&mut` の引数を回している間の借用、コレクションに入れた参照の借用、`Box` の中を借りている間の `drop` も、本物と同じ番号のエラーになるように直しました（前は通っていたものがあります）
- `0.2.7`：結果の形は変えず、値の比べ方（`==`・`!=`・`<` など）を本物と同じにしました。`Vec` と配列・スライスの比較（`vec![6] == [6]`）、`!(&b)`、一時的な値の参照を渡した先での `last()`・`get()`・`iter()` など（`p(&f())`）が使えます。`Vec` どうしの `==` がいつも `true`、`<` がいつも `false` になるなど、黙って違う結果になっていた比較も直しました。片付けるときに出力や参照の数が変わる値（`Drop` を実装した値・`Rc` など）を変数に入れずに借りる形は、「まだ扱えません」で止まるようにしました（前は、片付けが抜けたまま動いていました）
- `0.2.8`：結果の形は変えず、変数に入れない値の片付けを本物と同じにしました。`Drop` を実装した値と `Rc` を、文・条件式などの終わりで片付けます（`g();`・`f().len()`・`v.pop();`・`v.clear()`・`match o() { Some(_) => … }` など。前は `drop` の出力や `Rc` の数の変化が抜けていました）。`0.2.7` で止めていた `p(&f())`・`p(&Rc::new(5))` も動きます。`if c.borrow().len() == 2 { c.borrow_mut().push(3); }` が誤って panic するのも直しました。panic のときの `drop` も出力します。片付けの数が合わないときは、違う出力を返さずに「まだ扱えません」で止まります
- `0.2.9`：`Weak` を扱うようにし、値の形に `kind: 'weak'` と、`Weak` を作った `Rc` の `weak` を足しました（ほかの値の形は変えていません）。`0.2.8` で「まだ扱えません」と止めていた `let r = &f();`（一時の値が変数と同じだけ残る形。延びない形は E0716）、`vec![D(1), panic!()]` のような作りかけの値、`f().pop()`・`for d in f()`・`D(1).get()`（変数でない受け手）も動きます。`a.borrow_mut().next = …`・`t.borrow_mut().kids.push(k)`・`self.nodes[i].next.push(j)` のように、`borrow_mut()` や要素の先を書き換える形も動きます。`Rc` の中の構造体が `RefCell` のフィールドを持つと、書き換えた後もトレースの値が古いままだった不具合を直しました。`fn name(&self) -> &str { &self.name }` を誤って E0308 にしていたのも直しました
- `0.2.10`：値の形は変えていません。`swap_remove`・`drain`・`split_off`・`last_mut`、`&mut [T]` の `sort`、`Rc::try_unwrap`・`get_mut`・`make_mut`、`Rc<str>`、`Rc<Vec<T>>` の `a[0]`、`let Point { x, .. } = p;`、`std::mem::take` などが動くようになりました。**`v[0] = v.pop().unwrap();` のように、代入の右が左と同じ変数を変えると、その変更が消える誤り**を直しました（止まらずに違う結果になっていました）。`v[v.len() - 1] = 5;`・`v.swap(0, v.len() - 1);`・`v.push(v.pop().unwrap());` は、本物と同じ借用のエラー（E0502・E0499）になります（前はそのまま動きました）
- `0.2.11`：値の形は変えていません。`#[derive(Default)]`・`impl Default`・`T::default()`、`..S::new()`、フィールドを 1 つ借りたまま別のフィールドを変える形、`&mut *r`、`Rc::new_cyclic`、`HashMap::from([…])`、`with_capacity`・`resize`・`insert_str`・`for_each`・`unwrap_err` などが動くようになりました。**`&mut self` を通したフィールドの借用を検査していなかった誤り**を直しました。`for x in &self.v { self.add(*x); }`・`let mut it = s.chars(); s.push('c'); it.next();`・`for x in &b`（`b` は `Box<Vec<T>>`）は、本物と同じエラー（E0502・E0502・E0277）になります（前はそのまま動きました）
- `0.2.12`：値の形は変えていません。**`(1..=3).map(…)`・`sum()`・`count()` など、`..=` の範囲をイテレーターとして使うと最後の要素が落ちていた誤りを直しました**（`0.2.11` までは、エラーなしで違う結果でした。`for i in 1..=3` は前から正しい）。受け取ったクロージャを `&F`・`&mut F` で別の関数に渡して呼ぶ形、値のまま次の関数に渡す形、`parse` を使うクロージャを `map` に渡す形（関数の中でスタックがあふれていました）、型を書かない `let v = ….collect();` を後の使い方（関数の引数・終わりの式・`return`）から決める形、型の `HashMap::<K, V>`、文字列の `find`・`contains`・`starts_with`・`ends_with` に char の並び（`&[char]`・`[char; N]`）を渡す形、`let m: &[char] = &[';', ','];` を扱います。`g(|x| x + v[0], &mut v)` は、本物と同じ E0502 になります（前は動いていました）
- `0.2.13`：値の形は変えていません。型引数 `T` とクロージャの両方を受ける関数（`fn g<T, F>(o: &F, a: T) where F: Fn(T) -> bool`）で、受け取ったクロージャを `&F`・`&mut F` で別の関数に渡して呼ぶ形が、内部エラーで止まっていたのを直しました（`Fn(T)`・`Fn(&T)`・`Fn(&T, &T)` など、クロージャの引数の型が型引数のとき）。同じ関数に、受け取ったクロージャを値のまま渡す形（`g(o, a)`）と、`g(3, &|x| x + 1)` と渡す形も扱います
- `rs-interpreter.js` は、出した最新の版と同じ中身です。形が変わって困らないように、使うときは版の付いた名前（`rs-interpreter-0.2.13.js`）を読むことを勧めます
- `BUILD` は `{ version, core, commit, rustc, date }` です。`core` は中に含めた共通コアの版、`commit` は作ったときのコミット（40 桁）、`rustc` は結果を比べた本物の `rustc` の版、`date` は作った日です
