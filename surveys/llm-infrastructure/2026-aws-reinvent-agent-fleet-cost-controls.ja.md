**日本語** | [English](2026-aws-reinvent-agent-fleet-cost-controls.md)

# AWS re:Invent 2026──エージェント群の費用観測と制御

## 概要

- **推論予算と振り分け。** 限定プレビューのAmazon Bedrock GatewayはリクエストをIDに結び付け、予算到達後はGateway経由のモデル呼び出しを止められる。smart routingも別の限定プレビューで、同一モデル系列の最上位を常時使う場合に比べ、初期試験で同程度の品質を保ち推論費が40〜50%低かったとAWSは報告する。シャドーモードでは本番トラフィックで振り分け先と削減見込みを確認できる。 [AWSの発表](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/)
- **費用の可視化。** AgentCore Observabilityは推論・計算・メモリ・Gateway・ツールの費用をセッション、トレース、スパン単位で推計する。AWS Agent Registryのフリート費用表示は、プレビュー開始時点でAgentCore Runtimeのエージェントが対象。両プレビューの対象地域はオレゴン、バージニア北部、オハイオ。CloudWatchは推計値で通知を行い、モデル呼び出しを止める予算制御とは別に扱う。 [AgentCore費用可視化の発表](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/)
- **フリートの統制。** Registryの一覧はより広い環境を対象とし、EKSの未登録エージェント検出はプレビュー。隔離による既存セッションの終了と新規セッションの遮断は、発表上はAgentCore Runtimeのエージェントが対象である。AWSはAgentCore PolicyとStrands Boxも実行時に制御する層として紹介している。 [Registryの発表](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/) · [re:Invent総括](https://aws.amazon.com/blogs/machine-learning/reinvent-2026-recap-control-ai-costs-and-govern-agent-fleets-with-amazon-bedrock-agentcore-and-strands/)

## 実務向け6行

- 予算制御のGatewayを通る経路と、別の制御が必要な経路を確認する。
- シャドーモードで振り分け先とタスク品質を比較してから切り替える。
- 推計費用を請求と照合し、評価分を含めた総費用を比べる。
- 一覧に出るエージェントに管理者と承認状態を付け、対象外の実行環境を確認する。
- 対応するRuntimeで隔離と解除を試し、実行中の作業への影響を確認する。
- 各プレビューの利用条件と対象リージョンを確認する。

## 出典と確認範囲

- Phoebe Do、[AWSのre:Invent総括](https://aws.amazon.com/blogs/machine-learning/reinvent-2026-recap-control-ai-costs-and-govern-agent-fleets-with-amazon-bedrock-agentcore-and-strands/)、2026-12-14公開。[指定の日本語パス](https://aws.amazon.com/jp/blogs/machine-learning/reinvent-2026-recap-control-ai-costs-and-govern-agent-fleets-with-amazon-bedrock-agentcore-and-strands/)からも英語本文が配信された。2026-12-15 JSTに本文と上記3件の個別発表を照合した。振り分けによる削減値は推論費が対象で、エージェント全体の費用は未確認。削減額、請求、制御の動作は追試していない。

## 関連ノート

- [AgentCore Continuous Insightsの失敗追跡](2026-aws-agentcore-continuous-insights.ja.md)
- [AgentCore RuntimeでのStrands Boxの隔離](../security-governance/2026-aws-strands-box-agentcore-isolation.ja.md)

[テーマ索引](README.ja.md) | [読書・活用一覧](../../docs/reading-list.ja.md)
