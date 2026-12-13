# Draft 0.2 の例

[言語仕様](../../docs/language-spec.md) のサンプルです。リポジトリ直下で `npm ci` の後に次を実行します。

```sh
npm run funky -- run examples/draft-0.2/02-collections.funky
```

`main` を持たない例は `run` の代わりに `check` を使います。

- `01-records-and-currying.funky` — 名前付きデータ、ジェネリック型、部分適用
- `02-collections.funky` — `List`、高階関数、`foldLeft`
- `03-file-processing.funky` — `std/io`、`Result`、`match`、`for`
- `04-protocols.funky` — `^Show` の instance、prelude の `^Eq`
- `05-json-config.funky` — JSON、`Option`／`Result` のパターン分岐
- `modules/` — 相対パス import と import alias の仕様例。構文解析のみ対応し、ファイル間のリンクは未実装です。
