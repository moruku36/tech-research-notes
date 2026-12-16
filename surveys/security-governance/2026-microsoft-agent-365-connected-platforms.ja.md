**日本語** | [English](2026-microsoft-agent-365-connected-platforms.md)

# Microsoft Agent 365で第三者エージェントをどこまで把握・制御できるか

## 概要

Microsoftの2026年12月16日付記事は、接続元で動き続ける第三者エージェントをMicrosoft 365の台帳に同期するConnected Platformsを紹介している。発表内容は接続ウィザードのプレビュー、11のプラットフォームに向けたAgent IDの展開、対応するエージェントへのリスク情報の表示。Microsoft Learnでは、テレメトリ、識別子、管理操作、実行時制御ごとの条件を確認できる。[Microsoftの記事](https://techcommunity.microsoft.com/blog/agent-365-blog/how-microsoft-agent-365-brings-third-party-agents-into-view/4583016)・[Connected Platforms公式資料](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/connected-platforms)

## 実務向け6行

1. 台帳を接続元の一覧と突き合わせる。接続対象のアカウント、プロジェクトやワークスペース、最終同期成功時刻、担当者を記録する。接続を解除した後も最終同期時の登録が残り、接続元での削除が台帳に反映されない場合がある。[Connected Platforms公式資料](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/connected-platforms)
2. 対応表をコネクター単位で見る。12月の展開予定は11プラットフォームを挙げる。確認時点のLearnではSAPのAgent IDとClaude Managed Agentsのシークレット不要認証は今後対応。組織単位の接続やワークロードID連携にも対応差がある。[12月の発表](https://techcommunity.microsoft.com/blog/agent-365-blog/how-microsoft-agent-365-brings-third-party-agents-into-view/4583016)・[Learnの対応表](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/connected-platforms#management)
3. 接続元が何を記録・公開しているかを確認する。活動表示はプレビュー段階で、元データがあればセッション、例外、実行時間、ツール呼び出しを閲覧できる。収集設定、取得できる項目、接続先のクエリ料金を確認する。[第三者エージェントの監視資料](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/third-party-agent-observability)
4. 実際のサインインIDと台帳の識別子を別々に記録する。対応する検出経路では、元のエージェントにひもづく識別子をEntraが割り当てる。第三者クラウドの実行時制御は、対象となるAmazon Bedrockの通信に対するGlobal Secure Access AI Connectorの非公開プレビューが案内されている。[Microsoft Entra公式資料](https://learn.microsoft.com/en-us/entra/agent-id/discovered-agents)
5. 操作がどこに反映されるかを確認する。接続は原則読み取りで、Databricks Unity Gatewayの一時停止など、対応するライフサイクル操作には接続元の任意権限が要る。台帳から項目を削除した後も接続元のエージェントが稼働する場合がある。[ライフサイクル操作の公式資料](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/connected-platforms#where-you-manage-a-synchronized-agent)
6. リスク表示の適用対象を確認する。プレビューはDefender、Entra、Purviewの情報を組み合わせる。確認時点のLearnの対象表では、Microsoft外のクラウドで動くエージェントはDynamic Agent Riskの対象外。Sentinel経由のパートナー情報は連携ごとに順次提供される。[リスク評価の対象](https://learn.microsoft.com/en-us/entra/id-protection/concept-risky-agents)・[Microsoftの記事](https://techcommunity.microsoft.com/blog/agent-365-blog/how-microsoft-agent-365-brings-third-party-agents-into-view/4583016)

## 出典と確認範囲

- 2026年12月17日JSTに[Microsoftの記事の正規URL](https://techcommunity.microsoft.com/blog/agent-365-blog/how-microsoft-agent-365-brings-third-party-agents-into-view/4583016)で本文を読み、[Ignite発表](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753)、Learnの[対応表と管理操作](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/connected-platforms)、[活動の監視](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/third-party-agent-observability)、[検出したエージェントの識別子](https://learn.microsoft.com/en-us/entra/agent-id/discovered-agents)、[リスク評価の範囲](https://learn.microsoft.com/en-us/entra/id-protection/concept-risky-agents)と照合した。
- テナントごとの12月展開の完了、実際の同期間隔、テレメトリの網羅性、実行時ポリシーの動作は未検証。

関連資料として、[Ignite 2026での製品全体の位置づけ](../articles/2026-microsoft-ignite-frontier-ecosystem.ja.md)と[Microsoftの12月版セキュリティ参照アーキテクチャ](2026-microsoft-mcra-december.ja.md)を参照。

[テーマ索引](README.ja.md)
