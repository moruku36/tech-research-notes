**日本語** | [English](2026-google-cloud-account-takeover-hardening.md)

# Google Cloudのアカウント乗っ取り対策と各制御の適用範囲

## 概要

Google CloudのCISO、Chris Betzによるアカウント乗っ取り対策。サードパーティーの認証情報、過剰な権限を持つ鍵、開発環境からの漏えい、シークレットへのアクセスの4領域を扱う。侵害を防ぐ設定に加え、費用の抑制、調査、復旧にも触れている。

## 実務向け6行

1. 外部連携の固定鍵は対応できるところからWorkload Identity Federationへ移す。許可するIDプロバイダーとリポジトリやワークロードの条件を絞り、移行後にアクセス範囲を確認する。
2. 既存のサービスアカウント鍵を棚卸しし、管理者を決める。鍵の作成禁止や有効期限の制約は新規の鍵に効く。既存鍵の廃止やローテーションは依存先を確認して進める。
3. デフォルトのサービスアカウント、CI、エージェントの常設権限を減らす。専用IDと短命な認証情報を使い、IAM・課金・破壊的操作には明示的な承認を設ける。
4. 上流のIDプロバイダーで耐フィッシング認証と復旧手順を検証する。Googleによればブラウザーの端末への結びつけは、gcloudの更新トークンやローカルのApplication Default Credentialsファイルには及ばない。
5. 必要な適用範囲で課金制御を検証する。支出上限は割引前の概算が設定値を超えたときに、指定プロジェクトの対象サービスの新規利用を停止する。処理中のリクエストや稼働を続ける固定費には課金が残り得る。
6. 調査と復旧に必要な記録を守る。課金・ID・重要サービスのデータアクセスログを分離した保管先に送り、調査時の読み出しとバックアップからの復旧を演習する。

## 根拠と適用範囲

Cloud Threat Horizonsの2026年上期版では、調査対象となった2025年下期の主要クラウド・SaaS環境のインシデントの83%で、IDに関する問題が初期アクセスに関与した。別のGoogle Cloudの系列では、弱い認証情報や認証情報の欠如が初期侵入経路だった割合が2025年上期47.1%から下期27.2%に下がった。2つの数字は対象集団が異なり、時期の比較だけで特定の対策の効果は判定できない。

## 出典と確認範囲

- [Google Cloud公式記事](https://cloud.google.com/blog/products/identity-security/practical-steps-to-harden-your-cloud-against-machine-speed-account-takeover?hl=en)。著者はChris Betz。提示ページの表示と公開メタデータは2026年12月12日、検索索引版は12月11日と表示。
- [Threat Horizons報告書](https://cloud.google.com/security/report/resources/cloud-threat-horizons-report-h1-2026)、[IAM組織ポリシー仕様](https://docs.cloud.google.com/organization-policy/restrict-service-accounts)、[支出上限の仕様](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps)を2026年12月13日JSTに照合。個別環境の設定、支出停止の動作、対策効果の実測は未確認。

関連：[AnthropicのAI時代の防御指針](2026-anthropic-ai-transition-defensive-operations.ja.md)。

[テーマ索引](README.ja.md)
