**日本語** | [English](2026-microsoft-typescript-7-1.md)

# TypeScript 7.1の新APIと移行時に確認する型検査・出力の変更

## 概要

Microsoftは2026年12月17日にTypeScript 7.1正式版を発表した。新しいコンパイラAPIと、Vueなどのファイル内のコードを型検査できるコンテンツマッパーを導入した。移行時には、従来通っていたジェネリック型に新しい診断が出る場合と、型検査を通っても実行時にファイルを読み込めない場合の両方を確認したい。[正式版発表](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)

## 実務向け6行

1. ビルド時間は同じ条件で測る。Microsoftが既定の型検査4スレッド、`--noEmit` で5件のコードベースを測定したところ、7.0から7.1で所要時間は16.9〜54.2%、メモリ使用量は26.6〜49.2%減った。記事の「約10倍」は6系と7系の比較。JavaScript出力やバンドルを含むCI全体は別に測る。[公式の性能表](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/#optimizations)
2. 分配条件型で使う制約を点検する。下の例では `"red"` は元の共用体に含まれるが、分配後の `"blue"` には代入できない。7.1はこの不整合を型の定義時に検出する。分岐ごとに必要な制約を確かめ、期待する型が残るかもテストする。[実装PR](https://github.com/microsoft/TypeScript/pull/64237)
3. 出力先で動的インポートを実行する。`--rewriteRelativeImportExtensions` と新しい `--disableDynamicImportExtensionRewriting` を併用すると、静的インポートと文字列リテラルの `import("./a.ts")` は `.js` に変わる。変数を渡す `import(path)` は実行時の書き換えがなくなるため、呼び出し側で出力先に合うパスを渡す。[実装PR](https://github.com/microsoft/TypeScript/pull/65289)
4. インポート属性の型とファイルの存在を別々に確認する。`declare module "*" with { type: "text" }` のような宣言をアプリ側に置くと、属性に応じた型を指定できる。一致したファイルの存在は保証されない。安定版の `es2026` と提案段階の機能を含む `esnext` も区別し、実行環境での対応を確認する。[公式発表](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)
5. コンテンツマッパーは外部コードを実行する。`tsconfig.json` の `contentMappers` に登録し、CLIでは `--runExternalCode` を付ける。指定しなければマッパーは無視される。VS Codeではワークスペースの信頼と実行許可が必要。導入時には信頼できるパッケージを選び、CIとエディターの両方で同じ埋め込みコードのエラーを検出できるか確認する。[公式ガイド](https://www.typescriptlang.org/docs/handbook/content-mappers/introduction.html)
6. ツール開発では `typescript/sync` と `typescript/async` を処理に応じて選ぶ。差分更新にはスナップショットを使い、更新前後の型検査器やノードを混ぜない。Go側のリソースを解放するため、APIやプログラム、スナップショットを `using` などで明示的に破棄する。ブラウザーやWASI向けのコンパイラ配布は実験段階。[APIとWebAssemblyの説明](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)

## 出典と確認範囲

2026年12月19日JSTに発表本文、性能表、コンテンツマッパーの公式ガイドを確認し、Windows x64、Node.js 26.15.1の一時環境で次の例を検証した。

```ts
type Pair<Pool, Choice extends Pool> = [Pool, Choice]
type Spread<Pool, Choice extends Pool> =
  Pool extends Choice ? never : Pair<Pool, Choice>
type Example = Spread<"red" | "blue", "red">
```

- `tsc --strict --noEmit` で7.0.2は成功し、7.1.2は `Pair<Pool, Choice>` の第2引数に `TS2344` を報告した。偽の分岐を `[Choice] extends [Pool] ? Pair<Pool, Choice> : never` にすると両版で通る。この例の結果は `never` となるため、意図した仕様かは別途判断する。7.1.2の同期APIでも修正前後の診断を確認した。
- 7.1.2の `--target es2026 --module esnext` で、変数に `"./a.ts"` を入れた例を出力した。相対拡張子の書き換えを有効にするとNode.jsで読み込めたが、動的な書き換えを無効にすると変数経由だけが `ERR_MODULE_NOT_FOUND` になった。別の例では存在しないMarkdownファイルも、上記の宣言に一致する属性付きなら型検査を通り、属性を外すと `TS2307` になった。
- Microsoftの性能測定は再現していない。個別のマッパー、VS Code、WebAssembly版の動作は未検証。

[テーマ索引](README.ja.md)
