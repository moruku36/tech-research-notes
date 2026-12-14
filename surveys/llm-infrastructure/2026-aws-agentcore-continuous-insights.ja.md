**日本語** | [English](2026-aws-agentcore-continuous-insights.md)

# AWS AgentCore Continuous Insightsで繰り返す失敗を追う

## 概要

- **仕組み。** オンライン評価は抽出したセッションに `Builtin.FailureAnalysis` を適用する。Agent Insight Storeを有効にすると、OpenTelemetryのサービス名で対象を識別し、似た失敗をグループ化してInsightを更新する。開発者ガイドではアプリケーションとInsight IDの組で特定し、表示名は変わりうるとしている。バッチ評価は選んだデータセットの時点分析である。 [AWSの記事](https://aws.amazon.com/blogs/machine-learning/track-agent-failures-with-continuous-insights-in-amazon-bedrock-agentcore/) · [開発者ガイド](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/insights-how-it-works.html)
- **実演の結果。** AWSは請求処理エージェントの変更前後に、同じサンプル請求100件を1件1セッションで再生した。表の7分類で該当セッション数の合計は73から19に減ったが、情報不足のまま判断を提出した分類は7から17に増えた。合計は分類ごとの件数を足しており、分類をまたぐ重複の除去は示されていない。失敗したセッションの割合や未見ケースでの結果は、この表からは分からない。 [AWSの実演](https://aws.amazon.com/blogs/machine-learning/track-agent-failures-with-continuous-insights-in-amazon-bedrock-agentcore/)
- **費用と対処。** 発表時点でInsight自体への追加料金はなく、結果を作るFailure Analysisは評価の利用料が発生する。原因と修正案は生成された提案であり、AWSは変更前に根拠となるトレースを確認するよう案内する。 [AWSの実演](https://aws.amazon.com/blogs/machine-learning/track-agent-failures-with-continuous-insights-in-amazon-bedrock-agentcore/) · [開発者ガイド](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/insights-how-it-works.html)

## 実務向け6行

- 想定したサービス名と必要なスパンがCloudWatchに届くか確認する。
- 評価費用と、頻度の低い失敗を拾える範囲を見てサンプリング率を決める。
- 件数は評価対象の母数と並べ、リリースや対象集団ごとに比較する。
- アプリケーションとInsight IDで追跡し、分類の変化はトレースで確認する。
- 生成された原因を実際の記録と照合し、評価が読めるデータの範囲も点検する。
- 修正後は未見ケースを使い、悪化した分類と業務結果を確認する。

## 出典と確認範囲

- Shiyu Yuanほか、[AWSの記事](https://aws.amazon.com/blogs/machine-learning/track-agent-failures-with-continuous-insights-in-amazon-bedrock-agentcore/)、2026-12-10公開。[指定の日本語パス](https://aws.amazon.com/jp/blogs/machine-learning/track-agent-failures-with-continuous-insights-in-amazon-bedrock-agentcore/)からも英語本文が配信された。2026-12-15 JSTにオンライン評価の設定と実演を読み、[開発者ガイド](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/online-evaluations-insights.html)を照合した。追試は行っておらず、分類精度、まれな障害の検出までの時間、本番での改善効果は未確認である。

## 関連ノート

- [AWS re:Invent 2026のエージェント群の費用管理](2026-aws-reinvent-agent-fleet-cost-controls.ja.md)

[テーマ索引](README.ja.md) | [読書・活用一覧](../../docs/reading-list.ja.md)
