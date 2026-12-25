**日本語** | [English](2026-aws-agentcore-third-party-guardrails.md)

# Amazon Bedrock AgentCoreで外部ガードレールの検出結果を使って操作を制御する

## 概要

[AWSの12月23日の記事](https://aws.amazon.com/jp/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/)は、Amazon Bedrock AgentCoreのポリシーで外部のガードレールを使う一般提供機能を紹介した。発表時点でCheck Point、Netskope、Rubrik、SentinelOne、Zscalerの5社に対応し、CrowdStrikeは対応予定だった。[リージョン表](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-guardrails-in-policies.html#guardrails-regional-availability)では東京も外部検査、ストリーミング応答の検査、リクエストのマスキングに対応する。

### 誰が何を判定するか

対象はAgentCore Gatewayを経由し、ポリシーで指定した操作とデータの箇所に一致する通信。既存契約を使って外部サービスを登録し、認証情報はAgentCore Identityで扱う。外部サービスが選択された内容を検査し、AgentCoreが検出結果とCedarの条件から最終的な許可・拒否を決める。個々の検出器としきい値を指定する方法と、管理済みのプロファイルを呼ぶ方法がある。[プロバイダー別の仕様](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-third-party-guardrails-reference.html)で判定項目と戻り値を確認できる。

### ログだけで試すときも外部に送る

AWSの例では、まず `LOG_ONLY` で実際には遮断せず、CloudWatchで許可・拒否の見込みを確認する。検査は実行されるので、この段階から送信を許可されたデータを使う。拒否件数だけでは誤検出が分からない。正常な依頼と拒否すべき依頼の期待値を用意し、判定理由を照合してから `ENFORCE` に移す。

[公式ガイド](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-third-party-guardrails.html)によると、強制時に検査先が応答できない場合や認証エラー時は、該当する要求や応答を拒否し、配信中ならストリームを終了する。ストリーミングでは検査ごとにそれまでに受け取った全文を送る。長文では1応答に複数の同期呼び出しが生じるため、利用上限、遅延、料金を実際の応答長で見積もる。

## 実務向け6行

1. ゲートウェイを通る操作と対象外の経路を一覧にする。
2. 外部に送る項目と提供元のデータ保持条件を確認する。
3. 許可と拒否の期待値を付けたテストをログのみのモードで試す。
4. ゲートウェイの判定と提供元の検出理由を突き合わせる。
5. 長い応答で検査回数と提供元ごとの遅延を測る。
6. 検査サービスが停止した場合の影響と利用者への案内を確認する。

## 出典と確認範囲

2026-12-25 JST追加。AWSの記事と開発者ガイドの対応表、各社の仕様、検査失敗時の挙動を照合。東京での機能提供は、外部サービスが国内で処理する保証にはならない。個別契約、実際の処理地域、料金、誤検出率は未確認。

[テーマ索引](README.ja.md)
