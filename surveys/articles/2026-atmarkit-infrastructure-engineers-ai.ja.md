**日本語** | [English](2026-atmarkit-infrastructure-engineers-ai.md)

# AI時代のインフラエンジニアが担う設計判断と障害対応

## 概要

[＠ITの特集](https://atmarkit.itmedia.co.jp/ait/articles/2612/27/news004.html)は設計、構築、統制、運用・保守を扱った4本の記事を振り返る。AIに設計を相談する前に何を決め、AIが現場を観測できなくなったときに誰へ判断を引き継ぐかが読みどころだ。

### ルーター2台を予備に回せた理由

[CiscoのDevNet Sandbox設計記録](https://blogs.cisco.com/cisco-devnet/ai-network-design-devnet-sandbox-part-1)では、複数のリーフスイッチに同じVLANを通す必要があった。外部とのBGP経路交換は不要で、VLAN間の転送はスイッチで処理できた。担当者はClaudeとの検討を経てvPCを使う2層構成を選び、通信経路から外したルーター2台を予備や将来のWAN接続用に残した。別の環境に適用する前に、各機器が担う仕事を確かめたい。

### 本番適用の意向と実績を分ける

[後編](https://atmarkit.itmedia.co.jp/ait/articles/2612/27/news004_2.html)が紹介した[Spaceliftの調査報告書8ページ](https://learn.spacelift.io/hubfs/resources/2026%20State%20of%20Infrastructure%20Automation%20-%20The%20AI%20Readiness%20Gap.pdf#page=8)によると、AI生成のHCLを本番に適用するとした場合、レビューなしと答えたチームが33%、最小限のレビューで適用すると答えたチームが43%だった。調査全体は406人。実際に適用された変更のうち何割が未確認だったかは、この回答からは分からない。

[Microsoftの提案](https://devblogs.microsoft.com/all-things-azure/platform-engineering-for-the-agentic-ai-era/)では生成時に承認済みの構成を与え、計画時に変更内容を検査し、実行時にはクラウド側のポリシーで拒否や監査を行う。

### 監視経路も止まったら

[500拠点を超えるネットワークの事例](https://atmarkit.itmedia.co.jp/ait/articles/2607/27/news009.html)では、ループによる混雑で診断用の通信まで途絶えた。通信事業者に網内のトラフィックを調べてもらい、原因の拠点を特定した。監視データが届かないときに別の観測手段へ切り替える条件も、運用手順に含めたい。

## 実務向け6行

1. 必要な通信と各機器の役割を設計図に記す。
2. AIの提案を機器仕様と照合する。
3. 生成時に承認済みの構成例と設計理由を渡す。
4. 変更計画で検査する条件と人の承認が必要な変更を決める。
5. 本番適用時の拒否・監査結果を変更記録に残す。
6. 監視網が使えない想定で通信事業者への連絡を訓練する。

## 出典と確認範囲

2026-12-27 JST追加。＠IT本文全2ページ、CiscoとMicrosoftの原文、Spacelift報告書8・15ページ、障害事例の記述を確認。個別組織の適用ログや障害記録は未確認。

[テーマ索引](README.ja.md)
