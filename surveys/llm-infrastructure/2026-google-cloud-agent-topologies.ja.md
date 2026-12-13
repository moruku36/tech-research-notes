**日本語** | [English](2026-google-cloud-agent-topologies.md)

# Google Cloudのエージェント配置3方式とAX v0.4の実証範囲

## 概要

- **同居型。** 推論ループとツールを同じサンドボックスに置く。Googleは、ローカルファイルを頻繁に扱う既存のCLI実行環境に向くとしている。外部の送信ゲートウェイが許可済みのリクエストに認証情報を付与すれば、生の鍵をサンドボックス内のファイルや環境変数に入れずに済む。許可された通信では、その鍵の利用枠を消費し得る。 [設計ガイド](https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents) · [AXの実行例](https://developers.googleblog.com/en/run-ai-agents-on-kubernetes-with-ax/)
- **分離型。** 推論ループを信頼できる環境に置き、1つ以上のサンドボックスにツール実行を委ねる。記事は、同じプライベートネットワーク内で推論側から接続する方式と、外部の推論側にサンドボックスから接続先を限定して通信する方式を示す。配置と通信ルールによって、どの鍵や制御をツール実行環境の外に置けるかが変わる。 [設計ガイド](https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents)
- **複数エージェント間の引き渡し。** 実装役と検証役などに別々のID、権限、予算、監査記録を持たせる構成。仲介サービスと固定された作業領域のスナップショットか、前段を停止した後のディスクを介して引き渡す。検証側は受領した成果物を独自の権限と合格条件で調べる。記事はこれを設計パターンとして示している。 [設計ガイド](https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents)

## 実務向け6行

- ファイルアクセスの頻度、ツール実行のリスク、必要な並列数で推論ループの配置を決める。
- 実行する役割ごとに認証情報と許可する通信先を棚卸しする。
- 対象環境で通信制御を確認し、許可済みリクエストが消費する利用枠も計測する。
- 検証役に独立した権限を持たせ、検証する成果物を変更できない形で特定する。
- 休止・再開を試し、再試行で同じ副作用が重複しないかを確認する。
- 本番相当の作業でツール呼び出しの遅延、復帰時間、総費用を測る。

## 公開版とデモで確認できる範囲

- Agent Substrateは実行単位の状態を保存して休止し、ワーカーをプールに戻せる。GKEへの導入には、制御プレーンとノードプールの両方で **GKE Standard 1.37以降**が必要。公開のメッセージング実装例では接続用ゲートウェイが動き続け、会話ごとの処理だけを休止する。ワーカーの再利用とシステム全体のアイドル時費用は、別の指標として測る必要がある。 [GKEのAgent Substrate](https://docs.cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate) · [導入要件](https://docs.cloud.google.com/kubernetes-engine/ai-ml/install-overview-substrate) · [常時接続の実装例](https://github.com/agent-substrate/always-on-agent)
- AX v0.4.0は開発者プレビュー。Googleの実行例では、小規模なPythonの修正タスクをローカルのKubernetesと、サンドボックス用に `c3-standard-4` を2台使うGKE 1.37.3で実行した。`ax promote` が移すのはTask・Workspace・Gatewayの定義で、移行先では最初から実行し、Secretは別途用意する。合否はタスクのスクリプトがテストを実行し、終了コードを保存して判定した。基盤による予算の強制や検証の標準機能化はロードマップに記載されている。 [AXの実行例](https://developers.googleblog.com/en/run-ai-agents-on-kubernetes-with-ax/) · [AX v0.4.0リリース](https://github.com/google/ax/releases/tag/v0.4.0)

## 出典と確認範囲

- Drake Williams、Maya Wang、[*How to choose the right architecture for your AI agents*](https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents)、Google Cloud Blog、2026-12-10。2026-12-14 JSTに本文、関連するAXの実行例・リリース、GKE公式文書、実装例のREADMEを照合した。実行例はGoogleによる1タスクの報告。方式間の性能差、複数テナントの隔離、実装役から検証役までの一連の動作は独立検証していない。

## 関連ノート

[Google Cloudのマルチエージェント開発ガードレール](../coding-agents/2026-google-cloud-multi-agent-coding-guardrails.ja.md)では、独立したテストでコードの品質を確認する実験を扱う。
