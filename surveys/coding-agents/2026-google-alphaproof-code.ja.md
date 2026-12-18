**日本語** | [English](2026-google-alphaproof-code.md)

# AlphaProof Codeによるlibsignalの機械検証

## 概要

- **何についてのものか** libsignalを対象にしたGoogle DeepMindのエージェント支援形式検証。
- **何を述べているか** 人が承認した仕様、AArch64機械コードのモデル、Leanの証明検査を通じ、選んだ性質をコンパイル済み成果物に結び付ける。
- **留意点** 保証の範囲は対象バイナリ、形式仕様、信頼する前提に依存する。

## 実務向けの読み解き（6行）

- プロトコルの特定の性質を、コンパイル済みコードについて証明できるかを問う。
- エージェントが証明を試みる前に、専門家がLeanの仕様の意味を確認する。
- 受入段階で、承認済みの命題に対する証明をLeanで検査する。
- 技術論文は、モデル化した条件でPQXDHハンドシェイクとTriple Ratchetの特定の性質を示す。
- 研究ハーネスへの応用案は、独立した検証器が受け入れた仕様と成果物を版ごとに記録すること。
- 証明は前提の下で命題を成立させる。仕様の忠実性と網羅性はレビューで確かめる。

## 書誌・確認範囲

Pushmeet Kohli、Swarat Chaudhuri、Google DeepMind発表記事、2026-11-10。技術論文はSwarat Chaudhuri、Andrew Ferraiuoloほか。2026-11-11 JSTに発表記事と技術論文の要旨、検証手順、適用範囲を確認。

## 手法・証拠・限界

11月の報告では、著者らは約650万行の検査済みLean証明コードと、約2.6万行の信頼する仕様・機械語意味論を数えた。これらは当時の成果物の規模を示す値で、証明・レビューの工数は対象によって異なる。対象は特定のlibsignalビルドと実行モデル上の性質で、保証はモデルと前提に依存する。

12月16日投稿のarXiv v1では、第3.5節が約650万行を小規模な実行ファイルに対する初期証明として位置づけている。検証対象を広げ、証明ライブラリを再設計して証明を圧縮した後は約400万行。これを約1.5万行ずつのSignal固有仕様と再利用可能なAArch64/Linuxの意味論が支える。証明行数が減った背景には対象の違いと証明の表現方法の変更がある。表S1が示す検証対象はlibsignal v0.105.4とspqr v1.6.0を使ってビルドした特定のAArch64版libsignal-cli実行ファイルで、保証は論文の前提の下でその成果物に適用される。2026年12月19日（JST）に該当箇所と成果物のリポジトリを確認した。証明の再実行は未実施。[arXiv v1本文](https://arxiv.org/html/2612.26424v1) · [成果物リポジトリ](https://github.com/google-deepmind/code-verification)

## 関連研究・記事

- [AIによる量子プログラム発見と形式検証](2026-formally-verified-quantum-discovery.ja.md)
- [Neuro-Formal Verification](2026-neuro-formal-verification.ja.md)

## 無料の確認計画・活用状態

提案・未実施。自分が管理する小さな決定的プログラムで不変条件を1つ選び、仕様を版固定する。仕様の確認者、想定入力、コードの版、受入条件を残す。次は技術論文の信頼基盤と適用範囲の節を精読する。本ノートでの証明の再実行は未実施。

## 出典

- [DeepMind announcement](https://deepmind.google/blog/introducing-alphaproof-code/)
- [11月の技術報告](https://google-deepmind.github.io/code-verification/)
- [12月のarXiv書誌](https://arxiv.org/abs/2612.26424)

[テーマ索引](README.ja.md) | [読書一覧](../../docs/reading-list.ja.md)
