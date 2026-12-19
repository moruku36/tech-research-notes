**日本語** | [English](2026-aws-patchy-agentcore-systems-manager.md)

# AWS Patchyの変更承認とパッチ適用後の確認

## 概要

AWSが2026年12月18日に紹介したPatchyは、複数アカウントのEC2向けにパッチ適用計画を作るサンプル。Amazon Bedrock AgentCore上のエージェントがInspectorの検出結果、保守時間帯、適用基準、対応期限を突き合わせる。運用担当者が画面で計画を承認すると、Systems Manager Automationが適用を担う。記事の例では、開発環境で指摘のあった4台への修正が入った後も、Inspectorの再スキャン待ちで指摘は未解消と表示された。[AWS記事](https://aws.amazon.com/jp/blogs/mt/agentic-patch-management-with-amazon-bedrock-agentcore-and-systems-manager/)・[Automationの仕組み](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-automation.html)

## 実務向け6行

1. 検出された台数と変更対象を照合する。AWSの例では開発環境5台のうち該当は4台。環境指定の計画は5台を対象とし、指定パッケージが入っている各端末で更新する。該当機だけに絞るにはインスタンスIDを指定する。適用範囲と並列度に関わる `PatchAutomation` と `Environment` タグの変更権限も確認する。[検証環境の例](https://aws.amazon.com/jp/blogs/mt/agentic-patch-management-with-amazon-bedrock-agentcore-and-systems-manager/)
2. 保守枠の名前だけで対応済みと判定しない。記事の例では毎日の保守枠にインストール処理がなかった。修正を許可するパッチ基準、必要な再起動、期限前に終わる予定まで確認する。[運用ガイド](https://github.com/aws-samples/sample-agentic-patch-management/blob/c0102c65013a011f59bf7154ff45e31739ff8f9a/docs/operations.md#reviewing-and-approving-a-change)
3. 承認はチャットから切り離す。S3上で実行側が計画と実行権の取得を、画面側が承認・取消を記録する。実行時には計画作成から15分と承認から10分の両期限、会話、計画のハッシュ、承認者の役割を照合し、条件付き書き込みで二重実行を防ぐ。申請者と承認者の分離は追加設定。[承認処理](https://github.com/aws-samples/sample-agentic-patch-management/blob/c0102c65013a011f59bf7154ff45e31739ff8f9a/agent/helper/plans.py#L139-L188)・[権限分担](https://github.com/aws-samples/sample-agentic-patch-management/blob/c0102c65013a011f59bf7154ff45e31739ff8f9a/docs/security.md#the-approval-chain)
4. 通常の承認手順がどこで強制されるかを確認する。サンプルでは実行ロール自体に専用ランブックの起動権限がある。承認を必須とする本番設計では、実行主体を分離し、管理者による監査記録の上書きも防ぐ必要がある。[脅威モデルと制約](https://github.com/aws-samples/sample-agentic-patch-management/blob/c0102c65013a011f59bf7154ff45e31739ff8f9a/docs/security.md#threat-model)
5. 実行完了、サービスの健全性、指摘の解消を分けて記録する。次環境への移行判断に使う健全性確認は、各実行の完了、SSMのオンライン状態、CloudWatchアラームを見る。前段未確認時は既定で警告し、`REQUIRE_STAGED_ROLLOUT=true` で計画を拒否する。CVEについては再起動待ち、再スキャン待ち、修正未導入を別途確認する。[判定コード](https://github.com/aws-samples/sample-agentic-patch-management/blob/c0102c65013a011f59bf7154ff45e31739ff8f9a/agent/helper/verification.py#L86-L126)・[段階展開](https://github.com/aws-samples/sample-agentic-patch-management/blob/c0102c65013a011f59bf7154ff45e31739ff8f9a/agent/helper/change_controls.py#L131-L168)
6. 復旧範囲を事前に確認する。停止しても開始済みの処理は完了し得る。ロールバックはyum・dnfのみで、実行時間帯に始まった別のパッケージ変更も戻し得る。記事のサンプルではCVE指定はWindows、重大度指定はUbuntuとDebianに未対応。[停止と復旧](https://github.com/aws-samples/sample-agentic-patch-management/blob/c0102c65013a011f59bf7154ff45e31739ff8f9a/docs/operations.md#after-a-run)・[OS別の制約](https://aws.amazon.com/jp/blogs/mt/agentic-patch-management-with-amazon-bedrock-agentcore-and-systems-manager/)

## 出典と確認範囲

- 2026年12月20日JSTにPraveen Bhat、Justin Thomasの[記事](https://aws.amazon.com/jp/blogs/mt/agentic-patch-management-with-amazon-bedrock-agentcore-and-systems-manager/)、AWS公式文書、[サンプル](https://github.com/aws-samples/sample-agentic-patch-management/blob/c0102c65013a011f59bf7154ff45e31739ff8f9a/README.md)のコミット `c0102c6` にある運用・セキュリティ文書と該当コードを照合した。
- 台数と再スキャン待ちの例はAWSのテスト環境での報告。AWSへのデプロイ、パッチ適用、復旧、IAMの実効権限の検証は行っていない。

[テーマ索引](README.ja.md)
