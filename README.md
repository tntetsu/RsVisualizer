# RsVisualizer

> 🚀 **[Live Demo](https://tntetsu.github.io/RsVisualizer/)** — GitHub Pages でホスト中

> [English README](README.en.md)

> 📖 **[使い方（利用者向けマニュアル）](https://tntetsu.github.io/RsVisualizer/manual.html)** — 画面右上の「?」ボタンからも開けます

Rust のプログラムの実行過程をステップごとに可視化する、プログラミング教育用の Web アプリケーションです。JavaScript 版の [JSVisualizer](https://github.com/tntetsu/JSVisualizer)・Python 版の [PyVisualizer](https://github.com/tntetsu/PyVisualizer)・Java 版の [JavaVisualizer](https://github.com/tntetsu/JavaVisualizer)・C/C++ 版の [CppVisualizer](https://github.com/tntetsu/CppVisualizer)・Go 版の [GoVisualizer](https://github.com/tntetsu/GoVisualizer) と同じ画面・同じ **12 種類の可視化ビュー**で、Rust のプログラムを式・文・関数の呼び出しの各粒度でステップ実行できます。

![RsVisualizer の実行画面](manual/ja/screen-run.png)

ブラウザで開くだけで使えます（Rust のインストールは要りません）。コードはすべてブラウザの中で実行され、サーバーには送られません。

サンプルは 64 本です。本（The Rust Programming Language）の章の順に並び、多くは本に出てくるプログラムをもとにしています。

---

## 特徴

### 所有権と借用をメモリの図で見せる

Rust の入門でいちばんつまずきやすいのは、所有権と借用です。メモリのビューでは、`String`・`Vec`・`Box` の中身をヒープの箱に描き、スタックの変数から矢印を引きます。`let s2 = s1;` で持ち主が移ると `s1` に moved と出ること、`&` で借りた参照が元の変数を指すこと、`Rc` の箱を何人が指しているか（`strong`）、スコープの終わりで値が解放される所が、図で分かります。

| move（`let s2 = s1;`） | 借用（`&String`） | `Rc<T>`（共有された所有） |
|---|---|---|
| ![s1 が moved になり、s2 の ptr からヒープの文字列へ矢印](manual/ja/view-memory-move.png) | ![calculate_length の &String s から main の s1 へ矢印](manual/ja/view-memory-refs.png) | ![Rc の箱に strong 2、a と b から同じ箱へ矢印](manual/ja/view-memory-rc.png) |

### Rust 用に書いたインタプリタと、本物の rustc・rust-gdb との比較

プログラムは、組み込みの Rust のインタプリタ（JavaScript で書いたもの）で動かします。整数の各型（`i8`〜`i128`・`u8`〜`u128`・`isize`・`usize`）とオーバーフローの panic（本物のデバッグビルドと同じ）、`f64` の表示、`String` と `&str`、`Option`・`Result` と `?`、トレイト、クロージャとイテレーター（遅延評価）、`Box`・`Rc`・`RefCell`、スレッドとチャネル・`Mutex`・`Arc` まで、本物の Rust と同じに動きます。

正しさは、同じプログラムを本物の `rustc` でもコンパイル・実行して比べるテストで確かめています。出力と終了のしかた（panic を含む）だけでなく、**rust-gdb で 1 行ずつ取り出した変数の状態の変化**も比べます。

### 借用チェックとエラー

本物の `rustc` と同じく、実行する前にプログラム全体を調べて、所有権と借用の誤りを見つけます（move した値を使う `E0382`、借りている間に変える `E0502`・`E0499`、`mut` のない変数への代入 `E0384`、ぶら下がった参照 `E0597`、`match` の腕の漏れ `E0004` など）。日本語では初学者向けの説明のあとに本物と同じ文面（`error[E0502]: …`）を、英語では本物の `rustc` と同じ文面を表示します。実行時の panic（配列の添字が範囲の外・`unwrap` の失敗・`RefCell` の `already borrowed` など）も本物と同じ文面です。`;` の書き忘れなどの構文の誤りは「Syntax Error」のバッジで、本物と同じ位置と文面（``error: expected `;` …``）を表示します。

![借用中の v に push して E0502 のコンパイルエラーになったところ](manual/ja/error-borrow.png)

### スマートポインタ・スレッド・イテレーター

- `RefCell` は、実行時の借用の状態（`borrow`・`borrow_mut`）をマスで見せます
- スレッドは段を分けて描き、`join`・`recv` で待っている所が分かります。`Mutex` のロックの状態も見せます
- イテレーターの遅延評価は、実行トレースのビューで、`map`・`filter` のクロージャが `collect` の所で交互に呼ばれる様子として見えます

| `RefCell<T>` | チャネル（`mpsc`） | `Arc<Mutex<T>>` |
|---|---|---|
| ![RefCell の borrow と value のマス](manual/ja/view-memory-refcell.png) | ![main と thread の段、rx と tx からチャネルの箱へ矢印](manual/ja/view-memory-channel.png) | ![2 つのスレッドの counter から Arc の箱へ矢印](manual/ja/view-memory-mutex.png) |

### ステップ実行と可視化ビュー

ステップ実行（式・人・文・関数の 4 粒度 × 前後）と 12 種類のビュー（変数・実行トレース・コールスタック・ライフタイム・メモリ・式評価・置換・制御フロー・ヒートマップ・呼び出しツリー・配列・オブジェクト）は JSVisualizer と共通です。詳しくは[マニュアル](https://tntetsu.github.io/RsVisualizer/manual.html)を見てください。

## 使える Rust の範囲

本の 3〜6・8〜10・13・15・16 章の内容を扱います。

型（整数の各型・`f32`・`f64`・`bool`・`char`・`String`・`&str`・タプル・配列・スライス・`Vec<T>`・`HashMap<K, V>`・`Option<T>`・`Result<T, E>`・`HashSet<T>`・`BTreeMap<K, V>`・`VecDeque<T>`・`BinaryHeap<T>`）、`let`・`let mut`・シャドーイング・`const`、`if`（式としても）・`if let`・`while`・`while let`・`loop`（`break` で値を返す）・`for`（範囲・`step_by`・イテレーター・`for (a, b) in &v` のように要素を分ける形）・`let (a, ..) = t`・ラベル付きの `break`／`continue`、`match`（ガード・`|`・範囲・`@`・タプルのパターン）と `matches!`、`?`・`as`、関数（再帰も）、構造体・データを持つ列挙型・`impl` のメソッドと関連関数・`#[derive(Debug, Clone, PartialEq)]`、ジェネリクス・トレイト（既定のメソッド・トレイト境界・`impl Trait`・`dyn Trait`・`Display`・`Drop`）・自分の型のイテレーター（`impl Iterator`）・演算子の多重定義（`impl Add for P`・`Sub`・`Mul`・`Neg`・`AddAssign`）と `PartialOrd`・ライフタイムの注釈、クロージャ（`move`・`Fn`・`FnMut`・`FnOnce`・`|&x|`）、イテレーター（`map`・`filter`・`enumerate`・`zip`・`rev`・`skip`・`fold`・`position`・`find`・`max_by_key`・`any`・`all`・`collect`・`sum` など）、参照の引数（`&Vec<T>`・`&[T]`・`&mut [T]` の添字の読み書き）、スマートポインタ（`Box<T>`・`Rc<T>`・`Weak<T>`・`RefCell<T>`）、スレッド（`thread::spawn`・`join`・`mpsc::channel`・`Arc<T>`・`Mutex<T>`）、キーボードからの入力（`io::stdin().read_line(&mut s)`・`io::stdin().lines()`。読ませる行は、コードの下の入力欄に前もって書いておきます）。

標準のメソッド：数（`abs`・`pow`・`sqrt`・`round`・`checked_add`・`wrapping_add`・`saturating_sub`・`rem_euclid`・`div_euclid` など。定数 `i32::MAX` など）、文字列（`push_str`・`chars`・`trim`・`to_uppercase`・`starts_with`・`replace`・`parse`・`is_empty`・`pop`・`find`・`repeat`・`split`（`for` で回す）・`char_indices` など）、`char`（`is_alphabetic`・`is_ascii_digit` など）、`Vec`（`push`・`pop`・`sort`・`sort_by`・`contains`・`swap`・`insert`・`remove`・`dedup`・`binary_search`・`join`・`get_mut`・`split_at` など）、`HashMap`（`insert`・`get`・`get_mut`・`contains_key`・`remove`・`keys`・`values`・`entry(…).or_insert(…)`・`and_modify` など）、`HashSet`・`BTreeMap`・`VecDeque`・`BinaryHeap`（`contains`・`entry(…).or_insert(…)`・`push_back`・`pop_front`・`front`・`peek`・`union`・`intersection`・`difference` など）、`Option`／`Result`（`unwrap`・`expect`・`unwrap_or`・`is_some`・`is_err`・`map`・`map_err`・`and_then`・`ok_or` など）、道のある名前（`std::mem::swap`・`std::cmp::Ordering`・`std::f64::consts::PI` など）。出力は `println!`・`print!`・`format!`・`write!`・`panic!`・`assert!`・`assert_eq!`、書式は `{}`・`{:?}`・`{:#?}`・`{name}` と幅・桁・寄せ（`{:5}`・`{:>5}`・`{:.2}`・`{:03}`・`{:x}` など）。

まだ使えないもの：文字列を行で区切る `lines`、`split`・`split_whitespace` を `collect` すること（`for` で回せば使えます）、`windows`・`chunks`（添字の `for` で書けます）、関数の引数のタプルのパターン（`let (a, b) = p;` と書けば使えます）、`dbg!`（`println!("{:#?}", …)` で同じものが見えます）、自分の型のイテレーターを借りて回す `for x in &mut c`、自分の型の演算子の `Index`（`p[i]`）と参照どうしの演算（`&a + &b`。数の参照どうしなら使えます）、共有している並びの添字（`Rc` の中の `Vec` の `a[0]`。`a.get(0)`・`a.len()` は使えます）、要素が 2 つ以上の集合の `{:?}` と `iter` の順と、集合の和・積・差を `for` で回す順（本物は実行ごとに変わります。RsVisualizer は入れた順です。和は、前の集合の後に後の集合だけにあるものが続きます）、`into_sorted_vec`、`BufRead` の `lock().lines()`（`stdin().lines()` で書けます）、`read_to_string`、自前の `Deref` の実装（本の `MyBox`。標準の `Box`・`Rc`・`Arc` は、`.` で中のフィールドとメソッドをそのまま使えます）、`Rc::get_mut`（中を変えるときは、`Rc` の中に `RefCell` を入れれば使えます）、`Option` の `as_deref`（`as_ref`・`unwrap` は使えます）、`static`・`thread::scope`・モジュール・async／await・`unsafe`・マクロの定義。範囲の外の書き方は「〜は、まだ扱えません」というエラー（Not Supported のバッジ）になります。後の文で決まる数の型（`let x = 5;` の `x` を後で `i64` の値と足す形など）は型が合わないというエラーになるので、`let x: i64 = 5;` のように型を書いてください。

本物の Rust と違うところ（スレッドは同時には動かない・`HashMap` の順は入れた順・警告は表示しない など）は、[マニュアル](https://tntetsu.github.io/RsVisualizer/manual.html#code)にまとめています。

## ライブラリとして使う

画面と同じ Rust のインタプリタを、画面とは別に使えるように [`lib/`](lib/) に置いています。Rust のプログラムを JavaScript の中で実行し、出力・エラー・実行の記録（トレース）を受け取れます。

- [`lib/rs-interpreter.js`](lib/rs-interpreter.js)（最新の版）・`lib/rs-interpreter-0.2.9.js`（版つき）：ブラウザ向けの 1 つの ES モジュール（ほかのファイルを読みません。Node でも `import` できます）
- `lib/rs-interpreter-cli-0.2.9.mjs`：コマンドラインで動かす CLI（Node 22 以上。`node rs-interpreter-cli-0.2.9.mjs program.rs [input.txt]`）
- [`lib/example.html`](lib/example.html)：利用例（コードを書いて実行し、トレースを表にする HTML 1 枚。[サイトで開く](https://tntetsu.github.io/RsVisualizer/lib/example.html)）

```js
import { run } from './lib/rs-interpreter.js';
const result = run('fn main() {\n    println!("{}", 2 + 3);\n}\n');
console.log(result.status, result.stdout);   // 'ok' '5\n'
```

API（`run`・`createDebugger`・`traceToJSON` など）・エラーの形・値とトレースの JSON の形・CLI の選択肢は、[lib/library.md](lib/library.md) にまとめています。

## 動かし方

このリポジトリには、公開用にビルドしたサイトだけを置いています。手元で動かすときは、このディレクトリを Web サーバーで配信して開きます（ファイルを直接開くと、スクリプトが読み込まれません）。

```bash
python3 -m http.server 8000   # http://127.0.0.1:8000/
```

## ライセンス

[MIT](LICENSE)。同梱したライブラリのライセンスは [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)。
