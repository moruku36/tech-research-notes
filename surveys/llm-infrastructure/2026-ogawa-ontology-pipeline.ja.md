**日本語** | [English](2026-ogawa-ontology-pipeline.md)

# Ontology Pipeline──オントロジーをどこから作り始めるか

## 概要

- **先に言葉の意味をそろえる。** 小川航平氏の読書ガイドは、Jessica Talisman氏の手法を図書館情報学の実践と結び付けて解説する。書籍と付属のStudioは、用語と定義を決める統制語彙、記述項目を決めるメタデータスキーマ、階層を作るタクソノミー、関連や語彙間の対応を加えるシソーラス、クラス・プロパティ・公理を定めるオントロジー、成果物と実データを統合して問い合わせるナレッジグラフの6段階で構成される。 [スライド2・7〜8・47](https://speakerdeck.com/shisyu_gaku/ha-doko-kara-tsukuri-hajimeru-no-ka-2) · [著者によるStudioの解説](https://www.ontologypipeline.com/studio)
- **何に答えるかを決める。** 小川氏が作った顧客の例では、営業と経理で異なる「顧客」の意味に、それぞれ定義と識別子を付ける。この違いを整理すると、検索時の言い換えで足りるのか、分類や契約に基づく推論が要るのかを判断しやすい。Talisman氏は、AIを候補の抽出や不整合の指摘に使い、定義やモデル化の判断は人が担うと提案している。 [スライド16・49](https://speakerdeck.com/shisyu_gaku/ha-doko-kara-tsukuri-hajimeru-no-ka-2) · [著者によるガバナンスの解説](https://jessicatalisman.substack.com/p/the-ontology-pipeline-refreshed)
- **Studioで示した範囲。** 小川氏は既存のサンプルに用語を1件加え、上位概念と所属スキームをSPARQLで取得した。スライド74によると、用語の追加でトリプルは961件から968件になり、追加後の問い合わせは1行を返した。一部の未記入項目が残っても最終段階を開けたという報告もあり、画面の完了表示だけではデータの品質は判断できない。 [スライド68〜74](https://speakerdeck.com/shisyu_gaku/ha-doko-kara-tsukuri-hajimeru-no-ka-2) · [Ontology Pipeline Studio](https://jesstalisman-ia.github.io/ontology-pipeline/)

## 実務向け6行

- 答えが明確な業務上の問いを選び、根拠を持つシステムを特定する。
- 対象の概念ごとに、優先ラベル、別名、識別子、定義、管理者を記録する。
- 元の項目を共通のメタデータスキーマに対応付け、同じ意味に見える用語も管理者と確認する。
- 語彙をたどる用途にはSKOSを使い、クラスに基づく推論が要る場合は公理を明示する。
- 問い合わせの期待結果とSHACLの検証を個別に試し、それぞれが検知できる誤りを記録する。
- 定義を版管理し、担当者などの事実に有効期間を付け、エージェントが現在と過去を区別できるようにする。

## 実例から判断できること

6段階は設計手法であり、Studioは成果物のつながりを示す。表記の統一や分類をたどることが目的なら、統制語彙やタクソノミーで要件を満たせるかを先に評価できる。W3Cの `skos:broader` は概念間の階層リンクで、クラスの継承には明示的な公理を使う。SHACLは指定した形にデータが合うかを検証する。エージェント記憶への応用では、情報の出典・管理者・有効期間を持たせる設計が紹介されている。承認要件などをオントロジーで表現する場合、その要件を強制するのは実行基盤の役割である。 [SKOS仕様](https://www.w3.org/TR/skos-reference/) · [OWL 2入門](https://www.w3.org/TR/owl2-primer/) · [SHACL仕様](https://www.w3.org/TR/shacl/) · [スライド54](https://speakerdeck.com/shisyu_gaku/ha-doko-kara-tsukuri-hajimeru-no-ka-2)

## 出典と確認範囲

- 小川航平、[「オントロジーは、どこから作り始めるのか」](https://speakerdeck.com/shisyu_gaku/ha-doko-kara-tsukuri-hajimeru-no-ka-2)、2026-12-14公開。2026-12-14 JSTに全80枚の公開トランスクリプトを読み、[小川氏のZenn書評](https://zenn.dev/shisyu_gaku/articles/1a0b070ac5cd00)と[Studioの公開画面の説明](https://jesstalisman-ia.github.io/ontology-pipeline/)を照合した。
- Jessica Talisman、[*Ontology Pipeline: A Framework for Knowledge Engineering*](https://technicspub.com/ontology-pipeline/)、Technics Publications、2026年。版元の紹介、著者の公開資料、上記W3C仕様を確認した。書籍本文の通読とStudioの操作の追試は行っていない。本番での検索品質、回答精度、運用費に対する効果は未確認である。

## 関連ノート

- [AWS re:Invent 2026で発表されたエージェント向けデータ基盤](2026-aws-reinvent-agent-data-foundation.ja.md)
- [Hatcheryのエージェント記憶とイベントログ](2026-hatchery-agent-memory-event-logs.ja.md)

[テーマ索引](README.ja.md) | [読書・活用一覧](../../docs/reading-list.ja.md)
