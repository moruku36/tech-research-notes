**日本語** | [English](2026-karamage-lean-guide-authorization.md)

# Lean 4入門と認可ロジックの検証

## 概要

karamageが12月18日に公開したソフトウェア開発者向けのLean 4入門書。認可規則を題材に、テストの例だけでは方針同士の競合を見落とし得ることを説明し、公開章で2つの真偽値を受け取る認可関数をブラウザ上で扱う。目次では、ルール列を扱う証明、仕様の見直し、CIへの組み込みまでを案内している。[書籍と目次](https://zenn.dev/karamage/books/bd6fad78f81c42)・[無料公開の導入](https://zenn.dev/karamage/books/bd6fad78f81c42/viewer/64f453)

## 実務向け6行

1. 認可の期待結果は実装から独立に決める。公開章は、テストが通っても規則の競合を見落とした例を挙げる。AIに実装やテストを任せる前に、明示的な拒否、有効な許可、該当ルールがない場合の扱いを決める。[無料公開の問題提起](https://zenn.dev/karamage/books/bd6fad78f81c42/viewer/376950)
2. 小さな純粋関数から始める。ブラウザの章では、2つの真偽値の全4通りを計算し、型の表示と小さな証明例を試す。計算結果、型、証明でそれぞれ分かる範囲を確認し、実際に入力値を作る処理は統合テストでも扱う。[無料公開のブラウザ実習](https://zenn.dev/karamage/books/bd6fad78f81c42/viewer/e462a0)・[Leanのブラウザ環境](https://live.lean-lang.org/)
3. 全拒否でも定理が通らないかを確認する。拒否に該当した場合だけを規定すると、それ以外の挙動は自由になる。有効な許可が通る条件と、該当ルールがない場合も仕様に含める。全拒否の題材は有料章の目次にあり、意図する判定条件は無料の問題提起で確認できる。[目次](https://zenn.dev/karamage/books/bd6fad78f81c42)・[無料公開の問題提起](https://zenn.dev/karamage/books/bd6fad78f81c42/viewer/376950)
4. 定理の文と依存する公理を確認する。Lean公式資料によると、#print axiomsで依存先を含む公理を確認でき、sorryAxが出る場合は不完全な証明への依存がある。ツールチェーンを固定し、独立検証では公式資料の手順を参照する。[Lean公式の証明検証資料](https://lean-lang.org/doc/reference/latest/ValidatingProofs/)
5. 証明した関数を実運用の認可経路に対応付ける。実行時の利用者識別と規則の抽出がモデルの前提と一致し、レビュー済みの関数が実際に呼ばれるかを確認する。設定変更やシステム境界には統合テストも必要。公開のブラウザ章は、既に与えられた2つのフラグを扱う例。Cedarの公式資料では、Leanの形式モデルとRustの本番実装を差分テストで照合している。[無料公開のブラウザ実習](https://zenn.dev/karamage/books/bd6fad78f81c42/viewer/e462a0)・[Cedarの検証資料](https://docs.cedarpolicy.com/other/security.html)
6. 形式検証と、その外側の判断を区別する。書籍が例に挙げるAlpögeのリーマン予想については、Lean FROとMathlib Initiativeが11月21日に定理の文と証明を検証したと公表した。Clay Mathematics Instituteは人間による厳密な理解を今後の課題としている。証明の機械検証、論証の理解、広い受容の過程を別々に確認する。[Lean・Mathlib共同声明](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)・[Clay Mathematics Institute](https://www.claymath.org/news/millennium-prize-problems-update/)

## 出典と確認範囲

2026年12月19日JSTに公開ページと無料公開3章の本文を読んだ。有料章は目次まで確認し、本文は未取得。関連するLean公式資料と数学の声明を照合した。書籍内のコードやCIは実行していない。

## 関連ノート

- [ProofPatchとLeanの定理の文のレビュー](2026-proofpatch-lean-statement-review.ja.md)
- [Lean検証器の受理をどう監査するか](../agent-safety/2026-lean-proof-verifier-audit.ja.md)

[テーマ索引](README.ja.md) | [読書一覧](../../docs/reading-list.ja.md)
