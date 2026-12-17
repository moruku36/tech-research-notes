**日本語** | [English](2026-anthropic-efs-customer-zdr.md)

# Anthropic EFSの顧客向けベータとゼロデータ保持の範囲

## 概要

2026年12月17日、AnthropicはEnterprise Frontier Safeguards（EFS）の対象を、自社製品にClaudeを組み込む承認済みの事業者へ広げた。11月のベータは企業の社内利用が対象だった。今回のベータでは、対象顧客の通信をEFSに振り分け、ゼロデータ保持（ZDR）と自動の安全監視を併用できる。発表時の対象はClaude Platform、Claude Platform on AWS、Amazon Bedrock、Claude on Google Cloudで、Microsoft Foundryは今後の対応予定。[12月の発表](https://claude.com/ja/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards)・[11月の発表](https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards)・[変更履歴](https://claude.com/changelog/enterprise-frontier-safeguards-for-platforms-beta)

## 実務向け6行

1. 提供事業者と顧客それぞれの承認条件を確認する。EFSを顧客に提供する事業者にはAnthropicの承認が必要。自由入力・自由出力を許す製品では、原則として顧客ごとに適格性を確認し承認を得る。Claude Platformでは、事業者が保存先を持つ自由入力のない対象製品に、アプリ共通のプロファイルを使う経路もある。[提供事業者向けガイド](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms)・[顧客の適格条件](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules)
2. リクエストごとのワークスペースとプロファイルを確かめる。User Profileで顧客やアプリを識別する。Claude PlatformのEFS設定はワークスペースのMessages API通信に適用される。対象外の顧客はEFSを無効にした別ワークスペースに振り分ける手順がある。接続先が顧客に示した保持条件と一致するか確認する。[提供事業者向けガイド](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms)・[EFS FAQ](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/faq)
3. 保存先の所有者とレビュー担当を決める。暗号化されたSealed Safety Dataの保存先は、提供事業者か顧客が持つ。自動監視でSafety Caseが作られた場合、その保存先を持つ側が確認する。封印されたデータと、対象ケースに添付される閲覧可能な会話記録ではアクセス条件が異なる。顧客がバケットを持つ場合は専用ワークスペースを使い、閲覧できる項目を確認する。[提供事業者向けガイド](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms)・[顧客が持つバケット](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket)
4. 配信後の削除と保存先の保持を分けて確認する。Anthropicは、入力・出力を指定の保存先へ書き込んだ後、速やかに削除すると説明している。ストレージ資料では、バケット内のSealed Safety Dataは最長28日とされ、配信障害時の再試行や削除は接続先で異なる。ライフサイクルと、保存先や鍵へのアクセス喪失時の影響を確かめる。[顧客管理ストレージ](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/customer-owned-storage)
5. 機能ごとに保存経路を洗い出す。Claude PlatformではEFSワークスペースのMessages APIが対象。コード実行コンテナ、Files APIのアップロード、Batch APIの結果、Claude Managed Agentsのセッションには別の保存条件がある。アプリ自身のログや複製にも個別に保持条件を適用する。[EFS FAQ](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/faq)・[APIのデータ保持](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)
6. 利用方針を変更する前に、接続経路とデータの適格性を確認する。事業者向けガイドはBedrockの提供先として `bedrock-runtime` を挙げ、クラウドごとに設定手順を案内している。AnthropicのFAQはEFSをHIPAA適格サービスおよびBAAの対象外とし、EFSワークスペースに保護対象医療情報（PHI）を送らないよう示す。[提供先の資料](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms)・[EFS FAQ](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/faq)

## 出典と確認範囲

- 2026年12月18日JSTに、共有URLと英語版、変更履歴、先行する社内利用ベータの発表、提供事業者向けの適格性・ストレージ・FAQを照合した。[共有記事](https://claude.com/ja/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards)・[英語版](https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards)・[提供事業者向けガイド](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms)
- 公開資料で確認したのは設計と運用条件。個別契約の適格性や条項、実リクエストの配信・削除、自動監視の検出性能は未確認。

関連ノートとして、[AWS上のClaudeの接続経路](../llm-infrastructure/2026-anthropic-claude-aws-deployment-options.ja.md)と[AnthropicのWorkload Authorization Grant](2026-anthropic-workload-authorization-grant.ja.md)を参照。

[テーマ索引](README.ja.md)
