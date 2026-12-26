**日本語** | [English](2026-azure-sre-agent-inference.md)

# Azure SRE Agentの配置先と障害調査データの推論先を確認する

## 概要

[Microsoftの12月23日の発表](https://techcommunity.microsoft.com/blog/appsonazureblog/azure-sre-agent-expands-inference-options-with-anthropic-eu-data-zone-and-openai/4584936)によると、Azure SRE Agentでは利用者がプロバイダーを選び、通常はその中からエージェントが作業ごとにモデルを選ぶ。既存のエージェントは変更するまで設定を維持する。

### 日本と欧州で変わる既定値

Japan Eastで新規作成すると、既定はAnthropicのグローバル処理。OpenAI Directを選んでもグローバルの接続先を使う。Azureのリージョン名であるEast Asiaは別で、既定はAzure OpenAI、OpenAI Directは利用できない。

対応する欧州リージョンでは新規の既定がOpenAI Directになる。UK SouthとUK Westからの対象リクエストもEU・EFTA域内で処理され、英国での処理にはならない。Azure内でGPTを実行する場合はAzure OpenAIを選べる。同じGPTモデルなら両経路のAzure Agent Unit（AAU）単価は同じだ。

### ClaudeのEU処理を維持するには

英国2リージョンを除く対応欧州リージョンでAnthropicのEUデータゾーンを明示的に選ぶ。API版 `2026-11-01-preview` では `properties.defaultModel.dataResidency` に `DataZone` を指定する。省略すると作成時はグローバル、更新時は従来の設定を維持する。プロバイダー変更で値は消える。

[料金表](https://learn.microsoft.com/en-us/azure/sre-agent/pricing-billing)の例ではClaude Opus 5.5の入力100万トークンが80から88 AAUになる。10%加算はトークン分に限られる。[FinOpsプラグイン](2026-azure-sre-agent-finops-plugin.ja.md)で費用を調べる際も、常時稼働分と分けて予算を見積もりたい。

## 実務向け6行

1. 障害調査に含めるログの処理可能地域を確認する。
2. 対象のリージョンと契約で選べるプロバイダーを調べる。
3. 既存エージェントの設定を個別に読み取る。
4. APIの新規作成と更新を別々にテストする。
5. Anthropicへ戻すときはEU指定を再確認する。
6. トークン分と常時稼働分を分けて請求を照合する。

## 出典と確認範囲

2026-12-27 JST追加。発表とMicrosoft Learnの[対応地域](https://learn.microsoft.com/en-us/azure/sre-agent/supported-regions)、[設定](https://learn.microsoft.com/en-us/azure/sre-agent/model-provider-selection)、[データの処理地域](https://learn.microsoft.com/en-us/azure/sre-agent/data-privacy)、料金表を確認。個別契約での選択肢、実際の通信経路と請求は未検証。

[テーマ索引](README.ja.md)
