# RsVisualizer

Rust のプログラムの実行過程を、ステップごとに可視化する、プログラミング教育用の Web アプリです。
変数・所有権と借用・ヒープの箱と矢印・スタック・スレッドなどを 12 種類のビューで見られます。

- サイト：https://tntetsu.github.io/RsVisualizer/
- 使い方：https://tntetsu.github.io/RsVisualizer/manual.html（English: https://tntetsu.github.io/RsVisualizer/manual.en.html）
- 扱う範囲：The Rust Programming Language の 3〜6・8〜10・13・15・16 章（所有権・借用・ライフタイム・`Option`・`Result`・トレイト・クロージャ・イテレーター・`Box`・`Rc`・`RefCell`・スレッドなど）
- 実行の出力・panic・コンパイルのエラーは、本物の `rustc` と同じになるように確かめています。範囲の外の書き方は「まだ扱えません」と表示して止まります

このリポジトリには、公開用にビルドしたサイトだけを置いています。

## ライセンス

MIT（[LICENSE](LICENSE)）。同梱したライブラリのライセンスは [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)。
