**日本語** | [English](2026-nvidia-auto-ontology.md)

# NVIDIA Auto-Ontologyで分析エージェントに業務定義を渡す

## 概要

NVIDIAの2026年12月17日付記事は、業務定義の下書き、レビュー、提供、評価、交換を支援する公開ツール群Auto-Ontologyを紹介している。売上などの業務概念を元データの列、計算式、結合関係に結び付ける。分析エージェントはMCPやRESTを通じて定義を取得し、回答の根拠となるSQLを返せる。記事ではサンプルDBで一連の流れを示している。[NVIDIAの記事](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/)・[リポジトリ](https://github.com/NVIDIA/auto-ontology)

## 実務向け6行

1. 生成された定義は下書きとして扱う。ツールはスキーマや利用できる周辺情報から業務用語と関係を提案する。複数のダッシュボードやエージェントで共有する前に、業務の担当者が集計の粒度、結合の多重度、例外を確認する。[NVIDIAの記事](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/)
2. SQLと元データを一緒に確認する。Wide World Importersの例は、2015年6月、ペンシルベニア州、指定の1商品について、請求明細3行から売上588.80ドルを返す。広告費がなく広告費用対効果を計算できない例も載っている。試行では、正解を確認できる問いと、データ不足で答えられない問いを用意する。[サンプルとSQL](https://github.com/NVIDIA/auto-ontology)・[NVIDIAの記事](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/)
3. 質問、モデル、DBをそろえ、スキーマのみの場合と比べる。text-to-SQLの評価ツールは、生成SQLと参照SQLを実行して結果を照合する。改善した問いと悪化した問いを確認し、トークン使用量やオントロジーの作成・レビュー・更新にかかる工数も別に測る。[評価ツール](https://github.com/NVIDIA/auto-ontology-eval)
4. 順位表の評価条件を確認する。Auto-OntologyとClaude Opus 5.5のBIRD-Interactの24.9%は、Queryトラック410課題のagentic stress・追加質問込みの成績で、主催者の表データでは102/410。BEAVERの14.1%は、サブタスクの注釈を付けないエンドツーエンドのSetting 0での実行精度。いずれもシステム全体の値で、オントロジー単体の寄与は切り分けられない。[BIRD-Interact](https://bird-interact.github.io/)・[BEAVER](https://beaverbench.github.io/)・[NVIDIAの比較表](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/)
5. 回答品質とは別にアクセス範囲を検証する。文書上のMCPツールは読み取り専用。元DBの権限、エージェントが返せるSQLと行、モデル接続先へ渡るメタデータやサンプル値も確認する。[構成資料](https://github.com/NVIDIA/auto-ontology/blob/main/docs/architecture.md)
6. 交換後も指標の意味が保たれるかを確かめる。Apache OssieのYAMLで取り込み・書き出しができる。変換資料では共通の構成要素と、製品固有の拡張やSQL方言を区別している。使う製品間で往復変換し、代表的な計算、結合、実行結果を照合する。[Apache Ossie変換ツール](https://github.com/apache/ossie-converters)

## 出典と確認範囲

- 2026年12月18日JSTに、NVIDIAの記事、実装の公開資料、評価ツール、Apache Ossieの変換資料、両ベンチマークの公開結果を確認した。24.9%に対応するBIRD-Interactの表データも照合した。[BIRD-Interactの表データ](https://bird-interact.github.io/script/task-category-results.js?v=20261213)
- サンプルとベンチマークは再実行していない。手元のデータでの改善、テナントごとの権限分離、製品間での意味の保持は未確認。

関連ノートとして、[Ontology Pipelineでのオントロジー設計](2026-ogawa-ontology-pipeline.ja.md)と[BigQueryデータエージェントのCI/CD](../articles/2026-google-cloud-bigquery-data-agent-cicd.ja.md)を参照。

[テーマ索引](README.ja.md)
