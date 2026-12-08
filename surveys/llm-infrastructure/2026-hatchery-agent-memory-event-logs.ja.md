**日本語** | [English](2026-hatchery-agent-memory-event-logs.md)

# Hatcheryの原ログ検索によるエージェント記憶

## 概要

- Hatcheryは、事前に事実を抽出したりwikiを作ったりせず、必要になった時点でエージェントが原ログを検索する方式を評価した。
- 全文検索と読み取り専用SQLは有力な比較基準になるが、記事のLongMemEval V2では別の履歴検索方式が上回った。
- 頻出情報のキャッシュ、索引、原ログの3層構成は今後の設計案であり、記事では一体として評価していない。

## 実務向け6行

- 事前の抽出や整理を加える前に、原ログを直接検索する方式を比較基準にする。
- 同じ課題とモデル設定で、原ログ検索、検索とwikiの併用、記憶なしを比較する。
- 過去の事実を正しく取り出せるかと、経験を新しい課題に応用できるかを分けて試す。
- 取り込み、索引作成、整理、回答時の処理を分け、精度・モデル費用に加えて遅延も測る。
- 要約から根拠のイベントを参照できるようにし、元の情報や解釈が変われば更新されるか確かめる。
- エージェントが読めるログを絞り、原ログとそこから作った索引・要約の保存期間と削除手順を決める。

## 評価された範囲

記事は5つのベンチマークを扱う。Tardigradeでは課題に応じて、単一のイベントログ、またはセッション横断の索引と元ログをSQLite FTS5と読み取り専用SQLで調べる。Continual Learning Benchの別条件では、課題終了後にログとフィードバックを使ってwikiも更新した。変わるのは外部記憶で、モデルの重みではない。

| 評価 | 記事の報告値と条件 |
| --- | --- |
| DolphinBench | 600課題、GPT-5.6 Luna（high）、採点はGPT-5.6 Sol。原ログ検索は85.7%、報告費用4.73ドルで、取り込み費用の計上はなし。比較先Graphon（84.0%、11.84ドル）は自己申告で、Hatcheryが同条件で再実行した値ではない。 |
| LongMemEval V2 Small Vision | 記事の451問の設定では原ログ方式が79.8%、同じく必要時に履歴を検索するAgentRunbook-Cが81.2%。記事内の比較であり、公式リーダーボードの順位ではない。 |
| Continual Learning Bench | 途中でスキーマが変わるデータベース探索40エピソード、推論設定medium。wiki追加で伸びたモデルがある一方、GPT-6.1 TerraとOpus 5.5では平均の改善が見られなかった。図は試行の最小・最大で、統計的に同等と示したものではない。 |

著者は、頻出情報をキャッシュし、検索しやすい要約を原ログへの索引として使うことを提案する。後から何を聞かれるか分からない段階で根拠を捨てず、検索の手間を減らす狙い。3層を通した費用、遅延、精度は記事では測っていない。

## 出典・確認範囲

- Arjun Kumar、Hatchery、2026-12-02公開。2026-12-08 JSTに一次記事の評価設計・図表の説明・提案、Tardigradeのツール文書、ベンチマークの説明と、公開コード・成果物のREADMEを確認した。
- 数値は記事の報告値。モデルの実行や採点結果の再集計は行っていない。本番での保管費用、応答遅延、権限の強制は未検証。
- [Hatcheryの一次記事](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) · [コードのREADME（コミット固定）](https://github.com/clavia-labs/agent-memory-benchmarks/blob/69d7a69018ba955dbdb06103ea4edf31445393f8/README.md) · [評価成果物の一覧](https://huggingface.co/datasets/clavia-labs/agent-memory-benchmarks/blob/560efcf30a39b87dbbcbe9a32c0e45468984f6f7/README.md)
- [Tardigradeのログ文書](https://tardigrade.sh/docs/libraries/log) · [DolphinBench](https://github.com/mem0ai/dolphinbench) · [LongMemEval V2の論文](https://arxiv.org/abs/2605.12493)

## 関連ノート

[Anthropicのエージェント記憶の解説](2026-anthropic-agent-memory-components.ja.md)には、wikiが原資料検索を補った別の事例がある。
