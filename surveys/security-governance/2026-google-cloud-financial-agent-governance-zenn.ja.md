**日本語** | [English](2026-google-cloud-financial-agent-governance-zenn.md)

# 金融・大規模システムのGoogle Cloudエージェント統制──外向き通信と監査証跡

## 概要

青柳雅之氏の2026年12月10日付Zenn記事は、Googleの11月発表を金融・大規模システムの設計目線で整理する。モデルの使い分け、エージェント固有のID、外向き通信の制御、監査証跡の保存を組み合わせる提案。掲載の設定例や公式文書は、銀行の本番稼働や規制要件への適合を実証したものではない。

## 実務向け6行

1. Gemini 4のモデル振り分けは設計仮説として扱う。リージョンと契約上の利用条件を確認し、同じ業務例で出力品質・遅延・費用を比べ、人の確認負荷も測る。
2. 共有キーの流用を避け、エージェントごとに最小権限のIDを付ける。影響の大きい書き込みの人手承認は別に検証する。あるWorkspace連携での制御が、他のAPIにも自動で効くわけではない。
3. どの通信が実際にゲートウェイを通るか確かめる。Secure Web ProxyのAgent Gateway構成は公式文書でプレビュー。構成ごとに提供段階が異なり、Cloud Runの外向き通信制御は限定プレビュー。
4. API監査ログ・ツール実行トレース・モデルの入出力ログは別物。記録が許可された項目を操作IDやトレースIDで突き合わせ、許可の根拠は外部ポリシーや承認のイベントとして残す。モデル内部の推論を記録するものではない。
5. BigQueryへのリクエスト・レスポンス記録はプレビュー。`sampling_rate=1.0` は設定対象のリクエストをサンプリングで間引かない指定で、処理全体の欠落がなくなるわけではない。機密を含む入力を保存する前に、ペイロードの扱い、転送失敗、マスキング、閲覧権限を確かめる。
6. 保持をロックする前に記録が届くことを確認する。Cloud StorageのBucket Lockは保持期間中の対象オブジェクトの削除・置換を防ぎ、ロック後に期間は短縮できない。転送されなかったログやBigQuery・Cloud Trace自体を保護する仕組みではない。

## 根拠と未確認点

Googleは構成別のAgent Gatewayと提供段階、Workspaceの承認制御、日本向けのセキュリティ施策を個別に文書化している。それだけで一つの構成が全経路をカバーすることや、個別の金融機関のデータ所在地・保持要件を満たすことは示せない。まずは模擬取引1件について、エージェントのIDと許可判断から、実際に保持バケットへ届いた記録まで追えるか確認するのが実務上の出発点。この確認は実施していない。

## 出典と確認範囲

- [青柳雅之氏のZenn記事](https://zenn.dev/acntechjp/articles/b11bd95924aadb)（2026年12月10日）。12月11日JSTに公開本文と設定例を確認。
- [Agent Gateway概要](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-overview)、[Secure Web Proxyの構成手順](https://docs.cloud.google.com/secure-web-proxy/docs/deploy-swp-as-agent-gateway)、[Workspaceの提供案内](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html)、[日本向けのGoogle Cloud公式発表](https://cloud.google.com/blog/ja/products/gcp/announces-initiatives-to-strengthen-cybersecurity-and-accelerate-ai)と照合。
- [リクエスト・レスポンスログ](https://docs.cloud.google.com/gemini/platform/models/capabilities/request-response-logging)、[Cloud Storage Bucket Lock](https://docs.cloud.google.com/storage/docs/bucket-lock)と照合。コードの実行、クラウド環境の構築、利用可否・記録の網羅性・規制適合の実証は行っていない。

関連：[企業向けエージェントのGoogle Workspace・Cloud統制](2026-google-cloud-enterprise-agent-controls.ja.md)はGoogleの11月24日付公式発表を扱う別資料。

[テーマ索引](README.ja.md)
