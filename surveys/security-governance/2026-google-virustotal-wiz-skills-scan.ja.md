**日本語** | [English](2026-google-virustotal-wiz-skills-scan.md)

# VirusTotal Skills ScanとWizで見るエージェントスキルの検査範囲

## 概要

Google Cloudが、エージェントのスキルファイルやパッケージを対象とするVirusTotal Skills Scanを発表した。脅威情報、Geminiによる意味の分析、安全性分類器を組み合わせ、スキルの指示に含まれるリスクを判定するという。VirusTotalでは画面とAPIに結果が出る。Wizでは判定をSecurity Graphの既存の情報に自動で付加する。

## 実務向け6行

1. 承認するスキルの取得元・版・ハッシュを記録し、判定を実際にインストールするファイルに結びつける。
2. Wizでは配備先、外部公開の有無、実行IDの権限と機密データへのアクセスを見て、検出したスキルの対処順を決める。
3. 判定を配備の判断に使うなら、曖昧な結果の確認担当と、どの結果で配備を止めるかを決めておく。
4. 社内資料を提出する前に経路を確認する。VirusTotalは通常経路での共有と別サービスのPrivate Scanningを文書化している。Private ScanningでSkills Scanを使えるかは未確認。
5. 配備後はツール権限と外向き通信を絞り、重要な操作を記録して想定外の動作を追えるようにする。
6. 承認済みサンプルと実際の配備台帳を照合し、未検出の資産、確認にかかる時間、誤判定を把握する。発表に適合率・再現率や配備形態別の検出範囲を示す測定値はない。

## 出典と確認範囲

- [Google Cloud公式発表](https://cloud.google.com/blog/products/identity-security/securing-the-ai-supply-chain-with-virustotal-and-wiz?hl=en)。著者はMarc ManzanoとAviel Erdis。取得したページの表示と公開メタデータは2026年12月11日、検索索引の英語版は12月10日と表示。
- [VirusTotalの通常提出](https://docs.virustotal.com/docs/how-it-works)と[Private Scanning](https://docs.virustotal.com/docs/private-scanning)。2026年12月12日JSTに公開資料を照合。個別契約での提供状況、Private ScanningでのSkills Scan対応、検出結果は未確認。

関連：[企業向けエージェントのGoogle Workspace・Cloud統制](2026-google-cloud-enterprise-agent-controls.ja.md)。

[テーマ索引](README.ja.md)
