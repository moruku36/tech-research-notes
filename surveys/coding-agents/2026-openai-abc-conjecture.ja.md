**日本語** | [English](2026-openai-abc-conjecture.md)

# OpenAIのabc予想プレプリントとLeanで確認できる範囲

## 概要

- 互いに素な正の整数が `a + b = c` を満たすとき、`rad(abc)` は `abc` を割る異なる素数の積。古典的なabc予想は、任意の実数 `ε > 0` を固定すると、すべての組で `c / rad(abc)^(1+ε)` を同じ定数 `Kε` で抑えられるというもの。OpenAIの定理Aは、底を2とする6段のべき乗の塔を使った上界と、有理数 `ε > 0` に対して最小の定数を求める有限手順を主張する。探索範囲は巨大で、全探索は実用的でない。論文の数値上界は関連するVojta論文の付録Aに依存する。 [論文 定理A・§13.2](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/The-abc-conjecture-December-11-2026/paper.pdf) · [Vojtaの関連論文](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/Vojtas-conjecture-and-strong-Bombieri-Lang-December-11-2026/README.md)
- 定理Dは、例外を含む対数高さの区間がいくつあるかを抑え、古典的な整数版を別の経路で導く。区間の個数から最後の例外の高さは決まらない。定理B・Cは、変動する二元形式や標識点付き曲線に対する高さ不等式を主張する。定理Bで `XY(X+Y)` を選ぶと任意の固定した数体上のabcが従うという構成で、定理Bの誤差定数の有効性は主張していない。 [論文 定理B–D・§1.4](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/The-abc-conjecture-December-11-2026/paper.pdf)
- 古典的な整数版にはLeanの証明コードがあり、例外の有限性と一様な定数の存在を述べる宣言はGoogle DeepMindのFormal Conjecturesの対応する宣言と一致する。別の `EffectiveABC` には、整数版の明示的な上界、探索の打ち切り条件、最適な定数の計算可能性が登録されている。Leanの打ち切り式とPDFの6段の塔は式が異なる。PDFに書かれた数値上界への厳密な対応と定理B・Cの形式化の範囲は未確認。 [古典版のLean](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/ABC/Main.lean) · [Formal Conjecturesの定式化](https://github.com/google-deepmind/formal-conjectures/blob/main/FormalConjectures/Wikipedia/ABC.lean) · [有効版のLean](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/ABC/Effective/Main.lean) · [打ち切り式の定義](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/ABC/Effective/Statement.lean)
- Mark Vladimir PrizmicはLean 4.34.1とMathlib `d13f23b7` でOpenAIのモジュールを独立にコンパイルしたと報告している。別途公開されたErdős問題373のパッケージは古典的な整数版を取り込み、派生定理の公理検査では `propext`、`Classical.choice`、`Quot.sound` のみが出たとしている。整数版について第三者のビルド報告がある一方、論文全体や数体版を定理ごとに監査した報告はこの資料にはない。 [Zenodoのビルド報告](https://zenodo.org/records/25135074) · [Erdős問題373のパッケージ](https://github.com/markprizmic1-source/erdos373-lean)

## 実務向け6行

- 論文と形式証明を同じコミットに固定してから照合する。
- 数の範囲、根基の定義、定数が何に依存するかを確認する。
- 明示的な上界は、式の定義と参照している関連定理までたどる。
- 再ビルドではLeanとMathlibの版、定理名、依存先を含む公理検査結果を記録する。
- 数体版は、その版の仮定と証明を個別に確認する。
- 第三者によるビルド、論文本文の専門家レビュー、査読誌での採否をそれぞれ記録する。

## 出典と確認範囲

- OpenAI、[*The abc conjecture*](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/The-abc-conjecture-December-11-2026/paper.pdf)。2026-12-11版、82ページ。[2026-12-12の公開履歴](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/history.md#december-12-2026)に掲載。
- 2026-12-13 JSTにPDFの主要定理とLaTeX原稿の§13を読み、Leanの宣言と第三者のビルド報告を照合した。このノートではLeanを再実行していない。論文全体の独立した精査や査読誌での掲載は未確認。 [LaTeX原稿](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/The-abc-conjecture-December-11-2026/build/main.tex) · [Leanの一覧](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/formalization.yaml)
- OpenAIは望月新一の宇宙際タイヒミュラー理論に依存しない証明だとしている。公開履歴はLevent Alpögeと共同研究者が12月7日にClaudeを使った成果を発表したことにも触れている。Quantaの12月11日報道時点で、そちらの公開物は形式化した定理の文までで、対応する証明は未公開だった。 [論文 §1.4–1.5](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/The-abc-conjecture-December-11-2026/paper.pdf) · [公開履歴](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/history.md#december-12-2026) · [Quanta Magazine](https://www.quantamagazine.org/the-ai-avalanche-continues-to-sweep-over-math-20261211/)

## 関連ノート

[ProofPatchとLeanの定理文レビュー](2026-proofpatch-lean-statement-review.ja.md)では、形式化した定理文が本来の主張を表しているかを確認する方法を扱っている。
