**日本語** | [English](2026-google-cloud-gemini-december-platform-updates.md)

# Geminiの12月基盤更新──非同期推論の価格とガバナンスの範囲

## 概要

Google CloudのGemini月次まとめ。エージェント統制、非同期推論、費用の可視化、サンドボックスと評価を扱う。既出のGemini 4 Hydrogen・Neonの導入報告や、11月のWorkspace・Cloud統制発表とは別資料。公開メタデータは2026年12月9日で、提示のページは取得環境で12月10日と表示された。

## 実務向け6行

1. 機能ごとに対象環境と提供段階を確認する。記事ではSemantic Governance Policy、Verify AI API、Agent Registryのスキル、Agent Anomaly Detectionを同週に一般提供へ移行するとしている。
2. 実行前のポリシー判定、画像の来歴、実行時の監視を分ける。異常検知はログとトレースを非同期で解析する。遅延を加えないという説明は即時ブロックや全機能の無遅延を意味せず、画像の検出スコアやC2PAも画像内の主張の真実性を保証しない。
3. Deferred Schedulingは待てるジョブに限る。対象のモデル推論料金は標準リクエスト比50%引き。公式文書の目標は24時間以内に95%完了で、24時間を超えた未完了リクエストは失敗扱い。待ち時間と再試行を実測する。
4. ライブ請求レポートは対象SKUの概算で、割引やクレジット適用後の確定請求ではない。他サービスや人の確認も含め、成功した1件あたりの費用を追う。
5. Decisions APIは提供面を区別する。今回のまとめではCloud基盤には近日提供。一方、11月のGoogle発表ではGemini API経由でAI Studioから利用可能としている。
6. Agent Sandboxは一般提供と発表されたが、独自イメージ、ブラウザ操作、環境ベースの評価には別々の条件がある。対象業務で実行主体、データの扱い、成果の判定基準を確認する。

## 数字の読み方

「プロファイルあたり63%減」はRaxIT Labsが、推論をDeferredへ、残りの処理を余剰容量向けの価格へ移したとする事例。Deferred単独の効果でも、全利用者の削減率でもない。異常検知の精度、規制適合、別業務での削減幅はこの発表では独立に示されていない。

## 出典と確認範囲

[Google Cloud月次まとめ](https://cloud.google.com/blog/products/ai-machine-learning/sharing-the-latest-updates-in-gemini-this-month?hl=en)、[非同期スケジューリング](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/efficiency/autonomous-scheduling)、[ライブ請求レポート](https://docs.cloud.google.com/billing/docs/how-to/reports/live-costs)、[異常検知](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agent-anomalies-overview)、[11月のDecisions API発表](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/)。2026年12月11日JSTに本文と機能の提供条件を照合。利用環境での動作、料金、統制の効果は検証していない。

関連：[企業向けエージェントのGoogle Workspace・Cloud統制](../security-governance/2026-google-cloud-enterprise-agent-controls.ja.md)。

[テーマ索引](README.ja.md)
