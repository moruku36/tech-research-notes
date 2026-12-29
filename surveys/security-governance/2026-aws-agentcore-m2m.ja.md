**日本語** | [English](2026-aws-agentcore-m2m.md)

# 無人のコーディングエージェントにAgentCore経由でモデルを使わせる

## 概要

[AWSの構成例](https://aws.amazon.com/jp/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/)（2026年12月29日）は、CIなどで動くClaude Codeに、人がブラウザでログインせずにモデルを呼ぶ手段を与える。[既出の外部ガードレール](2026-aws-agentcore-third-party-guardrails.ja.md)が操作内容を検査するのに対し、今回は呼び出し元の識別と権限の設計を扱う。

### 認証を二段階に分ける

AgentCore IdentityがOAuthクライアントの秘密情報を管理し、Cognitoとのクライアント認証で短命のJWTを取得する。コンテナの設定に渡すのは認証情報プロバイダーの名前。実行中のClaude CodeはJWTでGatewayに接続する。Gatewayは署名、クライアント、スコープを検証し、自身のIAMロールでBedrockを呼ぶ。Runtimeの実行ロールにはBedrock権限を与えない。サンプルでRuntimeを起動する側にはIAM権限と利用者の指定が必要だ。

### 停止と更新のタイミング

クライアントを無効にすると新規発行は止まるが、発行済みのJWTは期限まで使える。サンプルはターンごとに短いプロセスを起動するので、その都度トークンを取得できる。長時間動かす場合、起動時に読んだトークンが途中で失効し得る。記事はリクエストごとに更新を扱うプロキシを提案している。

## 実務向け6行

1. 利用記録を追い、アクセスを止めたい単位でチームや用途ごとにクライアントを分ける。
2. Gatewayが受け入れるクライアントとスコープを明示する。
3. RuntimeとGatewayの実行権限を別々に確認する。
4. 利用モデルを限定する場合は、Gatewayロールで利用可能なモデルを公開する標準コネクタの代わりに対象を明示する。
5. 長時間ジョブでトークンの期限をまたぐテストを行う。
6. 停止手順には新規発行の停止と既存トークンが失効する時刻を記録する。

## 出典と確認範囲

2026-12-30 JST追加。[開発者ガイド](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-targets-inference.html)と[サンプルREADME](https://github.com/awslabs/agentcore-samples/tree/main/01-features/02-host-your-agent/01-runtime/04-coding-agents/07-claude-code-with-gateway-inference-targets)を確認。AWS環境でのデプロイと失効試験は未実施。

[テーマ索引](README.ja.md)
