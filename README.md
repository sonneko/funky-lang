# Funky

Funky は静的型付けの関数型言語です。正規実装は [`src/`](src/) の TypeScript コンパイラーです。Funky の型と副作用を検査し、生成した TypeScript を strict モードで検査してから JavaScript に変換します。Node.js の CLI とブラウザー版 [Playground](website/) は同じ文法・型検査・コード生成処理を使います。

## すぐに試す

Node.js 22.18 以降の 22 系または 24 以降を使用します。CI と同じバージョンは `.nvmrc` を参照してください。

```sh
npm ci
npm run funky -- run examples/draft-0.2/02-collections.funky
# sum of doubled evens: 24
```

```funky
using printLine from "std/io";
using intToString from "std/text";

main >! $Unit is printLine (intToString (add 20 22));
```

## CLI

```sh
npm run funky -- check examples/draft-0.2/02-collections.funky
npm run funky -- compile examples/draft-0.2/02-collections.funky -o /tmp/collections.ts
npm run funky -- run examples/draft-0.2/02-collections.funky --cwd .
```

`run` は引数のない `main` を評価します。整数の戻り値（0〜255）は終了コードになり、標準出力には `printLine` を使います。CLI の `std/io` は実ファイルを読み書きします。`--cwd` は相対パスの基準であり、アクセス制限ではありません。信頼できるコードだけを実行してください。

標準モジュールは `std/io`、`std/text`、`std/list`、`std/json` です。別の Funky ファイルを `using` でリンクする機能とファイル間の instance 探索は未実装です。

## 開発

```sh
npm run check  # コンパイラーとテストの型検査
npm test       # パーサー・型検査・実行・診断のテスト
npm ci --prefix website
npm run dev --prefix website
```

- [言語仕様 Draft 0.2](docs/language-spec.md) / [形式文法](docs/grammar.ebnf) / [サンプル](examples/draft-0.2/)
- [文法定義](src/funky.peggy) → [パーサー](src/parser.ts) → [AST](src/ast.ts) → [型・副作用検査とコード生成](src/transpile.ts)
- [Node.js API](src/compiler.ts): `compile`、`transpileSource`、`run`。`run` の第2引数で入出力、引数、ホスト関数、制限時間を指定できます。
- [CLI](src/cli.ts) / [テスト](tests/compiler.test.ts) / [Playground の開発手順](website/README.md)
