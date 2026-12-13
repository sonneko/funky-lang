# Funky Playground

[`src/`](../src/) のコンパイラーを使うブラウザー版です。リポジトリ直下で次を実行します。

```sh
npm ci --prefix website
npm run dev --prefix website
npm test --prefix website
npm run build --prefix website
npm run preview --prefix website
```

CodeMirror でソースを編集し、Run または Ctrl/⌘ + Enter で実行します。構文解析、型・副作用検査、生成した TypeScript の strict 検査と JavaScript への変換はすべてブラウザー内で行います。文法と TypeScript の型定義、フォントはビルドに含まれます。

プログラムは実行ごとに新しい Web Worker で動き、2.5 秒で停止します。`std/io` は Virtual files に指定した JSON（ファイル名から文字列への対応）を読み込みます。書き込みはその実行内だけで有効です。ホストのファイルは変更しません。

ビルド先はリポジトリ直下の `dist/` です。`main` のチェックに成功した成果物を GitHub Pages に公開します。
