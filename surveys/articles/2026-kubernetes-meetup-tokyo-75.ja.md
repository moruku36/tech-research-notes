**日本語** | [English](2026-kubernetes-meetup-tokyo-75.md)

# Kubernetes Meetup Tokyo #75の37分11秒とKubeCon北米の関連資料

## 概要

[配信の指定位置（37分11秒）](https://www.youtube.com/watch?v=KaDIpfAIeWE&t=2231s)は、YouTubeの開始記録（2026年12月21日18時52分52秒JST）から単純換算すると19時30分03秒ごろ。[主催者の告知](https://k8sjp.connpass.com/event/415137/)ではKubeCon + CloudNativeCon North America 2026の振り返りを予定していた。取得できた時間割では19時15分～35分の演題・登壇者は未定。指定位置の発言は未確認。

### 関連資料から確認できること

以下は動画とは別に確認した内容。[CNCFのプログラム発表](https://www.cncf.io/announcements/2026/08/10/cncf-reveals-kubecon-cloudnativecon-north-america-2026-schedule-adds-new-ai-inference-agentic-track/)では、推論、エージェント、GPUの割り当て、モデル配信、可観測性を扱うトラックが新設された。[既出のOpenShellノート](../security-governance/2026-nvidia-openshell-infrastructure.ja.md)で扱った[会期中の発表](https://www.cncf.io/announcements/2026/11/10/cncf-hits-major-milestones-with-global-community-growth-record-industry-investment-and-a-new-generation-of-projects-to-build-ai-systems-in-production/)にはAgent Substrateも登場する。

今回新たに確認した[Abdel Sghiouar氏の技術解説](https://www.cncf.io/blog/2026/12/21/beyond-one-pod-per-agent-inside-agent-substrate-on-kubernetes/)によると、Agent SubstrateはワーカーのプールをKubernetesで管理し、頻繁に変わる実行状態をPostgreSQLに保存する。Actorの作成時には休止状態のレコードを登録し、リクエストが届くと待機中のワーカーにスナップショットを復元する。

## 実務向け6行

1. 録画を再確認する際は37分11秒付近のスライドと直前の登壇者紹介を照合する。
2. セッションの総数と同時実行数を分け、待機中のPodが予約しているメモリを測る。
3. ワーカー数の変更と個々のセッションの状態遷移を分け、各データストアへの書き込み頻度を測る。
4. Actorの登録時間と、最初の要求から応答までの時間を別々に記録する。
5. 復元に使うスナップショットがノードにある場合と、外部から取得する場合の遅延を比較する。
6. 空きワーカーが尽きた状態で待ち時間とタイムアウト率を測り、予備容量を決める。

## 出典と確認範囲

- 2026年12月22日JSTに追加。YouTubeの題名、配信元、開始時刻、概要欄の主催者リンクを確認。指定位置の映像、音声、字幕は取得できず、時刻は概算。
- 2～6は関連資料から導いた運用上の検討事項。配信内での言及は未確認で、実機測定も行っていない。

[テーマ索引](README.ja.md)
