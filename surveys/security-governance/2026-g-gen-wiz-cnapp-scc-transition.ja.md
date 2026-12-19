**日本語** | [English](2026-g-gen-wiz-cnapp-scc-transition.md)

# G-genのWiz解説とSecurity Command Centerの移行

## 概要

10月14日公開、12月18日更新のG-genの記事は、開発・CI/CDを扱うWiz Code、クラウド構成のリスクを把握するWiz Cloud、実行時の検知・対応を担うWiz Defendを解説する。3製品はSecurity Graphで検出結果とクラウド資産を関連づける。Googleは2026年3月11日に買収完了を発表し、Wizブランドとマルチクラウド対応を継続する方針を示した。期限のある論点はSecurity Command Center（SCC）Enterpriseの提供終了。[G-genの記事](https://blog.g-gen.co.jp/entry/wiz-explained) · [Googleの買収完了発表](https://cloud.google.com/blog/products/identity-security/google-completes-acquisition-of-wiz)

## 実務向け6行

1. SCC Enterpriseで現在使う機能を棚卸しする。Googleの文書では2027年5月21日に提供終了し、同日以降にPremiumへ自動移行する。Premiumの対象はGoogle Cloud。AWS・Azureの接続、アラートの配送先、コンプライアンス画面のどれを使っているか洗い出し、移行先での対応を確認する。[SCCのティア仕様](https://docs.cloud.google.com/security-command-center/docs/service-tiers)
2. スナップショットの処理場所と必要な権限を記録する。WizはクラウドAPIによる資産の把握と、スナップショットを利用したディスク読み取りを説明している。Wiz側で動かすスキャナーではスナップショットの作成・共有・削除権限が必要な場合がある。利用者側で処理し検出結果を送る構成も資料にある。接続先ごとに現行の提供条件、データの処理地域、監査記録を確認する。[Wizのスキャン構成](https://www.wiz.io/blog/the-wiz-approach-to-agentless-scanning)
3. 構成の把握と実行時監視のカバー範囲を別々に測る。APIとスナップショットで分かるのは取得時点の状態。DefendはクラウドやSaaSのログを取り込み、対応ワークロードでは追加のeBPFセンサーから挙動を取得できる。VM、Kubernetes、マネージドサービスごとに使える信号を記録し、管理下の検証環境で検知までの時間を測る。[Wiz Defend](https://www.wiz.io/platform/wiz-defend) · [実行時の観測範囲](https://www.wiz.io/academy/cloud-security/runtime-cloud-security)
4. Security Graphの指摘から修正担当を決める。Wizは検出結果を外部公開、IDの権限、データの機密性と関連づける。検出に使った情報と担当を確かめてからイシューを閉じる。Wiz Codeが作成元リポジトリを示す場合は、紐づきと承認済みの修正がデプロイされたことを確認する。[Wiz Cloud](https://www.wiz.io/platform/wiz-cloud) · [Wiz Code](https://www.wiz.io/platform/wiz-code)
5. 自動調査の結論と根拠を担当者の調査と突き合わせる。G-genは段階導入を提案している。本番変更には承認を残し、MCPクライアントへのデータ送信も監査する。確認した公開資料からは、自組織での誤判定や見逃しの割合は分からない。[G-genの記事](https://blog.g-gen.co.jp/entry/wiz-explained) · [Wiz Workflows](https://www.wiz.io/blog/introducing-wiz-workflows)
6. 実際のワークロードと連携機能をもとに見積もる。G-genはワークロード数などに応じた個別見積もりを案内している。Wizの公開料金ページにはWiz One、Wiz Go、個別構成が掲載されており、単価は公開されていない。見積もりではワークロードの数え方、センサーの対象、含まれる機能を確認する。[Wizの料金案内](https://www.wiz.io/pricing)

## 出典と確認範囲

2026年12月19日（JST）に、Wizの販売・導入支援を行うG-genの記事から、構成、製品の対象、自動化、導入と料金の各節を読み、上記のGoogleとWizの公開資料を照合した。実テナントでのコネクター権限、検出範囲・性能、契約価格は独立に検証していない。

## 関連ノート

- [マルチクラウドのセキュリティアーキテクチャ](2026-multi-cloud-security-architecture.ja.md)
- [GoogleのVirusTotal・Wiz連携によるAIスキルのスキャン](2026-google-virustotal-wiz-skills-scan.ja.md)

[テーマ索引](README.ja.md) | [読書一覧](../../docs/reading-list.ja.md)
