**日本語** | [English](2026-google-gemini-titanium-fairwind-beacon.md)

# サイバー防御向けGemini TitaniumとFairwind Beaconの提供条件

## 概要

Googleは2026年12月16日、Gemini Titaniumを発表し、承認済みのFairwind Beaconパートナーの一部に提供を始めた。DeepMindの制度案内では、重要インフラ事業者、同盟国政府、認可されたセキュリティ組織や研究者が対象で、追加の審査があることを確認できる。発表にはChromiumの修正支援とセキュリティ運用の社内評価があり、CodeMenderとGoogle SecOpsへの展開はそれぞれ今後の計画として記載されている。[発表記事](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)・[Fairwind Program](https://deepmind.google/fairwind-program/)

## 実務向け6行

1. 利用できる製品と提供枠を確認する。発表時点のアクセスはBeaconの一部パートナーから始まり、APIでの対象拡大とCodeMenderへの搭載は順次予定。12月17日に確認したCodeMenderの公開対応モデル一覧にはTitaniumの掲載がなかった。[CodeMender公式資料](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/codemender#supported-models)
2. 審査要件と自社のアクセス管理を照合する。Fairwindは利用者単位の認証、フィッシング耐性のあるMFA、従業員のアクセスと利用の記録を求める。Beaconでは組織調査とセキュリティ審査が厳しくなる。[Fairwind Program](https://deepmind.google/fairwind-program/)
3. パッチの品質を同じ判定基準で比較する。Googleによると、ChromiumをCodeMenderで評価した際に従来未把握の脆弱性を140件見つけ、他の先端モデルと比較したケースの97%超で高品質なパッチを生成した。記事には品質の判定基準や比較の母数が示されていない。発見件数と修正の採用・回帰を分けて測る。[発表記事](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
4. アラートの一次判定と原因調査は別々に評価する。GoogleのSecOps評価は7つのベンチマークからなり、実顧客のアラートを使った評価で正答率85.2%、模擬インシデントの根本原因分析で79.9%と報告している。顧客環境への展開や担当者の工数への効果は未確認。[発表記事](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
5. 影響の大きな操作にはモデルから独立した承認を置く。GoogleはGray Swanの間接プロンプトインジェクション評価2.0で、最大15回の試行に対するTitaniumへの攻撃成功率を0.3%と報告した。Gray Swanの公開比較では、記載の設定でGemini 4 Neonの2.3%を確認できたが、確認時点でTitaniumの掲載はなかった。[発表記事](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)・[Gray Swanの評価](https://grayswan.ai/hazards/prompt-injection)
6. 確認済みの成果1件あたりで費用を見積もる。発表時の単価は100万トークンあたり入力6米ドル、出力30米ドル。修正の確認やアラートの解決にかかる費用を比較するときは、再実行と担当者の確認工数も含める。[発表記事](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)

## 出典と確認範囲

- 2026年12月17日JSTに[Raluca Ada Popaによる発表](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)の本文を読み、[Fairwindの要件](https://deepmind.google/fairwind-program/)、[CodeMenderの対応モデル一覧](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/codemender#supported-models)、[Gray Swanの公開比較](https://grayswan.ai/hazards/prompt-injection)を照合した。
- ChromiumとSecOpsの数値はGoogleによる評価。Titaniumの評価結果の独立再現、パッチ採用率、本番SOCでの効果、アカウントごとの利用可否は公開資料から確認できなかった。製品の実地検証は行っていない。

関連資料として、[GoogleによるCodeMender導入時の説明と安全対策](2025-google-ai-security-frontier.ja.md)と、[確認から修正の展開までの脆弱性対応](2026-openai-coordinated-vulnerability-response.ja.md)を参照。

[テーマ索引](README.ja.md)
