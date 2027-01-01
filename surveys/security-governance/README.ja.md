**日本語** | [English](README.md)

# セキュリティ・ガバナンス（プライバシー・組織ポリシー・暗号アジリティ・クラウド統制）

GenAI利用・暗号移行・マルチクラウド統制の一貫性をめぐる、組織面のセキュリティの問い。

## 2027-01-01追加

- [エージェントを替えても同じ判断になるか。共通ルールと証拠の読み取りを分ける](2026-shared-decision-ontology.ja.md) — Jiraの優先度と承認業務から、判断がそろう条件と誤った入力が残る理由を読む。

## 2026-12-31追加

- [Grokの学習にClaudeの出力を使ったとの報道とマスク氏の反論](2026-grok-claude-report.ja.md) — コード例の収集目標、実際の学習利用、アクセス停止を決めた主体を分けて確認する。

## 2026-12-30追加

- [無人のコーディングエージェントにAgentCore経由でモデルを使わせる](2026-aws-agentcore-m2m.ja.md) — OAuthクライアントの停止、発行済みトークンの期限、Gatewayから呼べるモデルを分けて管理する。

## 2026-12-28追加

- [トレンドマイクロとSakana AIの対談から考える防御情報の共有と変更の承認](2026-trend-micro-sakana-supply-chain.ja.md) — 各社で共有できる対策と、設備への適用を現場で判断する理由を分けて読む。

## 2026-12-25追加

- [AWS欧州主権クラウド向けIaCで共有するコードと分離する認証・状態](2026-aws-eusc-partition-aware-iac.ja.md) — ARNと接続先の解決、サービス差の判定、独立したデプロイ権限、イメージ移送を整理する。
- [Amazon Bedrock AgentCoreで外部ガードレールの検出結果を使って操作を制御する](2026-aws-agentcore-third-party-guardrails.ja.md) — 検査に送るデータ、ログだけで試す手順、外部サービス障害時の停止範囲を整理する。

## 2026-12-23追加

- [AWS Continuumの社内評価で報告の妥当性をどう判断したか](2026-aws-continuum-report-precision.ja.md) — 社内アプリでの適合率と、既知の問題を含む別の評価の分母を区別する。
- [OSS Scannerの報告後に保守担当者が修正した割合](2026-anthropic-oss-scanner-december.ja.md) — 報告全体の修正率とマージ済みの修正に占める原案採用率を分ける。
- [OWASP AIVSS v1.0で記録するAIエージェントの脆弱性の深刻度](2026-owasp-aivss-v1.ja.md) — CVSSとの併記、参考値Uの役割、証拠が不足した場合のリリース判断。

## 2026-12-22追加

- [GPT-6.2 Cyberの提供範囲と配布前の修正確認](2026-openai-gpt-6-2-cyber.ja.md) — Daybreakの対象モデル、実機での確認範囲、顧客側の安全記録の保管条件。
- [Web開発者の耐量子暗号移行と証明書の期限](2026-qiita-pqc-web-migration.ja.md) — Windowsとブラウザの信頼変更、ALBの既定値、SSHで実際に使われる鍵交換を確認する。
- [Google Cloud CISOが振り返る2026年のクラウド防御の教訓](2026-google-cloud-ciso-security-lessons.ja.md) — ID関連の初期侵入が83%だった調査の対象、既存の認証情報の整理、自動対応の範囲。

## 2026-12-21追加

- [KubernetesでのOpenShellの隔離と通信許可の確認](2026-openshell-kubernetes-runtime-controls.ja.md) — NVIDIAの実践記事とv0.1.11の実装。制御接続の方向、NetworkPolicyの適用、認証情報、通信承認の範囲。

## 2026-12-20追加

- [AWS Patchyの変更承認とパッチ適用後の確認](2026-aws-patchy-agentcore-systems-manager.ja.md) — AWSの構成例と公開コード。対象台数、承認の有効期限、健全性と再スキャン、復旧範囲。
- [MITNC-1.0のAnthropic除外条項と第三者のツール利用](2026-the-shop-mitnc-license.ja.md) — The Shopの独自ライセンス。再配布条件、第三者の利用、EUのデータマイニング規定。

## 2026-12-19追加

- [AnthropicのAI研究向け安全策と次期Opusの事前学習研究制限](2026-anthropic-ai-research-safeguards.ja.md) — 公式発表、API文書、社内評価とリスク報告。リクエストのブロック、旧モデルへの切り替え、訓練段階の変更。
- [G-genのWiz解説とSecurity Command Centerの移行](2026-g-gen-wiz-cnapp-scc-transition.ja.md) — SCCの提供終了、スキャン権限、実行時の観測範囲、料金の確認点。
- [Anthropicが挙げる防御側の中長期セキュリティ施策7件](2026-anthropic-seven-defensive-security-projects.ja.md) — 防御施策、公開ダッシュボード、NISTのインシデント指針。観測範囲、修正の段階、復旧。

## 2026-12-18追加

- [Anthropic EFSの顧客向けベータとゼロデータ保持の範囲](2026-anthropic-efs-customer-zdr.ja.md) — 発表、提供事業者向けガイド、ストレージ資料。適格条件、データの保管主体、対象API。

## 2026-12-17追加

- [デジタル庁DS-930「AI駆動開発実践ガイドブック」の適用範囲と確認項目](2026-digital-agency-ds930-ai-development.ja.md) — 初版、DS-920、源内基準。委託条件、独立した検証、導入効果を測る指標。
- [ARTEXの悪用報告で確認できたことと防御側の検証](2026-artex-defensive-observations.ja.md) — CERT-EU、FBI、Microsoft、Mandiant。事案の根拠、公開資産、IDのログ、封じ込め。
- [ドイツのGoogle Cloud DedicatedとThalesへの運用移管](2026-google-cloud-dedicated-germany-handover.ja.md) — GoogleとThalesの発表、Reuters、BSI、公式デモ。早期アクセス、運用権限、監査範囲。
- [Microsoft Agent 365で第三者エージェントをどこまで把握・制御できるか](2026-microsoft-agent-365-connected-platforms.ja.md) — Microsoftの発表とLearn。コネクター対応、識別子、テレメトリ、実行時制御。
- [サイバー防御向けGemini TitaniumとFairwind Beaconの提供条件](2026-google-gemini-titanium-fairwind-beacon.ja.md) — Googleの発表、Fairwindの審査要件、CodeMender資料、Gray Swanの公開比較。提供範囲、修正支援、SecOps評価。

## 2026-12-16追加

- [Gartnerの先端AIベンダー比較で分かること](2026-gartner-ai-frontier-vendor-landscape.ja.md) — 公開発表、比較図と調査要旨。企業単位の能力評価、公開範囲、調達で確認する証拠。

## 2026-12-15追加

- [NRIセキュア「セキュリティ・バイ・デザイン実現への道」──公開プレビューと調達事例](2026-nri-secure-security-by-design.ja.md) — 公開プレビュー、MS&AD事例、政府の指針。開発工程と調達時の証拠。
- [MicrosoftのMCRA 12月版──AIとエージェントを含むセキュリティ設計](2026-microsoft-mcra-december.ja.md) — Microsoftの発表と変更一覧。優先施策、ゼロトラスト、人とエージェントの運用。

## 2026-12-14追加

- [Govbot──チャットボットの試作から見える行政調達の課題](2026-anno-govbot-ai-procurement.ja.md) — 安野氏の論考、試作のREADME、公示と委員会質疑。FAQの品質、試作の費用、運用・保守調達の範囲。

## 2026-12-13追加

- [GitHubの2026年5月インシデント──流出範囲と対策の進捗](2026-github-may-security-incident.ja.md) — 12月の続報と公式勧告。社内リポジトリ、顧客提供情報、署名鍵、拡張機能の管理。
- [Google Cloudのアカウント乗っ取り対策と各制御の適用範囲](2026-google-cloud-account-takeover-hardening.ja.md) — Google Cloud記事と公式仕様。既存鍵、認証・権限、支出上限、ログと復旧。

## 2026-12-12追加

- [VirusTotal Skills ScanとWizで見るエージェントスキルの検査範囲](2026-google-virustotal-wiz-skills-scan.ja.md) — Google Cloudの発表とVirusTotal文書。パッケージの判定、実環境の露出、提出時の共有範囲。
- [AnthropicのAI時代の防御指針と現場で測るべきもの](2026-anthropic-ai-transition-defensive-operations.ja.md) — Anthropicの防御指針と関連一次資料。公開範囲、緊急更新、認証・権限、調査体制。

## 2026-12-11追加

- [AWS Security Architect Agent──評価できる範囲と設計案・承認の境界](2026-aws-security-architect-agent-sra.ja.md) — AWS公式発表と公開README。読み取り評価、管理アカウントの未評価項目、モデルへのデータ経路。
- [金融・大規模システムのGoogle Cloudエージェント統制──外向き通信と監査証跡](2026-google-cloud-financial-agent-governance-zenn.ja.md) — Zennの設計解説とGoogle公式文書。外向き通信のプレビュー、監査の記録範囲、保持ロック。

## 2026-12-10追加

- [OpenAIの脆弱性対応事例──共有部品の影響調査から更新配備まで](2026-openai-coordinated-vulnerability-response.ja.md) — OpenAIの事例とMicrosoftの更新文書。共有部品、製品別の影響、修正公開と配備の区別。

## 2026-12-09追加

- [AWS AgentCore上のStrands Boxと多層隔離の強制範囲](2026-aws-strands-box-agentcore-isolation.ja.md) — AWSの手順と公式文書。Boxのポリシー、microVM、ゲートウェイの資格情報、VPCでの隔離。
- [AnthropicのWorkload Authorization Grantとエージェント識別の限界](2026-anthropic-workload-authorization-grant.ja.md) — 発表・ドラフト・ベータ文書。発行者の信頼、接続先での認可、セッション監査。

## 2026-12-08追加

- [Amazon Bedrockの推論統制と強制範囲](2026-aws-governed-bedrock-inference.ja.md) — AWSの手順とサンプル。ID連携、認証情報発行時の予算判定、リージョン横断の統制。

## 2026-12-06追加

- [OpenAI・Anthropicの暗号上の発見と耐量子暗号への移行前倒し](2026-openai-anthropic-cryptography-disclosure-pqc.ja.md) — 12月5日の共同声明。公表された影響範囲、米政府への報告、移行目標の前倒し。

## 2026-12-05追加

- [Bill Gates氏が米議会に提案したAI政策の100日計画](2026-bill-gates-congress-ai-100-day-agenda.ja.md) — 公開書簡。行政サービスの実証、雇用への備え、先端モデルの監督、未成年者保護。
- [米ホワイトハウスの自主協定とフロンティアAI監査の実施目標](2026-white-house-si-accord-audit-milestones.ja.md) — 報道と一次資料。社内チーム、外部監査人、技術統制、取締役会レビューの目標日。
- [AWS IAMのエージェント・ワークロードIDプレビュー](2026-aws-iam-agent-workload-identity-preview.ja.md) — AWS公式資料。ロールと操作主体、短期資格情報、条件付き認可と監査。

## 2026-12-04追加

- [NSAが国家安全保障システムに求める耐量子暗号への移行](2026-nsa-nss-cnsa2-immediate-pqc-transition.ja.md) — NSA告知とCNSA 2.0 FAQ。国家安全保障システムの調達、機器更新、期限。
- [CloudflareのProject Quantum Leapと2027年の移行計画](2026-cloudflare-project-quantum-leap-2027-roadmap.ja.md) — Cloudflare公式発表。鍵確立と認証、MTC・TLS・SSH・JWTの予定、接続区間。

## 2026-12-03追加

- [12月2日の耐量子暗号移行に関する業界共同声明](2026-industry-joint-statement-pqc-migration.ja.md) — 共同声明と公的機関の一次資料。NIST標準への移行、脅威評価、実装計画。

## 2026-12-02追加

- [格子暗号研究を受けたCloudflareの耐量子暗号評価](2026-cloudflare-pqc-lattice-research-practical-security.ja.md) — Cloudflareの技術見解とNIST標準。漸近的な結果、実用パラメータ、移行状況。

## 2026-12-01追加

- [Banned From Googleで考えるアカウント停止時の継続性](2026-bannedfromgoogle-account-continuity.ja.md) — 独立ガイドとGoogle公式情報。ログイン依存、異議申し立て、データ持ち出し。
- [Cloudflare Radarの耐量子TLS指標が測る範囲](2026-cloudflare-radar-post-quantum-tls.ja.md) — 公開ダッシュボードと公式資料。リクエスト比率、オリジン対応、集計範囲。
- [AWS GovCloudでのClaude Mythos 5.2の利用条件](2026-anthropic-mythos-52-bedrock-govcloud-access.ja.md) — AnthropicとAWSの発表。モデル提供、組織の利用資格、責任共有。

## 2026-11-30追加

- [Hirundoによる判定モデルの地域バイアス評価](2026-hirundo-decision-model-matched-pair-bias.ja.md) — ベンダー評価。対応のある依頼、制限スコアの差、回帰評価。

## 2026-11-29追加

- [Bill Gates氏が語るコーディングAIと重み公開のガバナンス](2026-bill-gates-coding-ai-open-weights-governance.ja.md) — インタビュー報道。コーディング能力の見立て、重要ソフトウェアの防御、モデル公開の監督。

## 2026-11-26追加

- [Ignite 2026のAzureデータベースセキュリティ更新](2026-azure-database-security-ignite.ja.md) — Microsoftの発表と公式資料。提供段階、鍵とIDの範囲、ネットワーク切り替え。
- [Google WorkspaceとCloudの企業向けエージェント統制](2026-google-cloud-enterprise-agent-controls.ja.md) — Googleの発表と公式資料。アクセス、承認、データ保持の制約、適用日程。
- [GPUの供給電流から申告済みAIワークロードを照合する](2026-gpu-current-declared-workload-verification.ja.md) — プレプリントv1。異常検知、基準データの網羅性、外部から観測できる証拠の範囲。

## 2026-11-25追加

[Shirudo：Linuxの恒久パッチ配布までをつなぐ稼働中の暫定防御](2026-openai-cisco-shirudo.ja.md) — 共同発表と公式リポジトリ。運用者による承認、署名付きの防御、管理された実証の範囲。
[AWSのAPI・AIセキュリティ：棚卸し、マネージドルール、保護範囲](2026-aws-api-ai-security-discovery-protection.ja.md) — AWSの発表と開発者ガイド。APIの棚卸し、WAFの振る舞い・プロトコル検査、適用範囲。

## 2026-11-24追加

- [CrowdStrikeのZscaler買収合意とゼロトラスト統合構想](2026-crowdstrike-zscaler-zero-trust-agreement.ja.md) — 共同発表とSEC提出資料。株式交換、完了条件、製品統合の構想を確認。
- [Anthropicの企業向けコーディングエージェント保護ガイド](2026-anthropic-enterprise-coding-agent-security.ja.md) — 提供元のガイド。多層防御、権限管理、公表された試験の範囲を確認。

## 2026-11-23追加

- [MCPのセキュリティ対策をサーバー・ゲートウェイ・プロトコルで分担する](2026-mcp-security-three-tier-mitigation.ja.md) — プレプリントv1。3層の対策分担と、単一事例による確認の範囲。

## 2026-11-22追加

- [Sakana AIのセキュリティ研究グループ：設計での予防と集合的な防御](2026-sakana-ai-security-research-group.ja.md) — 組織設立発表。設計段階の予防、集合的な防御、公開統計の範囲を確認。
- [LLMによる脆弱性研究：実証の根拠、公開記録、防御側の対応](2026-sok-llm-vulnerability-evidence.ja.md) — 体系化研究のプレプリントv1。証拠の格付け、同期間のCVE件数、修正・対策評価の範囲を確認。

## 2026-11-21追加

- [OpenAIの敵対的蒸留対策と評価の読み方](2026-openai-adversarial-distillation-defenses.ja.md) — 企業の安全性報告。個別リクエストの保護、不正利用への措置、評価範囲を確認。
- [欧州向けGoogle Cloud Sovereign AI：運用主体と統制の範囲](2026-google-cloud-sovereign-ai-europe.ja.md) — 提供元・パートナーの発表。運用形態、鍵の管理、認定範囲を確認。

## 2026-11-18追加

- [Microsoft Perception：エージェント型セキュリティと検証の範囲](2026-microsoft-perception-ignite.ja.md) — 公式製品記事。対象範囲、パートナー評価の引用、プレビュー範囲を区別。

## 2026-11-17追加

- [複数AIによるログ解析：証拠確認と信頼度スコアを分ける](2026-multi-agent-system-log-anomaly-framework.ja.md) — 論文v1。根拠の確認と未校正の信頼度・未測定の正答率を区別。

- [GTIG：エージェント型侵入・資源悪用の観測と限界](2026-gtig-agentic-threat-threshold.ja.md) — 脅威調査。観測・帰属・予測・防御の提案を区別。

## 2026-11-15追加

- [Cursor侵害：委託先キー・エージェント記録・拡張配信](2026-cursor-fireworks-key-trace-exposure.ja.md) — 報道記事。一次報告を確認、記事本文は取得不可。

## 2026-11-14追加

- [Cairn悪用事例：自律的な侵入と認可の境界](2026-cairn-autonomous-intrusion-report.ja.md) — ベンダー調査。成果の集計単位と帰属の確度を確認。
- [FaceStealer：映像によるなりすましと保守者への攻撃](2026-facestealer-video-social-engineering.ja.md) — 報道記事。FBI・司法省の一次発表と照合。

## 2026-11-13追加

- [AIが挙げたクラウド脅威の検証と証拠](2026-ai-cloud-threat-validation.ja.md) — プレプリントv1。判定区分と分母を確認。

## 2026-11-12追加・再確認

- [CloudflareのGLM-5.3 KVキャッシュ露出と修正](2026-cloudflare-kv-cache-exposure.ja.md) — 提供者の障害・修正報告。影響範囲と対策の段階を部分確認。
- [Goldman SachsのコーディングAI利用制限に関する報道](2026-goldman-ai-coding-access-controls.ja.md) — Bloomberg報道。適用範囲・例外を確認、内部指針は未確認。
- [Anthropic利用ポリシー・2026年11月12日施行版](2026-anthropic-usage-policy-nov12.ja.md) — 提供者の利用規程。PDFと現行ページを照合。

## 2026-11-11追加

- [NVIDIA OpenShellとKubernetes上のエージェント基盤](2026-nvidia-openshell-infrastructure.ja.md) — NVIDIAとCNCFの発表を照合。

## 2026-11-09追加

- [Apiiro：エージェントの承認設定からGitHubへ漏れる秘密情報](2026-apiiro-agent-approval-secret-leaks.ja.md) — 企業調査記事。承認規則からの漏えい経路・件数の意味を確認／実際の秘密の探索・接続試験なし。

## 2026-11-08追加

- [Ubuntuの標準セキュリティ：Desktop・Serverとエージェントの隔離条件](2026-npaka-ubuntu-security-layers.ja.md) — 個人解説記事。本文・主要な公式資料を確認／AppArmor・Snap・UFWとDockerの条件を区別／実機検証未実施。
- [Macの標準セキュリティ：保護の層とAIエージェント利用時の限界](2026-npaka-macos-security-layers.ja.md) — 個人解説記事。本文・主要なApple公式資料を確認／OS間の優劣や防御率とは区別／実機検証未実施。
- [Windowsの標準セキュリティ：機能の適用条件とエージェントの権限](2026-npaka-windows-security-layers.ja.md) — 個人解説記事。本文・主要なMicrosoft公式資料を確認／機能の有効状態とアプリ権限を区別／実機検証未実施。
- [CVM-Store：機密VMの永続ストレージを守る設計](2026-cvm-store-confidential-vm-storage.ja.md) — システム論文プレプリントv1。脅威モデル・同期条件・性能を部分確認／再現未実施。

## 2026-11-06追加

- [Kubernetes上の自律エージェントを封じ込める多層防御](2026-kubernetes-autonomous-agent-containment.ja.md) — 一次資料の主要部分を確認。再現・独立検証は未実施。
- [OpenAIのLinuxカーネル脆弱性調査パイプライン](2026-openai-linux-kernel-vulnerability-pipeline.ja.md) — 一次資料の主要部分を確認。再現・独立検証は未実施。


- [QERS：IoT通信の耐量子暗号評価](2026-qers-pqc-iot.ja.md) — 一次本文を部分確認、結果に不一致あり。
- [NRIセキュア：指定ブログ確認待ち](2026-nri-ai-development-pending.ja.md) — 指定記事は未取得、関連公式発表は別資料として確認。

## 2026-10-30追加：AIエージェントのセキュリティ

- [危険な3条件（Lethal Trifecta）](2025-lethal-trifecta.ja.md)
- [OWASP エージェント型アプリケーションの10大リスク](2025-owasp-agentic-top10.ja.md)
- [Meta：エージェントの Rule of Two](2025-meta-rule-of-two.ja.md)
- [Google：AIセキュリティの防御戦略](2025-google-ai-security-frontier.ja.md)
- [CSA：MAESTRO 脅威モデリング](2025-csa-maestro.ja.md)
- [NVIDIA：Open Agent Safety Platform](2026-nvidia-open-agent-safety.ja.md)

## 2026-10-28追加

- [メルカリの全社エージェント活用とAIセキュリティ統制](2026-mercari-ai-security-governance.ja.md) — 登壇資料（AI×Security Conference 2026）。Speaker Deckの公開トランスクリプトを部分確認。多数のページは見出しのみ抽出され、図・詳細設定・発表音声は未確認。
- [Check PointとDaybreak：脆弱性調査から防御へ](2026-check-point-daybreak.ja.md) — 提供元の顧客導入事例。公式記事本文確認。時間短縮の測定条件、データ、実装は非公開で独立検証・再現未実施。

- [Claude Duetの安全設計](2026-claude-duet-safety-privacy-security.ja.md) — 公式製品記事。本文確認／独立検証未実施。
- [Claude Codeの記事公開時の漏えい経路](2026-claude-code-publication-leak-paths.ja.md) — 個人の実践記事。本文確認／再現未実施。

- [生成AIの禁止の次に必要なこと：シャドーAI・個人情報](2026-shadow-ai-ban-pii-governance.ja.md) — AIDB記事レビュー。主な参照論文と企業公式発表を確認。論文4本とは別計上。部分読了／再現未実施。

- [Agentic Inequality：AIエージェントを使える力の格差](2025-agentic-inequality.ja.md) — 一次資料を部分確認／実務向け7行・比較・限界・未実施の確認案を収録。

- [AWS・Azure・GCPを横断するマルチクラウド・セキュリティ設計](2026-multi-cloud-security-architecture.ja.md)（2026-09-24）— 出版元PDF本文確認。定量検証の記述不足／再現未実施。

- [Chat First, Worry Later](2026-chat-first-worry-later.ja.md)（v1、2026-08-21）— 職場でのChatGPT利用とシャドーAIに関する欧州企業従業員224名のアンケート調査。一次PDF本文確認済み。
- [CAMMの実用評価](2026-camm-practical-evaluation.ja.md)（v1、2026-04-14）— 暗号アジリティ成熟度モデル。一次PDF本文確認済み／再現未実施。評価条件・限界を整理。

[サーベイ索引](../README.ja.md) | [リポジトリREADME](../../README.ja.md)

- [エージェントの監査証拠を残すブラックボックス](2026-agentic-evidence-black-box.ja.md) — 設計提案、一次資料の主要部分確認、実証なし。

- [OSSへのAI貢献とガバナンス](2026-oss-machine-contributor-governance.ja.md) — 6組織の方針比較、一次HTML主要部分確認、独立した符号化未実施。

- [Google／Mandiant：LLMJackingによるクラウド資源の盗用](2026-google-llmjacking-cloud-resources.ja.md) — 企業の事例報告、公式検索結果の本文主要部分確認、独立検証未実施。

- [AIエージェントの透明性・説明責任・信頼性](2026-three-pillar-agent-oversight.ja.md) — 概念枠組み、一次資料主要部分確認。
- [量子安全な暗号の構成要素と移行事例](2026-quantum-safe-mechanisms-survey.ja.md) — 一次資料主要部分確認、引用研究の独立検証未実施。
