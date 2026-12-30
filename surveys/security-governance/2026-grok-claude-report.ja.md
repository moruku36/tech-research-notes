**日本語** | [English](2026-grok-claude-report.md)

# Grokの学習にClaudeの出力を使ったとの報道とマスク氏の反論

## 概要

[Redditの投稿](https://www.reddit.com/r/technology/comments/1yxh6vs/spacex_engineers_caught_secretly_training_grok_on/)が紹介した[Forbes記事](https://www.forbes.com/sites/maryroeloffs/2026/12/30/spacex-engineers-caught-secretly-training-grok-on-anthropics-claude-report-says/)（2026年12月30日）は、SpaceXの技術者がGrokの改善にClaudeの出力を使ったという[New York Timesの報道](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html)を取り上げた。根拠として匿名の関係者の証言を挙げている。転載や紹介の数を独立した裏付けの数には含めない。

### 収集の目標と学習の実績

Forbesによると、ある計画ではコードの作成過程を示す例を100万件集めることが目標だった。実際に何件集め、そのうち何件を学習に投入したかは確認できない。外部モデルに作業を依頼した記録だけでは、その回答を別モデルの訓練データに組み込んだかどうかは分からない。

### 何に対する反論か

[Reutersの続報](https://www.streetinsider.com/Reuters/Musk%2Bsays%2Bhe%2Bcut%2Boff%2BAnthropic%2Bat%2BSpaceX%2C%2BTesla%2Bover%2B%27tainted%2Bdata%27%2Bdispute/27526516.html)によると、イーロン・マスク氏は、社内データの扱いを巡って自らSpaceXとTeslaでAnthropicの利用を一時停止し、数日で再開したと説明した。Claude由来とされるコード例の影響はごく小さいとの見解も示した。停止を指示した主体と、出力の学習利用の有無は別の論点だ。Reutersは配信時点でAnthropicから回答を得ていない。

[既出の蒸留対策ノート](2026-openai-adversarial-distillation-defenses.ja.md)は提供者側の対策を扱った。今回の報道から、利用者側がデータの来歴を確認する際の実務を考える。

## 実務向け6行

1. 外部モデルの出力を開発支援、評価、学習のどこで使うか明記する。
2. 利用時点の契約と許可された用途を記録する。
3. 収集目標、保存件数、学習に採用した件数を分ける。
4. 学習に用いたデータセットの版と学習ジョブを対応付ける。
5. アクセス停止の決定者、対象、再開範囲を記録する。
6. 監査結果をまとめる際は、証言と記録で検証できた事実を区別する。

## 出典と確認範囲

2026-12-31 JST追加。Redditのリンク先とForbes、Reutersの記事を確認。NYTの原文と[マスク氏の投稿](https://x.com/elonmusk/status/2138338069463912780)は直接確認できず、報道を介して参照した。学習記録、当事者間の契約、違反の有無は未確認。

[テーマ索引](README.ja.md)
