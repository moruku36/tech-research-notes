**日本語** | [English](2026-anthropic-claude-managed-agents-bedrock-preview.md)

# Claude Managed Agents for Amazon Bedrockの実行境界とプレビュー制約

## 概要

- Claude Managed Agents for Amazon Bedrockは、AWSがエージェントループとデータ処理を運用する公開プレビュー。
- 会話履歴、入力・出力、メモリはAWS内に置かれ、ツールやコード実行環境は顧客のAWSアカウントに置かれる。
- AWS文書には、利用リージョンに加え、プロジェクト内の分離、データ保持、API機能の制約が掲載されている。

## 実務向け6行

- 公開プレビューの対象に東京リージョンが含まれる。利用前に対象エンドポイントを照合する。
- AgentCore Runtimeを使う場合はセッションごとにコンテナを割り当て、AgentCore Gateway経由のツールアクセスには顧客が定義したIAMロールを適用する。
- プレビューでは同一プロジェクト内にユーザー単位の分離がなく、セッションごとのコンテナとデータアクセスの境界を個別に確認する。
- セッションの記録、イベント、メモリストアは削除するまで保持される。削除と保持の運用を定める。
- CloudTrailの記録と契約上の監査権を確認する。AWSはプレビュー中に顧客監査権が適用されないと記載している。
- Managed Agentsの追加料金はなく、Bedrockのモデル利用と利用したAWSリソースに課金される。

## 書誌・確認範囲

- Anthropic公式発表は2026-12-02、AWSの提供告知は2026-12-01。2026-12-03 JSTにAnthropicの公式英語版とAWS文書を確認。実機検証は未実施。
- [共有された日本語版URL](https://claude.com/ja/resources/articles/claude-managed-agents-for-amazon-bedrock)
- [Anthropic公式英語版](https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock)
- [AWSの提供告知](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/)
- [AWSのプレビュー制約](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html)

## プレビューの互換性

AWS文書によると、Anthropic APIのセッション予算やFiles APIなどはこのプレビューの対象外。顧客のAWSアカウントにツールがある場合も、プロジェクトロールとマウントしたストレージの可視範囲を確認する。

## 12月11日付のAWS実装記事で確認できたこと

- 組み込みツールはAgentCore Runtimeか自己管理のツールランナーで動き、カスタムツールは利用アプリが実行する。MCPツールはサービスがセッションのIAMロールでAgentCore Gatewayを呼ぶ。ランナーがファイルを読めば、その内容はツール結果としてサービスに届き得る。
- AWSの例では組み込みツールとMCPツールのAutoはモデルが呼び出しを審査する設定。人手承認にはAlways askを使う。ランナー内のコマンドはOSユーザーの権限で動くため、環境側のファイル・認証情報・通信範囲を絞る。
- APIリファレンス上、AgentCore Runtimeのランナーコンテナは起動から最大8時間。実行中の呼び出しが止まり、新しいコンテナで先頭から実行され得る。外部に書き込む処理は再試行を見込んで設計する。

2026年12月12日JSTに[AWSの実装記事（提示URL）](https://aws.amazon.com/jp/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/)と[英語版](https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/)、[ユーザーガイド](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html)、[APIリファレンス](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-reference.html)を照合。AWS環境での実行は未検証。

## 関連ノート

[AWS上でのClaudeの提供形態とAWS AI Factories](2026-anthropic-claude-aws-deployment-options.ja.md)

## 小規模な確認案

テスト用のプロジェクトと無害なデータで、役割ごとの参照範囲、承認待ちからの再開、CloudTrailのイベント、セッション削除後の状態を確認する。
