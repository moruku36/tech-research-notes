**日本語** | [English](2026-aws-security-architect-agent-sra.md)

# AWS Security Architect Agent──評価できる範囲と設計案・承認の境界

## 概要

AWSが2026年12月10日に公開したSecurity Architect Agent for AWS（SA3）は、AWS Organizationsの構成をAWS Security Reference Architecture（SRA）の指針と照合し、設計・実装計画づくりを支援するローカルのオープンソースMCPサーバー。評価手順やツールを提供するのがSA3で、提案を書くのはMCPクライアント側のモデル。計画ができても、修正が配備されたわけではない。

## 実務向け6行

1. 検証用組織で読み取り評価から始める。初期対象はOrganizationsの構成とGuardDuty、Security Hub CSPM、Config、CloudTrailの一部で、AWSの全統制を網羅しない。
2. 評価できなかった項目を明示する。推奨構成はSA3用ロールを管理アカウントに置かないため、そのロールが必要な項目は「未評価」であり、合格ではない。
3. オペレーターと各メンバーアカウントのIAMロールを別々に確認する。一時認証情報と信頼先の限定は有用だが、読み取り専用でも組織やセキュリティの機微な設定を取得できる。
4. MCPサーバーだけでなくクライアント側のデータ経路も確認する。AWSによれば、プロンプトとツール結果はクライアントから選択したモデル事業者へ送られる。ローカルのMCPサーバーでも処理全体はローカルではない。
5. Bedrockの知識ベース、生成した提案、成果物の保存を分けて扱う。AWSの説明では計画の保存・出力前に承認を求める。実際のインフラ変更は別途レビューし承認する。
6. 計画生成だけでなく、レビューから配備までを見積もる。AWSの約300アカウントの社内試験では評価が約1分、優先順位付き計画の作成まで2分未満。修正完了時間や規制適合の測定ではない。

## 根拠と未確認点

記事は3アカウントの例で、ログの構成不足を指摘し、組織全体の証跡と専用Log Archiveアカウントを提案する。これは設計支援のデモであり、AWSはPCI DSS等を評価・認証するものではないと明記している。公開READMEでは、対象リージョンやアクセス可能なアカウントにより評価範囲が変わる。

## 出典と確認範囲

[AWS公式記事](https://aws.amazon.com/blogs/security/introducing-security-architect-agent-for-aws-an-mcp-server-for-aws-sra-alignment/)、[提示の日本語ロケールのURL](https://aws.amazon.com/jp/blogs/security/introducing-security-architect-agent-for-aws-an-mcp-server-for-aws-sra-alignment/)、[公開リポジトリのREADME](https://github.com/awslabs/security-architect-agent)。2026年12月11日JSTに本文・ロール構成・評価範囲・承認とデータ経路を確認。導入、AWS組織での実行、独自の性能測定は行っていない。

関連：[AWS AgentCoreのStrands Box](2026-aws-strands-box-agentcore-isolation.ja.md)は、実行環境の隔離を扱う別の層。

[テーマ索引](README.ja.md)
