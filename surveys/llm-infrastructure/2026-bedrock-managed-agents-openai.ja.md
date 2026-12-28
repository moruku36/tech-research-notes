**日本語** | [English](2026-bedrock-managed-agents-openai.md)

# Amazon Bedrock Managed Agents for OpenAIで請求書の照合と支払い権限を分ける

## 概要

[12月28日のAWS記事](https://aws.amazon.com/jp/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/)は、[re:Inventで発表された連携](../articles/2026-openai-aws-reinvent-bedrock-fde.ja.md)の実装例を紹介する。Amazon Bedrock Managed Agents for OpenAI（BMA）では、BedrockがCodexの処理ループ、モデル推論、セッション状態を管理する。コマンドやローカルツールは顧客が管理するAgentCore Runtimeや自前のホストで動く。

### 同じ請求書を2回確認する

発注額は400台分で16,000ドル。初回の請求は18,400ドルだったため、エージェントは発注・納品記録と照合し、差額2,400ドルを理由に支払いを保留する。訂正版が届くと、アプリは同じセッションで次の処理を始める。エージェントは金額を再確認して保留を解除できるが、支払いは人が行う。これは権限設計の説明例で、BMAが一律に支払いを禁止するわけではない。

### 案件の区切りと閲覧権限

[AWSのセキュリティガイド](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.html)によると、プレビューでは利用者別の分離がない。同じAWSアカウント・リージョンで該当するIAM権限を持つ主体は、他の利用者が作成したセッションや保存済みエージェントも参照・利用・削除できる。請求書ごとにセッションを分けても、担当者だけに閲覧を制限する仕組みは別途必要だ。

会話項目とイベントは削除するまでセッションのリージョンに保存され、OpenAIには送られない。推論先はプロファイルに従い、`global.` では他の商用リージョンでも処理され得る。削除すると直ちにアクセスできなくなり、データ消去は28日後に始まり31日以内に完了する。ツールがS3などに書いたファイルは残る。

[対応地域・料金](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html)はムンバイ、米国東部のバージニア北部とオハイオ、米国西部のオレゴン。東京は一覧にない。[Claude版](2026-anthropic-claude-managed-agents-bedrock-preview.ja.md)とは提供地域を個別に確認する。プレビュー中のBMA追加料金はなく、推論と利用したAWSリソースには課金される。

## 実務向け6行

1. 請求書IDとセッションIDの対応をアプリで管理する。
2. アプリの呼び出し元、BMAのセッションロール、ツールの実行主体を区別する。
3. 照合担当に必要な操作を列挙し、支払い手段は与えない。
4. 他の担当者の案件を閲覧できないことを確認する。
5. 保存先と推論プロファイルの処理地域を別々に確認する。
6. 必要な監査記録を退避し、セッションと外部ファイルに別々の削除手順を設ける。

## 出典と確認範囲

2026-12-29 JST追加。AWS記事本文と公式ガイドの[前提条件](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-prerequisites.html)、IAM、保持、対象地域、料金を確認。請求書は架空の例。実アカウントの利用可否、権限設定、請求額は未検証。

[テーマ索引](README.ja.md)
