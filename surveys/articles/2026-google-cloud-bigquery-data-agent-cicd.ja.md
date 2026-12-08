**日本語** | [English](2026-google-cloud-bigquery-data-agent-cicd.md)

# BigQueryデータエージェントのCI/CDと公開サンプルの検証範囲

## 概要

- Google Cloudは、公開済みBigQueryデータエージェントの指示、検証済みクエリ例、用語集、テーブル参照をJSONに書き出し、Gitでレビューし、Cloud Buildで開発・ステージング・本番の各プロジェクトへ昇格させる構成を示した。
- 昇格にはConversational Analytics APIを使う。公開サンプルではノーコードエージェントのA2AカードもAgent Registryに登録する。登録による発見、エージェントの呼び出し、元データの参照は別々に認可を確認する必要がある。
- 記事の例はプロジェクトIDとデータセットIDの両方を置換できる。確認した公開実装が置換するのは元プロジェクトの参照で、データセット名とテーブル名は環境間で同じ前提。デプロイ前のテストはデプロイ処理のオフライン検証で、実環境のSQL回答の評価ではない。

## 実務向け6行

- 指示文、検証済みSQL、用語集、データソースの変更をGit上で分けてレビューする。
- 環境ごとの参照先とスキーマを照合し、列の説明やエクスポートされないエージェント固有の設定も確認する。
- PRビルドには書き込み権限のない別の実行IDを使う。PRで書き換えられるdry-run設定を権限の境界にしない。
- ステージングでは既知のデータを使い、代表質問の生成SQL・結果・クエリ課金上限を確認する。
- 実際の呼び出し主体で許可・拒否を試し、エージェントを発見できることとBigQueryデータを読めることを分けて検証する。
- 旧版への復帰を練習し、エージェント設定だけでなく、参照テーブル・IAM・レジストリの状態も照合する。

## 書誌・確認範囲

- 2026-12-09 JSTに記事本文とGoogle Cloudの公開サンプルのREADME・Cloud Build設定を確認。クラウドへのデプロイ、サンプルの実行、回答精度の測定は未実施。
- [Kash Arcot、Azul LuquetによるGoogle Cloudの記事](https://cloud.google.com/blog/products/data-analytics/how-to-build-cicd-pipelines-for-bigquery-data-agents)と[BigQueryデータエージェントの公式文書](https://docs.cloud.google.com/bigquery/docs/create-data-agents)。
- 公開サンプルの確認版 `f414e4e` の[README](https://github.com/GoogleCloudPlatform/data-agent-deployer/blob/f414e4e059c3bd2ce6fb5d8e828b6efbe24d377b/README.md)と[cloudbuild.yaml](https://github.com/GoogleCloudPlatform/data-agent-deployer/blob/f414e4e059c3bd2ce6fb5d8e828b6efbe24d377b/cloudbuild.yaml)。

## 資料の読み方

デプロイ成功が示すのは、設定が適用でき、参照先テーブルが存在することまで。空のテーブルでもAPIの存在確認は通る。公開サンプルのテストだけでは、回答の正しさ、呼び出し元のIDが実環境で意図どおり伝わるか、JSONを戻せばスキーマや権限まで復旧するかは分からない。
