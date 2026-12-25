**日本語** | [English](2026-aws-eusc-partition-aware-iac.md)

# AWS欧州主権クラウド向けIaCで共有するコードと分離する認証・状態

## 概要

[AWSの12月23日の解説](https://aws.amazon.com/jp/blogs/architecture/building-partition-aware-infrastructure-as-code-for-the-aws-european-sovereign-cloud/)は、同じCDKまたはTerraformのコードを通常のAWSとAWS European Sovereign Cloudに展開する例を示す。欧州主権クラウドは別パーティション `aws-eusc` にあり、リージョンは `eusc-de-east-1`。アカウント、Organizations、IAM、請求が独立しているため、リージョン名だけを変えても通常側のデプロイ権限は使えない。

### 一括置換が通用しない例

サービスの接続先には `amazonaws.eu` を使うが、記事の信頼ポリシーのサービスプリンシパルは `<service>.amazonaws.com` のまま。CloudFormationでは `AWS::Partition` と `AWS::URLSuffix` を使い分け、CDKではARNを `Stack.formatArn()`、サービスの指定を `ServicePrincipal` に任せる。Terraformでは `aws_partition` から対象環境の値を取得する。

[サービス別の公式ガイド](https://docs.aws.eu/esc/latest/userguide/services.html)で必要な機能を確認し、対象環境の設定に反映する。CDKの合成時またはTerraformの計画時に、作成するリソースを決める。通常側で生成した計画では動的に組み立てたARNも `arn:aws:` に解決済みなので、移行先の計画も生成して調べる。

### パイプラインを共有しても境界ごとに用意するもの

AWSの例では各パーティションにCI用のOIDCプロバイダーとロールを置き、ジョブごとに対象側で一時認証情報を取得する。CDKは各対象アカウントで初期設定し、Terraformはルートモジュールと状態保存用S3バケットを分ける。ECRの自動レプリケーションは境界を越えない。検証済みイメージはダイジェストを指定して通常側から主権側へ一方向にコピーする。

記事の `esc-preflight` 0.3.1は公開情報を使ったサンプル検査で11リソース中9件に指摘を出した。例えば、ARNの固定部分は機械的に直せても、通常側アカウントに代わる鍵ポリシーの許可先は設計者が選ぶ。9件すべてがデプロイ失敗を意味するわけではない。

## 実務向け6行

1. ARN、接続先、信頼先を用途別に洗い出す。
2. 対象環境ごとに必須機能と代替策を決める。
3. 両方の環境向けにテンプレートや計画を生成して確認する。
4. デプロイ用ロールと状態保存先を分ける。
5. 移送前後のイメージのダイジェストと対応アーキテクチャを照合する。
6. 自動修正できない権限や構成の判断を担当者に割り当てる。

## 出典と確認範囲

2026-12-25 JST追加。AWS記事、サービス別ガイドの案内、[AWSサンプルのREADME](https://github.com/aws-samples/sample-esc-preflight)を確認。READMEのコマンド例は `preflight-cli` 表記。検査結果は記事の実行時点に限られ、CLI実行、実環境への展開、個別の主権要件への適合確認は未実施。

[テーマ索引](README.ja.md)
