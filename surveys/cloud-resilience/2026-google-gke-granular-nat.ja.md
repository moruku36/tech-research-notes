**日本語** | [English](2026-google-gke-granular-nat.md)

# GKE Granular NATによる名前空間単位の送信元IP管理

## 概要

- Google Cloudは2026年12月14日、GKE Granular NATのプレビューを発表した。対象のStandard・Autopilotクラスタで、名前空間単位に外向き通信の送信元を割り当てる。条件に合う通信には専用の公開NAT IPまたはプライベートNATのサブネットを使える。
- CloudNATGatewayでCloud NATゲートウェイを定義し、TrafficSelectorで名前空間と宛先CIDRを選ぶ。GKE Dataplane V2がノード上で該当Podの通信を変換した後、Cloud NATが最終的な送信元に変換する。プレビューの指定は名前空間単位。

## 実務向け6行

- VPCネイティブ、Dataplane V2、GKE 1.37.1-gke.2611000以降を確認する。
- 名前空間と宛先CIDRごとに、接続先が期待する送信元IPまたはプライベートサブネットを対応づける。
- 経路とファイアウォールを照合し、独自ルールがある場合は変換時のリンクローカル範囲も確認する。
- Shared VPCの権限と、ゲートウェイあたり128ルールの上限を見込む。
- 既存クラスタへの導入はメンテナンス枠を確保する。プレビューでは有効化時に全ノードプールが再作成される。
- 選択条件に合う通信と合わない通信で、Podの再配置後にも接続先から見た送信元を確かめる。

## 未確認点

- 記事の公開NAT例で名前空間ごとの送信元を確認した。スループット、フェイルオーバー、導入中の可用性は未検証。
- プライベートNATの記載は対応するNCCやハイブリッド接続が対象。同一VPCやピアリング先のサブネットを宛先にするTrafficSelectorは設定ガイドで対象外とされる。アクセス制御や認証は別途適用される。

## 出典と確認範囲

- 2026年12月16日JSTに12月14日の発表と公式資料を読み、要件、上限、選択条件、既存クラスタへの影響を照合した。実クラスタの変更は行っていない。[発表](https://cloud.google.com/blog/products/networking/gke-granular-nat) · [概要](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-granular-nat) · [設定ガイド](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/configure-granular-nat)

[テーマ索引](README.ja.md) | [読書一覧](../../docs/reading-list.ja.md)
