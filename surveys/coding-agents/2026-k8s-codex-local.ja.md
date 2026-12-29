**日本語** | [English](2026-k8s-codex-local.md)

# ローカルのCodexをKubernetesで動かし、Gitの変更履歴で承認を判断する

## 概要

[かいもの「k8sで作る安全なローカルAgentic開発環境」](https://zenn.dev/nakamuloud/articles/k8s-codex-local-agentic-dev)（2026年12月29日）は、Mac上でCodexを使う個人の構築記録。同じ `npm test` でも、リポジトリ内のスクリプトが変われば実行内容も変わる。毎回依存先まで読めないという問題から、著者は実行環境と外部操作の両方に制約を設けた。

### 誰が制約を変更できるか

Appleのcontainerで起動したLinux VMは1台。Codexと各MCPサーバーはその中の別々のPodで動く。CiliumNetworkPolicyでCodexから各MCPへの接続と、各MCPから外部への接続を別々に指定する。CodexにはPodの作成や通信ポリシーの変更を許さず、Argo CDの同期元はmainに固定する。作業ブランチで設定を書き換えても、それだけで稼働中の制約は変わらない。

### 接続できた後の操作をどう絞るか

- **AWS** — 稼働台数の照会に使うAWS MCPだけに、ViewOnlyAccessを付けたロールの一時認証情報を渡す。現状はMacで取得し、Kubernetes Secretとしてマウントする。有効期限までは使えるため、取り扱いのリスクは残る。ServiceAccountでSTSから直接取得する方式は将来案。
- **Git** — 著者のGit MCPはpush対象のコミットを一つずつ調べる。`.github/` 配下に変更があれば保留し、ホスト側のブラウザで人が差分を確認して承認する。最初のコミットでCIのテストを削り、次で復元すると最終差分には残らないが、送信する履歴には両方残る。このため確認単位をコミットにしている。

## 実務向け6行

1. 普段の端末にある認証情報と、作業に必要な権限を棚卸しする。
2. エージェントと各MCPについて、接続を開始する側と宛先を書き出す。
3. MCPごとに必要な外部操作を決め、認証情報の配布先を限定する。
4. 作業ブランチの編集権限と稼働設定の変更権限を分ける。
5. 履歴も外部に送る操作では、承認対象を各コミットで判定する。
6. 検証用リポジトリで、変更して元に戻した場合にも承認待ちになるか確かめる。

## 出典と確認範囲

2026-12-30 JST追加。記事本文と[著者の関連発表](https://speakerdeck.com/shoppingjaws/intent-as-code)を参照し、[AppleのCilium構成例](https://github.com/apple/container/blob/1.8.0/docs/cluster.md#example-cilium)、[CiliumのDNS制御例](https://docs.cilium.io/en/stable/security/dns/)、[AWSのViewOnlyAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/ViewOnlyAccess.html)を確認。著者の環境での通信制限やGit MCPの実装は独立検証していない。

[テーマ索引](README.ja.md)
