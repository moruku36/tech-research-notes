**日本語** | [English](2026-anthropic-ai-research-safeguards.md)

# AnthropicのAI研究向け安全策と次期Opusの事前学習研究制限

## 概要

AnthropicのSam McCandlishは2026年12月18日、次期Claude Opusから大規模言語モデル（LLM）の事前学習研究をブロックする方針を発表した。これとは別に、Fable 5.2の公開時から、一般提供モデルの訓練方法を変更している。両施策の目標は、LLM研究開発を支援する能力がOpus 5.5の水準を大幅に超えないようにすること。[公式発表](https://www.anthropic.com/news/expanding-safeguards-ai-research)

同社は、同じ能力をより少ない計算資源で得られる手法は、チップと違い、論文やコードを通じて広まると回収が難しいと説明する。安全策を備えないモデルの開発、人の監督が追いつかない再帰的な自己改善、国家間の技術競争をリスクとして挙げている。

## 実務向け6行

1. 利用目的で影響範囲を判断する。次期Opusでは、モデルの規模を問わず、LLMの事前学習に関わるデータ、トークナイザー、モデル構造、最適化手法、スケーリングの研究が対象。全利用者に既定で適用する予定で、具体的な提供日は発表にない。
2. 周辺業務の誤判定も記録する。一般的なコード作成や、推薦・不正検知などLLM以外の機械学習は対象外。次期Opusでは強化学習とカーネル開発の大半もブロックしない方針だが、将来は強化学習にも制限を広げる可能性がある。[対象と例外](https://www.anthropic.com/news/expanding-safeguards-ai-research)
3. 評価時には指定モデルと実際の応答モデルを記録する。ブロックは利用者に表示され、Claudeアプリでは旧モデルへ自動で切り替わる予定。APIでの切り替えは開発者が選択する。現行APIでは拒否が通常の応答として返るため、HTTPの成否に加えて `stop_reason` と `stop_details.category` を確認する。[拒否とフォールバックの仕様](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)
4. ブロックが出ない作業もモデル更新時に再評価する。公開モデルの訓練変更は、事前学習手法、AIの構造、カーネル開発について学ぶ知識を制限する。リクエストごとの判定とは独立しており、カーネル開発は両施策の違いが表れる例。[訓練方法の説明](https://www.anthropic.com/news/expanding-safeguards-ai-research)
5. 社内評価が測った範囲を確認する。Fable 5.2と訓練変更を加えない比較版を最大の推論強度で評価したところ、DeepSWEは75.9対77.3点、社内PRは82.9対85.0点。コーディング2項目と機械学習2項目の課題ごとの差を集計した95%信頼区間はいずれもゼロを含む。この結果から次期Opusの誤ブロック率や個別業務での同等性は分からない。[図2](https://assets.claude.com/c7e5de93cc95a781d34ff51c027c46618527426e.png)
6. 社内研究には別の管理策がある。社内研究モデルは上記2施策の対象外。同社は最先端の能力を更新したモデルの訓練後14日間、後継モデルの能力向上研究に使わない措置を試行している。安全性研究には使用できる。次の大規模事前学習を2026年11月から2027年1月へ少なくとも6週間延期した判断も、製品の提供日とは別の話である。[12月のリスク報告20〜21ページ](https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf#page=20)

## 出典と確認範囲

- 2026年12月19日JSTに[発表全文](https://www.anthropic.com/news/expanding-safeguards-ai-research)、[図1の正直さと誤情報の評価](https://assets.claude.com/58c4f529037701c4a6c51983dc9474d506e9df69.png)、[図2の課題別比較](https://assets.claude.com/c7e5de93cc95a781d34ff51c027c46618527426e.png)、現行API文書、12月のリスク報告の該当節を確認した。現行API文書は拒否分類に `frontier_llm` を挙げる。次期Opusでの具体的な応答や切り替え先は未確認。
- 社内評価の再現、実機でのブロックと切り替えの確認、研究開発の加速をどれだけ抑えられるかの独立検証は行っていない。

関連ノートは[Claude Fable 5.2／Mythos 5.2の評価](../articles/2026-anthropic-fable-mythos-5-2.ja.md)と[再帰的自己改善の証拠](../articles/2026-rsi-evidence-review.ja.md)。

[テーマ索引](README.ja.md)
