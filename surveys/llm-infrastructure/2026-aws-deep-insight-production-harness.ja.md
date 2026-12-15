**日本語** | [English](2026-aws-deep-insight-production-harness.md)

# AWS Deep Insightの本番向けハーネスと計測範囲

## 概要

- AWSの12月15日の事例は、CSVと分析依頼からDOCXを作るサンプルDeep Insightを扱う。マネージド構成ではBedrock AgentCore Runtimeで処理を調整し、生成した分析コードはFargateで実行する。ALBのスティッキーセッションでリクエストを振り分け、メモや成果物をS3に保存する。
- 14日分・830取引を使った22.5分の1セッションでは、Fargateの79回の実行でコード処理が合計19.8秒だった。記事のモデル構成と2026年4月の米国西部（オレゴン）の公開価格で試算すると、合計は約4.13ドル、うちモデルのトークン代は約4.09ドルだった。1回の実行の内訳として読む。

## 実務向け6行

- 分析コードとオーケストレーションで、必要な資源や隔離の境界が異なるかを測る。
- セッションやコンテナの消失後に残る状態と、再計算が必要な状態を確かめる。
- 中間成果を永続化し、セッションごとの再試行と削除の扱いを決める。
- 実行環境、モデル、ストレージ、通信の費用を分けて集計する。
- 人間のレビューが時間切れになった場合と、監督者やツールが使えない場合の挙動を試す。
- 本番の想定を置く前に、代表的な同時実行数と遅い側の応答時間を測る。

## 未確認点

- 追跡した実行は1回で、別構成との同条件比較はない。代表的な費用、遅い側の応答時間、同時実行時の失敗率、コンテナ消失からの復旧は未検証。
- AWSのクォータではAgentCoreのmicroVMセッションの最大時間は8時間。実行環境の寿命とS3上の成果物の保存期間は別に設計する。

## 出典と確認範囲

- 2026年12月16日JSTに、取得できた英語版の記事、公開サンプルのマネージド構成、ランタイムのクォータを照合した。環境のデプロイや費用の再計測は行っていない。[AWS英語版](https://aws.amazon.com/blogs/machine-learning/harness-engineering-in-practice-moving-deep-insight-from-development-to-production/) · [公開サンプル](https://github.com/aws-samples/sample-deep-insight) · [AgentCoreクォータ](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/bedrock-agentcore-limits.html) [投稿された日本語ロケールURL](https://aws.amazon.com/jp/blogs/machine-learning/harness-engineering-in-practice-moving-deep-insight-from-development-to-production/)

[テーマ索引](README.ja.md) | [読書一覧](../../docs/reading-list.ja.md)
