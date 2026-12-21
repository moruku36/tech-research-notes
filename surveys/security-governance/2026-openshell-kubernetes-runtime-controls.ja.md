**日本語** | [English](2026-openshell-kubernetes-runtime-controls.md)

# KubernetesでのOpenShellの隔離と通信許可の確認

## 概要

NVIDIAのMasaomi Tokunaga、Junichiro Iwasawa、Phan Linhが2026年12月18日に公開した[実践記事](https://developer.nvidia.com/ja-jp/blog/running-ai-agents-securely-with-openshell-on-kubernetes/)。kind 0.33.0上でOpenShell 0.1.11を使い、OpenCode 2.3.2を動かした。GitHubへの通信がいったん拒否され、運用者がターミナル画面でルールを承認した後に再試行が成功する流れを示している。導入時には、誰が接続を始め、どの層で何を許可したかを確認する。

## 実務向け6行

1. Podの作成主体を区別する。OpenShell GatewayがSupervisor PodとKubernetesのSandboxリソースを作り、Agent Sandbox Controllerがそれを見て、エージェントを実行するWorkload Podを作る。起動しない場合は、リソースの作成とPodへの反映を別々に調べる。[構成図](https://developer.nvidia.com/ja-jp/blog/running-ai-agents-securely-with-openshell-on-kubernetes/#kubernetes_の構成図)・[Agent Sandbox](https://agent-sandbox.sigs.k8s.io/docs/)
2. プロセスとファイルの制限を実行ノードで確認する。非root実行、Linux capabilitiesの全削除、seccompによるシステムコール制限に加え、Landlockでパスへのアクセスを制限する。記事が示す要件はLinux 6.2以降でLandlock ABI 3以上が有効なこと。検証機のカーネルは6.8.0-138-generic。[記事の4つの境界](https://developer.nvidia.com/ja-jp/blog/running-ai-agents-securely-with-openshell-on-kubernetes/#4_つの境界)・[ドライバーの説明](https://github.com/ai-openshell/openshell/blob/v0.1.11/crates/openshell-driver-kubernetes/README.md#L73-L85)
3. 各名前空間でネットワークプラグイン（CNI）が送受信の両方にNetworkPolicyを適用できるか確かめる。Kubernetesは強制機能がなくてもポリシーを受理する。同じPodに複数のポリシーが適用されると方向ごとの許可範囲は和集合になるため、対象となるルールをまとめて確認する。[OpenShellの前提](https://docs.nvidia.com/openshell/v0.1.11/kubernetes/setup)・[Kubernetesの仕様](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
4. 制御用TCP接続と外部サービスへの通信を分けて読む。v0.1.11で新しく作った環境ではWorkload内のランタイムがSupervisorへ接続する。外部への接続はSupervisorがポリシーを確認して開始する。旧構成では制御用接続の開始方向が逆になる。[接続モード](https://github.com/ai-openshell/openshell/blob/v0.1.11/crates/openshell-driver-kubernetes/README.md#L113-L150)
5. 認証情報を渡す宛先を確認する。記事のOpenAI連携では、Workload内の環境変数にはプレースホルダーが入り、Supervisorが許可された宛先への送信時に実際のキーを使う。確認項目にはProviderの接続先と、サービス側でキーに与えた権限も含める。[記事の確認例](https://developer.nvidia.com/ja-jp/blog/running-ai-agents-securely-with-openshell-on-kubernetes/#sandbox_の作成)・[Providerの仕様](https://docs.nvidia.com/openshell/v0.1.11/how-it-works/providers/overview)
6. 通信の承認画面で実行ファイル、宛先、ポートを読む。記事で依頼したコマンドは `wget` だが、提案は `busybox` から `github.com:443` への接続を許すL4ルールだった。特定のリポジトリや読み取り操作だけに絞るには、HTTPメソッドやパスを検査する設定も確認する。[承認例](https://developer.nvidia.com/ja-jp/blog/running-ai-agents-securely-with-openshell-on-kubernetes/#network_制御の確認)・[通信ルールの2段階](https://github.com/ai-openshell/openshell/blob/v0.1.11/docs/how-it-works/policies/network-rules.mdx#L57-L97)

## 接続方向を照合した結果

[v0.1.11のセットアップガイド](https://docs.nvidia.com/openshell/v0.1.11/kubernetes/setup)はSupervisorから接続すると説明する。一方、同じ版の[新規作成処理](https://github.com/ai-openshell/openshell/blob/v0.1.11/crates/openshell-driver-kubernetes/src/driver.rs#L2719-L2727)は `RuntimeInitiated` を記録し、[既存環境の判定処理](https://github.com/ai-openshell/openshell/blob/v0.1.11/crates/openshell-driver-kubernetes/src/driver.rs#L361-L383)は接続モードの記録がない場合などに `SupervisorInitiated` を選ぶ。記事の図は新規作成時の実装と一致する。運用中の環境ではSandboxのアノテーションと稼働中の世代を照合する。

## 出典と確認範囲

- 2026年12月21日JSTにNVIDIAの記事、[OpenShell v0.1.11](https://github.com/ai-openshell/openshell/blob/v0.1.11/README.md)の文書とKubernetesドライバー、Kubernetes公式文書を確認した。
- 拒否と承認後の成功は著者の報告。実機での再現、個別クラスタでのポリシーの適用状況、ほかの経路を含む隔離の有効性は未検証。

関連ノートは[OpenShellのCNCF採択とエージェント基盤](2026-nvidia-openshell-infrastructure.ja.md)。

[テーマ索引](README.ja.md)
