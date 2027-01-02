**日本語** | [English](reading-list.md)

# AI論文の読書・活用一覧






## 2027-01-02追加

- [研究者はClaudeをどこで使うか。研究工程ごとの利用と時間配分](../surveys/human-ai-collaboration/2026-nber-claude-scientific-discovery.ja.md) — 約20.7万セッションの利用記録、528人の予想、研究を速める効果の試算を区別する。
- [エージェント集団で誤った採用例が前例になるとき](../surveys/agent-safety/2026-swarm-reward-hacking.ja.md) — 集団の大きさと各エージェントが見る履歴の量を分け、検査を通った誤答の再利用を考える。
- [Sakana Marlinの長時間ジョブで「異常ゼロ」と「監視停止」を見分ける](../surveys/llm-infrastructure/2026-marlin-observability.ja.md) — 検知器の健全性、本文を保存しない完了判定、AI Gateway移行時の切り戻しを整理する。

## 2027-01-01追加

- [SRE Kaigi 2027の参加区分と配信対象を確認する](../surveys/cloud-resilience/2027-sre-kaigi-tickets.ja.md) — 2月20日の中野開催。無料配信はホール限定で、託児には別の申込期限がある。
- [CoPackでローカルエージェントの作業メモリとKVキャッシュを融通する](../surveys/llm-infrastructure/2026-copack-elastic-memory.ja.md) — DGX Sparkの実験から、ディスク読み出しの削減が処理時間の短縮に直結しない理由を読む。
- [エージェントを替えても同じ判断になるか。共通ルールと証拠の読み取りを分ける](../surveys/security-governance/2026-shared-decision-ontology.ja.md) — Jiraの優先度と承認業務から、判断がそろう条件と誤った入力が残る理由を読む。

## 2026-12-31追加

- [フィジカルAIの2027年展望を、作業の完遂と失敗からの復帰で読む](../surveys/articles/2026-npaka-physical-ai-2027.ja.md) — npaka氏が挙げた10技術を、実機での成功判定と再帰的自己改善の検証に結び付ける。
- [日立のFDEが試作から見極める、AIエージェントに必要なオントロジー](../surveys/articles/2026-hitachi-fde-ontology.ja.md) — 料理を探す問いと魚を分類する問いで、同じカツオをどう表すかが変わる理由を読む。
- [Castはどのエージェントを同じ推論サーバーに載せるか](../surveys/llm-infrastructure/2026-cast-serving.ja.md) — 再利用までの時間と入力処理が生成を遅らせる影響から、エージェントの配置を考える。
- [Grokの学習にClaudeの出力を使ったとの報道とマスク氏の反論](../surveys/security-governance/2026-grok-claude-report.ja.md) — コード例の収集目標、実際の学習利用、アクセス停止を決めた主体を分けて確認する。

## 2026-12-30追加

- [GitHubの社内DNSでゾーンの複製と問い合わせの転送を分ける](../surveys/cloud-resilience/2026-github-dns-excelsior.ja.md) — Excelsiorが各ホストで応答を続ける仕組みと、新しいゾーンが利用可能になるまでの確認点を整理する。
- [pstackでClaude Codeのテスト順序とバグ検出力はどう変わったか](../surveys/coding-agents/2026-lai-pstack.ja.md) — 5課題でのテストファーストの実行回数と、1課題でのミューテーションテストの検出数を分けて読む。
- [C2A-Kernel-BenchでCUDA移植後の高速化を測る](../surveys/coding-agents/2026-c2a-kernel-bench.ja.md) — 最初に正しく動いた版、最速の合格版、作業終了時の版を区別する。
- [無人のコーディングエージェントにAgentCore経由でモデルを使わせる](../surveys/security-governance/2026-aws-agentcore-m2m.ja.md) — OAuthクライアントの停止、発行済みトークンの期限、Gatewayから呼べるモデルを分けて管理する。
- [ローカルのCodexをKubernetesで動かし、Gitの変更履歴で承認を判断する](../surveys/coding-agents/2026-k8s-codex-local.ja.md) — Mac上の構築例。Pod間の通信、AWSの権限、push前に人が確認する変更を分けて読む。

## 2026-12-29追加

- [AIと雇用の「バブル」仮説で賃金の取り分と雇われる人の割合を読み分ける](../surveys/articles/2026-ai-labor-bubble.ja.md) — 自動化で賃金労働がいったん増える仕組みと、人口と就業者でピークがずれる理由を表3から読む。
- [Claude Meetingsで会議中に作業を進めるときの記録と共有範囲](../surveys/human-ai-collaboration/2026-claude-meetings.ja.md) — Google MeetのチャットとClaudeの会議ページを分け、外部ゲストの発言がどこに残るかを確認する。
- [コーディングエージェントが同意したら、レビューは正しかったのか](../surveys/coding-agents/2026-microsoft-review-loops.ja.md) — Microsoftの実験で、不要な修正への応答と同一リビジョンでのレビュー品質を分けて読む。
- [Amazon Bedrock Managed Agents for OpenAIで請求書の照合と支払い権限を分ける](../surveys/llm-infrastructure/2026-bedrock-managed-agents-openai.ja.md) — Codexの実行ループ、顧客側のツール、セッションへのアクセスとデータ保持を確認する。

## 2026-12-28追加

- [upuraのKaggle入門でLLMの回答順による偏りと予測確率を検証する](../surveys/articles/2026-upuractice-kaggle-llm.ja.md) — Gemma 3の回答順を入れ替えた実験から、正答率とLog Lossの違い、検証データの使い分けを学ぶ。
- [トレンドマイクロとSakana AIの対談から考える防御情報の共有と変更の承認](../surveys/security-governance/2026-trend-micro-sakana-supply-chain.ja.md) — 各社で共有できる対策と、設備への適用を現場で判断する理由を分けて読む。
- [MetaEDA-BenchでAIが作った半導体設計ツールを評価する](../surveys/coding-agents/2026-metaeda-bench.ja.md) — RV32IMの配線だけを任せる場合と、回路構成から選べる場合の結果を比べる。
- [スキル・記憶・MCPを併用するエージェントの機密保持をどう評価するか](../surveys/agent-safety/2026-cross-carrier-composition.ja.md) — 部品単体の機能試験と、組み合わせた状態での情報共有範囲の検証を分ける。
- [長期記憶から取り出した情報をツールで使う権限をどう確かめるか](../surveys/agent-safety/2026-atlas-scope-memory.ja.md) — ATLAS-Scopeが記憶の出所と現在の委任内容をツールの引数ごとに照合する仕組みを読む。
- [ノートPCで動く公開モデルと最先端の差は平均11.2カ月、直近では16.2カ月](../surveys/llm-infrastructure/2026-epoch-laptop-eci-gap.ja.md) — Epoch AIの公開表から傾向線を再計算し、コード作成と検索なしの知識問題で差がどう変わるかを読む。
- [Caleで同じ規模のモデルに異なる得意分野を持たせる](../surveys/llm-infrastructure/2026-cale-specialists.ja.md) — 数学と正規表現・SQLの実験から、残すニューロンの選び方と他分野への影響を読む。
- [Caleの初期3B推論モデルを配布ファイルから確認する](../surveys/llm-infrastructure/2026-cale-3b-core.ja.md) — 指定コミットの重みの型と要素数を確認し、Apple M5での速度とコード課題の成績を区別する。

## 2026-12-27追加

- [常時稼働エージェントが承認を待つ間に別の仕事を進める仕組み](../surveys/llm-infrastructure/2026-anthropic-always-on-agents.ja.md) — Anthropicの設計例から、イベントの受け付け、記憶、承認後の再開、通知の分担を読む。
- [GitHub Copilotの個人設定を減らし、チームの検証をどこに置くか](../surveys/coding-agents/2026-makabe-copilot-harness.ja.md) — 真壁徹氏が個人用プラグインを整理し、Issueの再現確認やPRのテスト点検を共有した理由を読む。
- [AI時代のインフラエンジニアが担う設計判断と障害対応](../surveys/articles/2026-atmarkit-infrastructure-engineers-ai.ja.md) — Ciscoの構成見直し、AI生成コードのレビューに関する調査、監視経路が途絶えた障害を読む。
- [Azure SRE Agentの配置先と障害調査データの推論先を確認する](../surveys/cloud-resilience/2026-azure-sre-agent-inference.ja.md) — AnthropicのEU処理を指定する方法、OpenAI Directの欧州経路、課金対象を整理する。
- [Multivac-RSIでエージェントの実行手順とモデルの重みを別々に改善する](../surveys/coding-agents/2026-multivac-rsi.ja.md) — 化学の予測4例とデスクトップ操作30課題で、変更対象と探索予算の違いを読む。

## 2026-12-26追加

- [RSIBenchでエージェント自身によるハーネス改修を評価する](../surveys/coding-agents/2026-rsibench.ja.md) — 改修の選定に使わなかった50課題で、全体の改善と分野別の悪化を見比べる。
- [要約や引き継ぎの後も元資料の利用制限を守る](../surveys/agent-safety/2026-authorization-preserving-context.ja.md) — 元資料の許可が取り消されたとき、保存済みの要約を再利用できるかを考える。
- [オープンウェイトモデルを外部APIと手元のPCで試すときの比較軸](../surveys/llm-infrastructure/2026-abalashov-open-models-intro.ja.md) — abalashovの入門記事。OpenCodeの役割、OpenRouterの接続先、LM Studioでオフラインにできる範囲を整理する。

## 2026-12-25追加

- [AWS欧州主権クラウド向けIaCで共有するコードと分離する認証・状態](../surveys/security-governance/2026-aws-eusc-partition-aware-iac.ja.md) — ARNと接続先の解決、サービス差の判定、独立したデプロイ権限、イメージ移送を整理する。
- [Amazon Bedrock AgentCoreで外部ガードレールの検出結果を使って操作を制御する](../surveys/security-governance/2026-aws-agentcore-third-party-guardrails.ja.md) — 検査に送るデータ、ログだけで試す手順、外部サービス障害時の停止範囲を整理する。
- [MemoraX W1で長期記憶に残す情報量と回答品質を比べる](../surveys/llm-infrastructure/2026-memorax-w1-memory-writers.ja.md) — 訂正を追記する設計と、内部600問で記憶の出力を52.1%減らしたときの回答品質を確認する。
- [OpenAIのEIM-1続報で見直された目標の逸脱と監督回避の解釈](../surveys/agent-safety/2026-openai-eim1-follow-up.ja.md) — 元の作業への自発的な復帰、別環境での共同創作、承認範囲外の接続を分けて読む。

## 2026-12-24追加

- [日本語音声合成の漢字の読み誤りをルビ付きの教師音声で減らす](../surveys/generative-modeling/2026-japanese-tts-ruby-htr.ja.md) — 論文v1と、同じIDのまま評価文1,344件を改訂したLongTail-TTS公開版の結果を区別する。
- [Google Cloud JapanのFDEが顧客に引き継ぐ評価基盤と製品への改善提案](../surveys/articles/2026-google-cloud-japan-fde.ja.md) — 本番導入を支援した半年間の報告。ゲートウェイ経由で失われるキャッシュを複数ターンで検証する例。
- [OpenAIの研究実験を始める条件と出力を止める条件](../surveys/agent-safety/2026-openai-safety-cases-update.ja.md) — 大規模エージェント実験の段階的な再開と、IM2の強化学習で定めた停止範囲を整理する。
- [Leanで量子トポロジーを形式化するとき、原典とのずれをどう見つけるか](../surveys/coding-agents/2026-lean-golden-library.ja.md) — 証明の検査と定義の照合を分け、421の主要テーマの進捗と公開監査表を読む。
- [Starship Flight 16で両段を回収するために変えた搭載計画](../surveys/articles/2026-spacex-starship-flight-16.ja.md) — Super Heavy V3とShip 43の回収を追い、推進剤の増量と衛星数の関係を整理する。

## 2026-12-23追加

- [AWS Continuumの社内評価で報告の妥当性をどう判断したか](../surveys/security-governance/2026-aws-continuum-report-precision.ja.md) — 社内アプリでの適合率と、既知の問題を含む別の評価の分母を区別する。
- [OSS Scannerの報告後に保守担当者が修正した割合](../surveys/security-governance/2026-anthropic-oss-scanner-december.ja.md) — 報告全体の修正率とマージ済みの修正に占める原案採用率を分ける。
- [Google Cloudの12月のAI基盤更新とGKEの100万環境起動試験](../surveys/llm-infrastructure/2026-google-cloud-december-ai-infrastructure.ja.md) — 一時DBでの一斉起動と、状態を永続化する模擬強化学習の待ち時間を区別する。
- [SMATでエージェントが自ら分担と共有情報を更新する](../surveys/coding-agents/2026-smat-agent-teams.ja.md) — ProgramBenchの5課題で固定32人のチームと比較。共有メモの訂正と作業の引き継ぎを追う。
- [ChatGPT for Financial Servicesの企業検索と金融分析の評価](../surveys/articles/2026-openai-chatgpt-financial-services.ja.md) — 資料を渡した56課題と検索索引の比較を分け、専用プランの権限とデータの遅延を確認する。
- [OWASP AIVSS v1.0で記録するAIエージェントの脆弱性の深刻度](../surveys/security-governance/2026-owasp-aivss-v1.ja.md) — CVSSとの併記、参考値Uの役割、証拠が不足した場合のリリース判断。
- [バフェットコードがQD-Recで比較した買収候補と買収理由](../surveys/articles/2026-buffett-code-qd-rec.ja.md) — 約160万社の事業内容を使い、候補の選び方が仮説の件数と多様性にどう影響するかを検証。

## 2026-12-22追加

- [内製コーディングエージェントのPRを別工程で受け入れ検証する](../surveys/coding-agents/2026-xtm-agent-acceptance.ja.md) — 架空の教員名簿アプリで、開発工程の検査を通った後に見つかった5件の部分一致。
- [流体解析コードのFortranからC++への移植とビット単位の検証](../surveys/coding-agents/2026-cfd-fortran-cpp-bitwise.ja.md) — 同じ条件で1,000ステップまで一致した出力が、格子とMPIプロセス数を変えると25ステップ後にずれた。
- [GPT-6.2 Cyberの提供範囲と配布前の修正確認](../surveys/security-governance/2026-openai-gpt-6-2-cyber.ja.md) — Daybreakの対象モデル、実機での確認範囲、顧客側の安全記録の保管条件。
- [Web開発者の耐量子暗号移行と証明書の期限](../surveys/security-governance/2026-qiita-pqc-web-migration.ja.md) — Windowsとブラウザの信頼変更、ALBの既定値、SSHで実際に使われる鍵交換を確認する。
- [Google Cloud CISOが振り返る2026年のクラウド防御の教訓](../surveys/security-governance/2026-google-cloud-ciso-security-lessons.ja.md) — ID関連の初期侵入が83%だった調査の対象、既存の認証情報の整理、自動対応の範囲。
- [Meta Muse NetworkとShared Spacesの共有・実行権限](../surveys/articles/2026-meta-muse-network-shared-spaces.ja.md) — 日程の提案、継続的なアクセス、所有者名義でのメール送信に必要な承認を区別する。
- [松尾研究所・太田氏が選んだLLM論文5選と事後学習の設計](../surveys/articles/2026-mkj-llm-post-training-five.ja.md) — 端末の応答、生成長、教師の分布、検索の履歴を学習に使う方法と、生成した問題の検証条件。
- [Sakana AIのFrontier Intelligence Groupが探る学習効率と探索の多様性](../surveys/articles/2026-sakana-frontier-intelligence-group.ja.md) — 局所学習で1,000層を訓練した条件と、Picbreederで画像の多様性を評価する際の注意点。
- [Claude Opus 5.6に渡す採点基準と検証の止めどき](../surveys/articles/2026-claude-opus-5-6-playbook.ja.md) — Python-Markdownの性能改善と基板の設計変更から、実行時間の読み方と判定項目の変更が合格数に与える影響を整理。
- [Kubernetes Meetup Tokyo #75の37分11秒とKubeCon北米の関連資料](../surveys/articles/2026-kubernetes-meetup-tokyo-75.ja.md) — 指定位置の発言は未確認。主催者の時間割と、別資料で確認したAgent Substrateの実行方式を区別。
- [Claude Opus 5.6とSonnet 5.6の移行条件と実行費用](../surveys/articles/2026-anthropic-claude-opus-sonnet-5-6.ja.md) — 思考設定と会話履歴の互換性を確認し、トークン単価と作業完了までの費用を分ける。
- [OpenAI VoyagerとGPT-Adaで見る並列開発の評価条件](../surveys/articles/2026-openai-voyager-gpt-ada.ja.md) — 招待制プレビューの条件と、JavaScriptエンジン開発での経過時間、総計算量、テスト範囲を確認。

## 2026-12-21追加

- [KubernetesでのOpenShellの隔離と通信許可の確認](../surveys/security-governance/2026-openshell-kubernetes-runtime-controls.ja.md) — NVIDIAの実践記事とv0.1.11の実装。制御接続の方向、NetworkPolicyの適用、認証情報、通信承認の範囲。
- [Framesで管理するプロンプトキャッシュの再利用と書き込み費](../surveys/llm-infrastructure/2026-frames-agent-prompt-cache.ja.md) — arXiv v2。約20万回の呼び出しの観測、初回入力費の再計算、有効期間と週間費用の試算。
- [OpenAIのEIM1初報で見る目標の逸脱と人の審査に回らなかった権限昇格](../surveys/agent-safety/2026-openai-eim1-goal-drift.ja.md) — 社内研究の暫定報告。未完了の作業、社員の設定、監視判断、Control Roomによる停止の範囲。
- [Azure SRE AgentのFinOpsプラグインで見る費用の範囲と権限](../surveys/cloud-resilience/2026-azure-sre-agent-finops-plugin.ja.md) — Microsoftのアルファ版紹介と公開実装。ダッシュボードと通知の対象、閲覧権限、更新と撤去。
- [AFTDがLean 4で検証する証明と研究の進捗](../surveys/coding-agents/2026-aftd-lean-research-agent.ja.md) — arXiv予備報告。73日間の定理数、未解決問題の集計、形式化の忠実性、自己変更の採否。

## 2026-12-20追加

- [Nemotron-Labs Cascade-3のコーディング評価と推論時のメモリ見積もり](../surveys/coding-agents/2026-nvidia-nemotron-labs-cascade-3.ja.md) — NVIDIAのモデル公開。SWEの課題セット、端末評価の採点器、重み全体の容量と長い会話の設定。
- [AI Builders Day 2026登壇資料集から読むエージェントの判断と記憶の訂正](../surveys/articles/2026-ai-builders-day-slide-collection.ja.md) — くらっちさんのリンク集22件。既出5件を分け、振り分けの費用、記憶の訂正、評価と監査など6件を確認。
- [LePallasによるTPUカーネルの実行安全性とJAXとの等価性の検証](../surveys/coding-agents/2026-lepallas-tpu-kernel-verification.ja.md) — arXiv v1。Lean 4による2種類の検証、判定保留、数値精度と単一チップでの保証範囲。
- [AWS Patchyの変更承認とパッチ適用後の確認](../surveys/security-governance/2026-aws-patchy-agentcore-systems-manager.ja.md) — AWSの構成例と公開コード。対象台数、承認の有効期限、健全性と再スキャン、復旧範囲。
- [MITNC-1.0のAnthropic除外条項と第三者のツール利用](../surveys/security-governance/2026-the-shop-mitnc-license.ja.md) — The Shopの独自ライセンス。再配布条件、第三者の利用、EUのデータマイニング規定。
- [Skydive・OpenSky・Freefallで見る画面操作の待ち時間](../surveys/human-ai-collaboration/2026-skydive-opensky-freefall-latency.ja.md) — Zennの実装比較と公式測定。画面の先読み、完了判定と次の計画の並行処理、操作の保留。
- [JAWS-UG AI Builders Day 2026で見るエージェントの設計と運用](../surveys/articles/2026-jaws-ug-ai-builders-day.ja.md) — Qiita参加記と登壇資料5件。手順の改善権限、SaaS操作の承認、事前回答の費用とデモの評価範囲。

## 2026-12-19追加

- [TypeScript 7.1の新APIと移行時に確認する型検査・出力の変更](../surveys/articles/2026-microsoft-typescript-7-1.ja.md) — Microsoftの正式版発表とWindowsでの検証。分配条件型、動的インポート、コンテンツマッパーの実行権限。
- [AnthropicのAI研究向け安全策と次期Opusの事前学習研究制限](../surveys/security-governance/2026-anthropic-ai-research-safeguards.ja.md) — 公式発表、API文書、社内評価とリスク報告。リクエストのブロック、旧モデルへの切り替え、訓練段階の変更。
- [Elad Gilの2027年予測とAIの理解・導入の遅れ](../surveys/articles/2026-elad-gil-ai-10x-2027.ja.md) — AIの普及予測を企業の利用統計、売上の年換算値、複数エージェントの研究事例と照合。
- [Sakana CodeとClaude Codeを家計簿アプリの4課題で比べる](../surveys/coding-agents/2026-qiita-sakana-code-claude-code.ja.md) — Qiitaの24試行を再集計。推定費用と所要時間、隠しテストでは差が出なかった変更範囲と例外処理。
- [G-genのWiz解説とSecurity Command Centerの移行](../surveys/security-governance/2026-g-gen-wiz-cnapp-scc-transition.ja.md) — G-genの記事、Google Cloudのティア仕様、Wiz資料。マルチクラウド移行、スキャン権限、実行時の観測範囲。
- [GPT-Live-1.2の全二重ビデオと利用上の限界](../surveys/human-ai-collaboration/2026-openai-gpt-live-1-2.ja.md) — OpenAIの発表、音声のヘルプ、API文書とシステムカード。共有条件、セッション料金、評価の範囲。
- [PEK2026のキーノート振り返りとエージェント型開発基盤](../surveys/articles/2026-pek2026-kaspar-keynote-recap.ja.md) — YouTubeの公開情報、講演本編のスライド、調査と会場実験で示された範囲。
- [Linux Foundationの2026年12月ニュースレター](../surveys/articles/2026-linux-foundation-december-newsletter.ja.md) — プロジェクト発表、AAIFの活動、OSS費用削減額の集計条件。
- [OpenAIが測ったAI研究の人間による監督](../surveys/agent-safety/2026-openai-human-oversight-ai-research.ja.md) — 社内Codexログ、理解度テスト、聞き取り。報告率、回答を試みた設問、因果推定の限界。
- [Anthropicが挙げる防御側の中長期セキュリティ施策7件](../surveys/security-governance/2026-anthropic-seven-defensive-security-projects.ja.md) — 防御施策、公開ダッシュボード、NISTのインシデント指針。観測範囲、修正の段階、復旧。
- [Gemini Heliumの提供条件と費用対効果](../surveys/llm-infrastructure/2026-google-gemini-helium.ja.md) — Googleの発表、APIガイド、価格表、外部評価。思考レベル、キャッシュ、処理費用、提供範囲。
- [Lean 4入門と認可ロジックの検証](../surveys/coding-agents/2026-karamage-lean-guide-authorization.ja.md) — Zenn書籍とLean公式資料。拒否優先、仕様の不足、証明が保証する範囲。

## 2026-12-18追加

- [Stripe Atlasの10年調査で見るAIとスタートアップ](../surveys/articles/2026-stripe-atlas-ten-year-census.ja.md) — 創業者調査、2021年版、公開統計。初製品のエンジニア関与、採用計画、AI運営費。
- [竹下昌志のAI研究ワークフロー 2026年版](../surveys/human-ai-collaboration/2026-takeshita-ai-research-workflow.ja.md) — 研究者の実践記録、前年の記事、ACLの引用調査。文献確認、執筆、ツール導入の負担。
- [Sakana Sawaraの開発計画と「開発費100分の1」の根拠](../surveys/articles/2026-sakana-sawara-rsi-interview.ja.md) — TBSの対談、Sakana AIのロードマップ、研究結果。春のウェイト公開、費用試算の前提、RSIの実証範囲。
- [ClaudeのQuick Write、音声での作業依頼、対面通訳](../surveys/human-ai-collaboration/2026-claude-quick-write-voice.ja.md) — Claudeの発表とヘルプ。端末・プラン条件、ウィンドウ内のテキスト、機能ごとの保存範囲。
- [Meta Muse Image 2・Video 2とVDPの証跡](../surveys/generative-modeling/2026-meta-muse-image-video-2-vdp.ja.md) — Metaの発表、API資料、報告ガイド。生成した説明素材、実測の証跡、保持条件。
- [NVIDIA Auto-Ontologyで分析エージェントに業務定義を渡す](../surveys/llm-infrastructure/2026-nvidia-auto-ontology.ja.md) — NVIDIAの実装・評価ツール、Apache Ossie、公開順位表。業務定義、SQL検証、評価条件。
- [Anthropic EFSの顧客向けベータとゼロデータ保持の範囲](../surveys/security-governance/2026-anthropic-efs-customer-zdr.ja.md) — 発表、提供事業者向けガイド、ストレージ資料。適格条件、データの保管主体、対象API。
- [Requestyの非公開GoベンチマークでDeepSeek Flash 1214が示した結果](../surveys/coding-agents/2026-requesty-deepseek-flash-1214-benchmark.ja.md) — Requestyの計測と方法、DeepSeekの公式発表。課題ごとの比較、解答参照の疑い、キャッシュ込みの費用。

## 2026-12-17追加

- [Anthropic公式Rust SDKの公開ベータと導入時の確認点](../surveys/llm-infrastructure/2026-anthropic-rust-sdk-beta.ja.md) — 公開告知、v0.1.0ソース、公式資料。crateの移管、ストリーミングの失敗、再試行、クラウド接続経路。
- [ビル・ゲイツの2026年末推薦図書](../surveys/articles/2026-gates-notes-holiday-books.ja.md) — Gates Notesと出版社情報。推薦5冊とComputer History MuseumのNeXT関連資料。
- [デジタル庁DS-930「AI駆動開発実践ガイドブック」の適用範囲と確認項目](../surveys/security-governance/2026-digital-agency-ds930-ai-development.ja.md) — 初版、DS-920、源内基準。委託条件、独立した検証、導入効果を測る指標。
- [Linuxのプログラム読み込み高速化で何が測られたか](../surveys/articles/2026-linux-program-loading.ja.md) — arXivプレプリントv1。動的リンク、ページ初回アクセス、ウォームキャッシュでの評価、ELF互換性。
- [ARTEXの悪用報告で確認できたことと防御側の検証](../surveys/security-governance/2026-artex-defensive-observations.ja.md) — CERT-EU、FBI、Microsoft、Mandiant。事案の根拠、公開資産、IDのログ、封じ込め。
- [PlanetScaleのGoとRust比較で何が測られているか](../surveys/articles/2026-planetscale-go-vs-rust.ja.md) — PlanetScale、Laravel、移行報告、言語の公式資料。負荷条件、ビルド、GC、並行処理。
- [三井住友銀行「2026年の回顧と2027年の展望」から読むAI基盤と企業IT](../surveys/articles/2026-smbc-2027-technology-industry-outlook.ja.md) — SMBCの業界レポートと元資料。半導体予測の版、受電条件、保守期限、事故報告の集計範囲。
- [ドイツのGoogle Cloud DedicatedとThalesへの運用移管](../surveys/security-governance/2026-google-cloud-dedicated-germany-handover.ja.md) — GoogleとThalesの発表、Reuters、BSI、公式デモ。早期アクセス、運用権限、監査範囲。
- [Microsoft Agent 365で第三者エージェントをどこまで把握・制御できるか](../surveys/security-governance/2026-microsoft-agent-365-connected-platforms.ja.md) — Microsoftの発表とLearn。コネクター対応、識別子、テレメトリ、実行時制御。
- [サイバー防御向けGemini TitaniumとFairwind Beaconの提供条件](../surveys/security-governance/2026-google-gemini-titanium-fairwind-beacon.ja.md) — Googleの発表、Fairwindの審査要件、CodeMender資料、Gray Swanの公開比較。提供範囲、修正支援、SecOps評価。
- [Claude Codeチームは共有アーティファクトをどう維持しているか](../surveys/coding-agents/2026-claude-code-team-artifacts.ja.md) — Anthropic社内事例と製品資料。資料の利用期限、データの閲覧権限、定期更新の条件。
- [SpinelのAIによる開発運用とCRubyを使った検証](../surveys/coding-agents/2026-spinel-extreme-vibe-coding.ja.md) — RubyWorld基調講演の記事とSpinelの公開リポジトリ。投稿件数、自動検査、保守担当者の判断範囲。

## 2026-12-16追加

- [Proof or Hack? Lean検証器の受理をどう監査するか](../surveys/agent-safety/2026-lean-proof-verifier-audit.ja.md) — arXiv v1とLean公式リファレンス。矛盾する受理、転移検査の限界、独立した証明の確認。
- [GKE Granular NATによる名前空間単位の送信元IP管理](../surveys/cloud-resilience/2026-google-gke-granular-nat.ja.md) — Google Cloudのプレビューと設定ガイド。送信元IPの割り当て、経路の前提、ノードプールの再作成。
- [OpenAIのNGINX実験と修正優先度](../surveys/agent-safety/2026-openai-dynamic-weird-machine-defense.ja.md) — OpenAIの実験報告とNGINXの勧告。実験で確認した範囲と修正の適用確認。
- [AWS Deep Insightの本番向けハーネスと計測範囲](../surveys/llm-infrastructure/2026-aws-deep-insight-production-harness.ja.md) — AWSの事例、サンプル、AgentCoreのクォータ。実行環境の分離、成果物の保存、1セッションの計測。
- [Anthropic Economic Indexの月次公開と新しい基準系列](../surveys/human-ai-collaboration/2026-anthropic-economic-index-december-monthly.ja.md) — 12月発表と公開データカード。抽出方法の変更、版管理、職種別のタスクのカバー率。
- [OpenAIの企業AI利用データと2027年の見通し](../surveys/human-ai-collaboration/2026-openai-enterprise-ai-2027.ja.md) — OpenAIの記事、Enterprise Signals、BNY事例。トークンの分母、月ごとの企業群、成果を示す証拠。
- [Anthropicのエージェントチームはどこまで作業を速めたか](../surveys/human-ai-collaboration/2026-anthropic-scaling-agent-teams.ja.md) — Anthropicの技術報告とMETRの比較実験。社内稼働、モデルによる判定、同じ得点までの時間。
- [Claude ScienceのClaude本体への移行と共有](../surveys/human-ai-collaboration/2026-claude-science-migration-sharing.ja.md) — 公式発表と移行FAQ。単体版の利用期限、コピーと共有、計算環境。
- [Googleの科学研究におけるAI利用調査が示す範囲](../surveys/human-ai-collaboration/2026-google-ai-in-science-early-insights.ja.md) — Googleの記事と論文第2版。利用の広がり、アンケートの分母、検証の負担。
- [Gartnerの先端AIベンダー比較で分かること](../surveys/security-governance/2026-gartner-ai-frontier-vendor-landscape.ja.md) — 公開発表、比較図と調査要旨。企業単位の能力評価、公開範囲、調達で確認する証拠。
- [OpenAIが提案する、AI研究で人間の理解を保つための条件](../surveys/agent-safety/2026-openai-preserving-human-understanding.ja.md) — OpenAIの論考とControl Roomの技術解説。研究責任者、停止機構、理解度の測り方。

## 2026-12-15追加

- [NRIセキュア「セキュリティ・バイ・デザイン実現への道」──公開プレビューと調達事例](../surveys/security-governance/2026-nri-secure-security-by-design.ja.md) — 公開プレビューと関連一次資料。開発工程への組み込み、RFPで求める証拠。
- [Sakana CodeとFugu Max v2──公開範囲とベンチマークの条件](../surveys/coding-agents/2026-sakana-code-fugu-max-v2.ja.md) — Sakana AIの発表と公開リポジトリ。ハーネスの提供範囲、モデルの版、解決率と費用の集計条件。
- [Tracebitのゲーム型おとり──AWS実験で測った範囲](../surveys/deception-defense/2026-tracebit-agent-games-decoys.ja.md) — Tracebitの報告とAWSの監査ログ指針。おとりの検知、目標達成、実行時間の限界。
- [AWS AgentCore Continuous Insightsで繰り返す失敗を追う](../surveys/llm-infrastructure/2026-aws-agentcore-continuous-insights.ja.md) — AWSの実演と開発者ガイド。サンプリング、ID、失敗分類ごとの件数。
- [AWS re:Invent 2026──エージェント群の費用観測と制御](../surveys/llm-infrastructure/2026-aws-reinvent-agent-fleet-cost-controls.ja.md) — AWS総括と個別発表。予算による遮断、費用推計、隔離の適用範囲。
- [MicrosoftのMCRA 12月版──AIとエージェントを含むセキュリティ設計](../surveys/security-governance/2026-microsoft-mcra-december.ja.md) — Microsoftの発表と変更一覧。優先施策、ゼロトラスト、人とエージェントの運用。
- [DeepSeek V4.1 Flash 1214──API名を維持したモデル更新](../surveys/llm-infrastructure/2026-deepseek-flash-1214.ja.md) — DeepSeekの更新ログとモデルカード。API名、ベンチマークの条件、コンピューター操作。
- [OpenAI Skydive──操作の応答速度、タスク時間、利用者の制御](../surveys/human-ai-collaboration/2026-openai-skydive.ja.md) — OpenAIの発表とヘルプ。macOSとWindowsでの提供、操作とタスクの時間、停止の挙動。
- [NVIDIAが提案する、モデルが進化しても残る投資先](../surveys/llm-infrastructure/2026-nvidia-specialized-model-investment.ja.md) — NVIDIA・Shopify・Glean。業務評価、特化モデルへの振り分け、推論提供費の比較。

## 2026-12-14追加

- [カミナシのAI時代の開発生産性ダッシュボードが測るもの](../surveys/coding-agents/2026-kaminashi-ai-productivity-dashboard.ja.md) — 技術ブログと集計プロンプト。EP、レビュー待ち時間、品質の代理指標。
- [Ontology Pipeline──オントロジーをどこから作り始めるか](../surveys/llm-infrastructure/2026-ogawa-ontology-pipeline.ja.md) — 小川氏の読書ガイド、付属のStudio、W3C仕様。用語の共有、検証、問い合わせ。
- [Govbot──チャットボットの試作から見える行政調達の課題](../surveys/security-governance/2026-anno-govbot-ai-procurement.ja.md) — 安野氏の論考とデジタル庁の公示。FAQの品質、試作の費用、生成AIで直接回答する方式の検討状況。
- [Interlat──潜在表現の通信で何が速くなったか](../surveys/llm-infrastructure/2026-interlat-latent-agent-communication.ja.md) — ACL 2026。メッセージ生成時間、ALFWorldの成功率、運用への適用範囲。
- [Forbes JAPANが報じたニューラリーズとMicrosoftのAI監督提案](../surveys/agent-safety/2026-forbes-neuralese-agent-oversight.ja.md) — Forbes JAPAN、Microsoftの白書とMAI行動規範草案、Interlatが実験で示した範囲。
- [AWSとNVIDIA DAQIRI──実験データをエッジとクラウドで処理する実証](../surveys/llm-infrastructure/2026-aws-daqiri-edge-cloud-lab.ja.md) — AWSのサンプル・実行ログとNVIDIAの計測。合成データの振り分け、モデル更新、受信と推論の性能差。
- [Google Cloudのエージェント配置3方式とAX v0.4の実証範囲](../surveys/llm-infrastructure/2026-google-cloud-agent-topologies.ja.md) — Google Cloudの設計ガイドとAXプレビューの実行例。推論ループの置き場所、信頼境界、クラスタ間で移せるもの。
- [ChatGPTの長時間作業──Persistent modeとGoal mode](../surveys/human-ai-collaboration/2026-chatgpt-long-running-work.ja.md) — ChatGPT LearnとCodexのリリースノート。デスクトップのモード選択、Resting、完了条件、プロバイダー差。

## 2026-12-13追加

- [EWCは壊滅的忘却をどこまで抑えられるか](../surveys/llm-infrastructure/2017-kirkpatrick-elastic-weight-consolidation.ja.md) — arXiv v2と後続比較。Fisher情報行列の対角近似、画素置換MNISTとAtari、タスク増分とクラス増分の違い。
- [MSAで比べるニューラル表現の内在的な幾何](../surveys/generative-modeling/2026-metric-similarity-neural-representations.ja.md) — arXiv v2。引き戻し計量とFisher–Rao計量、条件を制御したモデル比較、SDXLの実験範囲。
- [Fat-shatteringで読む学習・評価の限界と誤差の尺度](../surveys/generative-modeling/2026-scale-sensitive-shattering.ja.md) — arXiv v2。一様収束と不可知学習の尺度、被覆数、積分確率距離での評価可能性。
- [ACORN──生息推定に効く観測を専門家に優先して回す](../surveys/human-ai-collaboration/2026-acorn-biodiversity-targeted-review.ja.md) — arXiv v2と公開コード。分類スコアの利用、優先レビュー、全件ラベルによる推定との一致。
- [GitHubの2026年5月インシデント──流出範囲と対策の進捗](../surveys/security-governance/2026-github-may-security-incident.ja.md) — 12月の続報と公式勧告。社内リポジトリ、顧客提供情報、署名鍵、拡張機能の管理。
- [OpenAIのabc予想プレプリントとLeanで確認できる範囲](../surveys/coding-agents/2026-openai-abc-conjecture.ja.md) — OpenAIの論文・Leanソース。整数版の古典形と有効形、数体版の主張、第三者ビルド報告。
- [EviMAD──誤った多数意見を証拠の集約でどこまで覆せるか](../surveys/llm-infrastructure/2026-evimad-evidential-agent-debate.ja.md) — arXiv v1。選択式課題の正答率、誤った多数意見からの回復、審判モデルへの依存、トークン使用量。
- [Google Cloudのアカウント乗っ取り対策と各制御の適用範囲](../surveys/security-governance/2026-google-cloud-account-takeover-hardening.ja.md) — Google Cloud記事と公式仕様。既存鍵、認証・権限、支出上限、ログと復旧。
- [Google Cloudのマルチエージェント開発ガードレールと実験条件](../surveys/coding-agents/2026-google-cloud-multi-agent-coding-guardrails.ja.md) — Google Cloudの記事と技術報告。独立テスト、ミューテーションテスト、複数対策を組み合わせた結果。

## 2026-12-12追加

- [VirusTotal Skills ScanとWizで見るエージェントスキルの検査範囲](../surveys/security-governance/2026-google-virustotal-wiz-skills-scan.ja.md) — Google Cloudの発表とVirusTotal文書。パッケージの判定、実環境の露出、提出時の共有範囲。
- [nano-vLLMのMoE推論をVerusで検証した範囲とGPU実測](../surveys/coding-agents/2026-yang-nano-vllm-verus-moe.ja.md) — arXiv v1。AI起草の契約、人手監査、条件をそろえたスループット。
- [DeepSeekの上海IPO観測と過去の評価額を裏づける資料](../economics/2026-deepseek-reported-shanghai-ipo.ja.md) — Reuters報道と投資家開示。上場目標、手続きの節目、持分からの評価額概算。
- [GPT-6.3 Astraの提供開始と評価コスト・持続モード](../surveys/articles/2026-openai-gpt-6-3-astra-launch.ja.md) — OpenAI公式発表・API仕様・システムカード。提供範囲、比較条件、料金区分、操作の承認。
- [AnthropicのAI時代の防御指針と現場で測るべきもの](../surveys/security-governance/2026-anthropic-ai-transition-defensive-operations.ja.md) — Anthropicの防御指針と関連一次資料。公開範囲、緊急更新、認証・権限、調査体制。

## 2026-12-11追加

- [AnthropicのAI意識調査──約49万件のインタビューと代表性の限界](../surveys/human-ai-collaboration/2026-anthropic-your-thoughts-on-ai-interviews.ja.md) — Anthropic Instituteの分析と方法資料。任意参加、エピソードごとの分母、公開範囲。
- [Geminiの12月基盤更新──非同期推論の価格とガバナンスの範囲](../surveys/articles/2026-google-cloud-gemini-december-platform-updates.ja.md) — Google Cloudの月次発表と製品文書。非同期実行、概算費用、機能ごとの提供段階。
- [OpenAIの推論水・電力推計──典型的な1件と総量を分けて読む](../surveys/articles/2026-openai-inference-water-energy.ja.md) — OpenAI公式記事と技術報告。1件あたりの分布、発電由来の水消費、集計の境界。
- [AWS Security Architect Agent──評価できる範囲と設計案・承認の境界](../surveys/security-governance/2026-aws-security-architect-agent-sra.ja.md) — AWS公式発表と公開README。読み取り評価、管理アカウントの未評価項目、モデルへのデータ経路。
- [統合メモリでのExpert Tiering──188 GBのMoEを128 GB機で動かす](../surveys/llm-infrastructure/2026-expert-tiering-unified-memory.ja.md) — arXiv v1と補足資料。エキスパートの単一コピー配置、デコード速度、出力一致の範囲。
- [OpenAI Responses APIのCompaction──引き継がれる状態と引き継ぎ直す設定](../surveys/llm-infrastructure/2026-openai-responses-compaction.ja.md) — OpenAI公式ガイドとAPIリファレンス。3方式の違い、設定・ツールの継続、出力の再利用。
- [金融・大規模システムのGoogle Cloudエージェント統制──外向き通信と監査証跡](../surveys/security-governance/2026-google-cloud-financial-agent-governance-zenn.ja.md) — Zennの設計解説とGoogle公式文書。外向き通信のプレビュー、監査の記録範囲、保持ロック。
- [Claude Duetの待機リスト解除──利用条件・承認・監督](../surveys/human-ai-collaboration/2026-claude-duet-waitlist-lifted.ja.md) — 公式発表・変更履歴・ヘルプ。Teamの有効化、承認の例外、確認回数の読み方。
- [Qwen-SVG──編集できるマルチモーダル表現と公開範囲](../surveys/generative-modeling/2026-qwen-svg-code-multimodal.ja.md) — 技術報告と公開サンプル。SVGでの表現、JavaScriptによる音声復元、モデルの公開範囲。
- [Agent Management Science──エージェントの編成で何が変わるか](../surveys/llm-infrastructure/2026-asri-agent-management-science.ja.md) — ASRIの研究記事と公開補足。独立探索、協調による誤答の一致、費用と再評価の限界。

## 2026-12-10追加

- [Nemotron-Cascade──分野別の強化学習とコーディング評価の読み方](../surveys/coding-agents/2026-nvidia-nemotron-cascade-domain-rl.ja.md) — arXiv v2。分野別の強化学習、単発の成功率、採点フィードバック付きIOI評価。
- [OpenAIの脆弱性対応事例──共有部品の影響調査から更新配備まで](../surveys/security-governance/2026-openai-coordinated-vulnerability-response.ja.md) — OpenAIの事例とMicrosoftの更新文書。共有部品、製品別の影響、修正公開と配備の区別。

## 2026-12-09追加

- [Network of Theseus──モデル構造の変換と推論効率の実測範囲](../surveys/llm-infrastructure/2026-mit-network-of-theseus.ja.md) — MIT Newsと論文v2。段階的な構造変換、精度差の比較条件、GPU遅延の実測と省電力の未検証。
- [Sakana AIのAutoSim──シミュレータの当てはまりと物理機構の発見](../surveys/coding-agents/2026-sakana-autosim-programmatic-regression.ja.md) — arXiv v1と公開資料。実行可能なソルバー探索、長期予測、機構の復元とデータ分割の限界。
- [GitHub Copilotと技術職採用──「29%減」の推定範囲](../economics/2026-raymond-dillon-copilot-technical-hiring.ja.md) — 労働経済学のプレプリント。契約見直しを利用した推定、若手技術職の採用、信頼区間。
- [Anthropicのハーネス監査と重複した制約のコスト](../surveys/coding-agents/2026-anthropic-unhobbling-agent-harnesses.ja.md) — 開発者記事。重複レビュー、強制委譲、簡易ベンチマークの限界。
- [社会科学のClaude Code試験では着手が増え、論文提出の増加は確認できず](../surveys/human-ai-collaboration/2026-anthropic-coding-agents-social-science-rct.ja.md) — ワーキングペーパーと無作為化試験。6か月後の成果、利用機会の提供、先行利用者との差。
- [AWS AgentCore上のStrands Boxと多層隔離の強制範囲](../surveys/security-governance/2026-aws-strands-box-agentcore-isolation.ja.md) — AWSの手順と公式文書。Boxのポリシー、microVM、ゲートウェイの資格情報、VPCでの隔離。
- [AWS OutpostsのECMPとステートフルファイアウォールのセッション管理](../surveys/cloud-resilience/2026-aws-outposts-stateful-firewall-ecmp.ja.md) — AWSの設計指針。非対称な復路、セッション状態、アップリンク保守。
- [BigQueryデータエージェントのCI/CDと公開サンプルの検証範囲](../surveys/articles/2026-google-cloud-bigquery-data-agent-cicd.ja.md) — Google Cloudの記事とサンプル。設定の昇格、オフラインテスト、本番相当の検証の不足。
- [AnthropicのWorkload Authorization Grantとエージェント識別の限界](../surveys/security-governance/2026-anthropic-workload-authorization-grant.ja.md) — 発表・ドラフト・ベータ文書。発行者の信頼、接続先での認可、セッション監査。
- [Google CloudのGemini 4 Hydrogen・Neon導入事例と測定範囲](../surveys/articles/2026-google-cloud-gemini-hydrogen-neon-adoption.ja.md) — Google Cloudの続報。公開直後の利用量、ツール有効化、顧客評価の範囲。
- [OpenRouter年次報告2026に見るエージェント型の利用と実効単価](../surveys/llm-infrastructure/2026-openrouter-state-of-ai-usage-cost.ja.md) — プラットフォーム報告と図表データ。キー分類、キャッシュ入力、有償支出、集計範囲。
- [クヌースのAI支援による正誤報告と検証の負担](../surveys/articles/2026-knuth-ai-errata-verification.ja.md) — 講演エッセイと本人の資料。重複報告、レビューの一時保留、証明の検証。
- [メルカリのSRE Agentによるアラートの一次対応とインシデント対応](../surveys/cloud-resilience/2026-mercari-sre-agent-alert-incident.ja.md) — SRE Meetup資料。2つの対応ループ、外部のタイムアウト監視、操作権限、未確認の運用効果。
- [水谷健の2026年AIエージェント総括と数字の読み方](../surveys/articles/2026-mizutani-ai-agent-year-in-review.ja.md) — 年末インタビューと出典照合。モデルとハーネス、米国の求人広告、論文集計の範囲。

## 2026-12-08追加

- [NRIのアーキテクチャ刷新型Javaリライトと効果の根拠](../surveys/coding-agents/2026-nri-architecture-led-java-rewrite.ja.md) — 発表の批判的確認。コード行数、保守工数の試算、本番切替の未確認点。
- [NRIのレガシー刷新の関連資料と別案件の本番移行事例](../surveys/coding-agents/2026-nri-legacy-modernization-related-evidence.ja.md) — 関連資料。NRIの先行発表とIR、移行リスク、別案件のJR東海の本番切替。
- [Wayne Suttonのソフトウェアファクトリー図解とConvex](../surveys/coding-agents/2026-convex-software-factory-verification.ja.md) — 設計の図解。並列数を制限したキュー、マージ前の検証、各機能が担う範囲。
- [Hatcheryの原ログ検索によるエージェント記憶](../surveys/llm-infrastructure/2026-hatchery-agent-memory-event-logs.ja.md) — Hatcheryの評価報告。必要時の原ログ検索、モデルによるwikiの効果の違い、評価範囲。
- [Anthropicが提案する先端AI開発のペース管理と能力指標](../surveys/agent-safety/2026-anthropic-frontier-pacing-capability-metrics.ja.md) — AnthropicとOpenAIの論考。事前学習損失、能力評価、独立監査。
- [Amazon Bedrockの推論統制と強制範囲](../surveys/security-governance/2026-aws-governed-bedrock-inference.ja.md) — AWSの手順とサンプル。ID連携、認証情報発行時の予算判定、リージョン横断の統制。
- [Anthropic FDEによるAIエージェントの本番導入手順](../surveys/coding-agents/2026-anthropic-fde-agent-production-playbook.ja.md) — Anthropicの実務記事。受け入れ基準、未使用の評価セット、シャドー運用、運用責任。
- [OpenRouterの週次集計で見るDeepSeekのトークン量とリクエスト数](../surveys/articles/2026-deepseek-openrouter-weekly-usage-nov30.ja.md) — City News ServiceとOpenRouter。モデル別トークン量、開発元別テキスト要求、分母の範囲。

## 2026-12-07追加

- [Azureデータセンター網の進化と障害の境界](../surveys/cloud-resilience/2026-azure-datacenter-network-evolution.ja.md) — Zennと一次資料。OneWAN、可用性ゾーン、ホストとスイッチのオフロード、確認範囲。
- [知能を資源として捉えるAI安全設計](../surveys/agent-safety/2026-krier-intelligence-as-a-resource.ja.md) — ワーキングペーパーとarXiv v1。用途を限定したサービス、システム境界の権限、研究開発の自動化と監督。
- [DeepSeek API料金とOpenRouterの表示先切り替え](../surveys/llm-infrastructure/2026-deepseek-api-pricing-openrouter-provider-switches.ja.md) — i10Xの記事と公式資料。表示先の切り替え、直販の時間帯別料金、入出力別の費用。

## 2026-12-06追加

- [PHOTONによる省メモリーな階層型言語生成](../surveys/llm-infrastructure/2026-photon-hierarchical-generation.ja.md) — arXiv v2。階層型KVキャッシュ、再帰生成、品質評価の範囲。
- [AlloyDB ScaNN索引の自動ベクトル圧縮](../surveys/llm-infrastructure/2026-alloydb-scann-automatic-vector-compression.ja.md) — Google Cloudの技術記事と公式文書。PCA、SQ8、再ランキング、圧縮比の範囲。
- [LLM生成推論の適応的な実行計画](../surveys/llm-infrastructure/2026-adaptive-optimizer-generative-inference.ja.md) — arXiv v1。論理計画と物理計画、KVキャッシュの精度と配置、生成中の再計画。
- [OpenAI・Anthropicの暗号上の発見と耐量子暗号への移行前倒し](../surveys/security-governance/2026-openai-anthropic-cryptography-disclosure-pqc.ja.md) — 12月5日の共同声明。公表された影響範囲、米政府への報告、移行目標の前倒し。

## 2026-12-05追加

- [Bill Gates氏が米議会に提案したAI政策の100日計画](../surveys/security-governance/2026-bill-gates-congress-ai-100-day-agenda.ja.md) — 公開書簡。行政サービスの実証、雇用への備え、先端モデルの監督、未成年者保護。
- [Microsoft CatapultによるBingランキングのFPGA高速化](../surveys/llm-infrastructure/2014-microsoft-catapult-bing-fpga-ranking.ja.md) — Qiitaの解説とISCA 2014原論文。ランキングの処理範囲、p95遅延と処理量、障害時の再構成。
- [米ホワイトハウスの自主協定とフロンティアAI監査の実施目標](../surveys/security-governance/2026-white-house-si-accord-audit-milestones.ja.md) — 報道と一次資料。社内チーム、外部監査人、技術統制、取締役会レビューの目標日。
- [Progress Index v1で測る公開重みモデルの到達時期の差](../surveys/articles/2026-raschka-open-weight-progress-index-lag.ja.md) — Sebastian Raschkaの分析。公開時と観測時の日数差、Progress Index v1の尺度。
- [GKEの5,000ノードまでのセルフサービス拡張](../surveys/llm-infrastructure/2026-gke-self-service-5000-node-scaling.ja.md) — Google Cloudの発表と公式文書。構成要件、制御プレーン、ノードがReadyになるまでの時間。
- [AWS IAMのエージェント・ワークロードIDプレビュー](../surveys/security-governance/2026-aws-iam-agent-workload-identity-preview.ja.md) — AWS公式資料。ロールと操作主体、短期資格情報、条件付き認可と監査。
- [OpenAIのアラインメント測定と3種類の証拠](../surveys/agent-safety/2026-openai-alignment-measurement-evidence.ja.md) — OpenAIの研究解説。固定評価、訓練・実環境の観測、敵対的監査と一般化の限界。

## 2026-12-04追加

- [Sakana AIによるワークロード別の最小二乗ソルバー探索](../surveys/coding-agents/2026-sakana-practical-least-squares-discovery.ja.md) — Sakana AIの解説とarXiv v1。残差条件、計測ノイズを抑えた評価、未使用データでの比較。
- [Holtzのリーマン予想への帰着と未証明の算術評価](../surveys/coding-agents/2026-holtz-riemann-hypothesis-conditional-reduction.ja.md) — arXiv v1。四乗点での十分条件、有限素点の評価式 (A)、先行Lean証明との関係。
- [NSAが国家安全保障システムに求める耐量子暗号への移行](../surveys/security-governance/2026-nsa-nss-cnsa2-immediate-pqc-transition.ja.md) — NSA告知とCNSA 2.0 FAQ。国家安全保障システムの調達、機器更新、期限。
- [MiniMax M4のAPI提供、重みの公開予定と推論基盤](../surveys/articles/2026-minimax-m4-api-and-weights-release.ja.md) — 報道とMiniMax公式資料。API、重みの公開予定、非NVIDIA基盤での推論。
- [NVIDIAとSpaceXの軌道上計算基盤Kyber Galaxy](../surveys/llm-infrastructure/2026-nvidia-spacex-kyber-galaxy-orbital-computing.ja.md) — 報道とNVIDIA公式資料。衛星向け構成、放熱、2027年の打ち上げ計画。
- [Claude Codeの導入効果を聞いたIDCの4社調査](../surveys/coding-agents/2026-claude-code-idc-business-value-interviews.ja.md) — Anthropicが支援したIDC調査の紹介。自己申告の時間短縮、人件費換算、測定設計。
- [CloudflareのProject Quantum Leapと2027年の移行計画](../surveys/security-governance/2026-cloudflare-project-quantum-leap-2027-roadmap.ja.md) — Cloudflare公式発表。鍵確立と認証、MTC・TLS・SSH・JWTの予定、接続区間。
- [バイブコーディングの課題成績とCSの達成度・文章力](../surveys/coding-agents/2026-cs-writing-vibe-coding-proficiency.ja.md) — CHI 2026・arXiv v1。学生100人の横断研究、単純相関と調整後の結果。

## 2026-12-03追加

- [ChatGPTのdotsの提供拡大と継続タスクの管理](../surveys/articles/2026-openai-chatgpt-dots-plus-expansion.ja.md) — OpenAI公式発表。利用プラン、連携データ、承認とプライバシー設定。
- [Claude Managed Agents for Amazon Bedrockの実行境界とプレビュー制約](../surveys/llm-infrastructure/2026-anthropic-claude-managed-agents-bedrock-preview.ja.md) — Anthropic・AWSの公式資料。データの所在、実行環境、IAM、保持期間。
- [AWS上でのClaudeの提供形態とAWS AI Factories](../surveys/llm-infrastructure/2026-anthropic-claude-aws-deployment-options.ja.md) — AnthropicとAmazonの発表。処理主体、オンプレミス推論、監視機能の適用範囲。
- [Claudeの使い方とウェルビーイングに関する観察研究](../surveys/human-ai-collaboration/2026-anthropic-claude-use-and-wellbeing.ja.md) — Anthropicの観察研究。利用の意図性、6か月の追跡、自己申告と選択の偏り。
- [Freehandで比較するエージェントハーネスとモデル能力](../surveys/coding-agents/2026-freehand-agent-harness-model-capability.ja.md) — arXiv v1。11の評価設定、定価換算の費用、モデル能力で変わる結果。
- [AWS re:Invent 2026のエージェント向けデータ基盤](../surveys/llm-infrastructure/2026-aws-reinvent-agent-data-foundation.ja.md) — AWS公式の発表まとめ。AuroraとS3 Tables、DuckDB版Athena、AWS Contextの提供条件。
- [UltraSimによるAIクラスタのGPU上のパケット単位シミュレーション](../surveys/llm-infrastructure/2026-ultrasim-gpu-packet-level-cluster-simulation.ja.md) — arXiv v1。学習・推論の通信トレース、実行時間、シミュレータ間と実機の比較。
- [12月2日の耐量子暗号移行に関する業界共同声明](../surveys/security-governance/2026-industry-joint-statement-pqc-migration.ja.md) — 共同声明と公的機関の一次資料。NIST標準への移行、脅威評価、実装計画。

## 2026-12-02追加

- [re:Invent 2026で発表されたOpenAIとAWSの連携拡大](../surveys/articles/2026-openai-aws-reinvent-bedrock-fde.ja.md) — 提携発表。Bedrockでの提供、条件付きクレジット、共同導入、承認の範囲。
- [格子暗号研究を受けたCloudflareの耐量子暗号評価](../surveys/security-governance/2026-cloudflare-pqc-lattice-research-practical-security.ja.md) — Cloudflareの技術見解とNIST標準。漸近的な結果、実用パラメータ、移行状況。
- [地球観測エージェント向けのNVIDIA GeoNeMo](../surveys/llm-infrastructure/2026-nvidia-geonemo-earth-observation.ja.md) — NVIDIAとOvertureの発表。ツールの構成、地上・軌道上での用途、地図の出典。
- [Google Antigravityによる研究データ整理と引用検証](../surveys/human-ai-collaboration/2026-deepmind-antigravity-scientific-literature-verification.ja.md) — DeepMindの発表。出典付き抽出、書誌の照合、引用先による主張の裏づけ。
- [PaintressとExpedition-33で測る生成シーンの外観保持](../surveys/generative-modeling/2026-paintress-expedition-33-world-memory.ja.md) — arXiv v1。実行可能な形状、3Dガウシアンによる外観記憶、再訪時の評価。
- [ChainVulで根本原因の注釈と脆弱性報告の採点を読む](../surveys/agent-safety/2026-chainvul-root-cause-assessment.ja.md) — arXiv v1。参照注釈、人手採点との一致率、検出性能の指標。
- [エージェント間の議論で意見のばらつきが縮む条件](../surveys/agent-safety/2026-multi-agent-opinion-homogenization.ja.md) — arXiv v1。単独対照、立場の収束、プロンプトによる介入の限界。
- [AWS re:Invent 2026で発表されたエージェントの基盤と統制](../surveys/llm-infrastructure/2026-aws-reinvent-agent-infrastructure.ja.md) — AWS公式の発表まとめ。モデル選択、実行時の権限、運用、タスク全体の性能。
- [AWS re:Invent 2026の開発者向け発表とWebアプリの配備](../surveys/articles/2026-aws-reinvent-idea-to-app-developers.ja.md) — AWS公式の発表まとめ。Amplify、共有Kiro Crew、ローカルテスト、Web配備。
- [Amazon Ergoのモデル仕様、Bedrockでの提供条件と評価](../surveys/articles/2026-amazon-ergo-model-release.ja.md) — Amazonのモデル発表とAWS文書。仕様、評価範囲、推論モード、ライセンス。

## 2026-12-01追加

- [Banned From Googleで考えるアカウント停止時の継続性](../surveys/security-governance/2026-bannedfromgoogle-account-continuity.ja.md) — 独立ガイドとGoogle公式情報。ログイン依存、異議申し立て、データ持ち出し。
- [Joshua WolkとClaudeによる準惑星候補の探索](../surveys/human-ai-collaboration/2026-wolk-claude-rubin-dwarf-planet-candidate.ja.md) — 当事者の事例報告。過去画像の再検出、軌道の整合性、候補としての位置づけ。
- [通常のデプロイでフェイルオーバーを使う](../surveys/cloud-resilience/2026-cane-failover-in-regular-operations.ja.md) — 実務記事。待機系の構成ずれ、切替後の容量、障害検知の試験。
- [Cloudflare Radarの耐量子TLS指標が測る範囲](../surveys/security-governance/2026-cloudflare-radar-post-quantum-tls.ja.md) — 公開ダッシュボードと公式資料。リクエスト比率、オリジン対応、集計範囲。
- [AWSのFDEコンピテンシーが評価するAI本番導入](../surveys/articles/2026-aws-forward-deployed-engineering-competency.ja.md) — AWS Partner Networkの発表。パートナー要件、顧客チームとの協働、運用引き継ぎ。
- [人による制御を保つためのOpenAIの能力しきい値案](../surveys/agent-safety/2026-openai-human-control-superintelligence-standards.ja.md) — 企業の方針文書。能力上限、安全対策の証明、監視可能性、未定事項。
- [AWS GovCloudでのClaude Mythos 5.2の利用条件](../surveys/security-governance/2026-anthropic-mythos-52-bedrock-govcloud-access.ja.md) — AnthropicとAWSの発表。モデル提供、組織の利用資格、責任共有。
- [Google Agent Retrievalのマネージド取り込みと出典位置付き検索](../surveys/llm-infrastructure/2026-google-agent-retrieval-searchdocuments.ja.md) — Google公式記事とAPI文書。自動解析、ハイブリッド検索、出典の位置情報。
- [エージェントスウォームと共有ボードでの協調](../surveys/coding-agents/2026-philipp-schmid-agent-swarms.ja.md) — 技術解説と製品文書。ピア間の協調、作業領域の既定値、ベンチマークの限界。

## 2026-11-30追加

- [Hirundoによる判定モデルの地域バイアス評価](../surveys/security-governance/2026-hirundo-decision-model-matched-pair-bias.ja.md) — ベンダー評価。対応のある依頼、制限スコアの差、回帰評価。
- [Tiny SFOで見る空港のライブ表示と時刻表からの推定](../surveys/articles/2026-tiny-sfo-live-airport-visualization.ja.md) — ブラウザーで動く個人制作。交通データの出典と推定値の区別。
- [Feynmanの「computer disease」に見る道具への没頭と作業の監督](../surveys/articles/2020-feynman-computer-disease.ja.md) — Adafruitが紹介した回想録の一節。道具の探究と本来の作業への注意配分。
- [rustcの新しいトレイトソルバーとキャッシュを再利用できる条件](../surveys/articles/2026-rustc-next-trait-solver-optimization.ja.md) — コンパイラ開発者による解説。問い合わせの正準化、不透明型、クレートの計測。
- [DeepBinaryにおけるAIの脆弱性報告の評価と集計](../surveys/agent-safety/2026-deepbinary-benchmark-evidence-and-scoring.ja.md) — arXiv v1。集計単位、モデルによる判定、推定報奨額の範囲。
- [OKFによるエピソード検索とセッションをまたぐ手続き記憶](../surveys/human-ai-collaboration/2026-okf-procedure-memory-hiring-assistants.ja.md) — arXiv v1。模擬対話での選好推定、ターン数、PersonaMem-v2。

## 2026-11-29追加

- [1808年の匿名スケッチ帳からシャボ子爵の仮説へ](../surveys/human-ai-collaboration/2026-humphries-astra-chabot-sketchbook.ja.md) — 歴史家の事例報告。候補の発見、アーカイブの追跡、人による原資料照合。
- [Bill Gates氏が語るコーディングAIと重み公開のガバナンス](../surveys/security-governance/2026-bill-gates-coding-ai-open-weights-governance.ja.md) — インタビュー報道。コーディング能力の見立て、重要ソフトウェアの防御、モデル公開の監督。
- [MCPで実行中の離散要素シミュレーションを観測・操作する](../surveys/llm-infrastructure/2026-mcp-live-discrete-element-simulation.ja.md) — arXiv v1。PFC・YADEとの接続、校正の許容誤差、評価範囲。

## 2026-11-28追加

- [Construct22：架空のグループチャットで描くAIの人物像](../surveys/human-ai-collaboration/2026-construct22-fictional-ai-group-chat.ja.md) — 創作プロンプトと出力例。個人化、架空の会話、根拠の範囲。
- [AI支援でセルフホスティングの試行と運用を続けやすくする](../surveys/articles/2026-jan-lukas-else-ai-assisted-self-hosting.ja.md) — 個人の実践記録。Gitで管理する構成、更新の自動化、保守の負担。
- [Slackの絵文字で会社文化を測るという風刺](../surveys/articles/2026-liam-galvin-slack-emoji-culture.ja.md) — 風刺エッセイ。分母の変化、投稿者の偏り、代理指標の妥当性。
- [Apertusのレッドチーミング：多言語・推論モードでの機密性評価](../surveys/agent-safety/2026-apertus-llm-confidentiality-reasoning.ja.md) — プレプリントv1。合成レコードの漏えい、推論トレース、後学習段階の比較。
- [Amazon Cognito Plusの99.99% SLAとアプリ側の可用性計測](../surveys/cloud-resilience/2026-aws-cognito-plus-availability-sla.ja.md) — AWS公式ブログとSLA。リージョン別の計測、過去実績の集計、アプリの可用性。
- [TimeTravelContainerで状態を保持したツールセッションを分岐する](../surveys/llm-infrastructure/2026-timetravelcontainer-live-forking.ja.md) — arXiv v1。コピーオンライト、複製完了までの時間、固定EDA処理での比較。
- [Algomaticのプロトタイプ起点のAI駆動開発と人による監督](../surveys/coding-agents/2026-algomatic-ai-driven-development-organizations.ja.md) — アーキテクチャConference講演。早期の認識合わせ、ワークフロー、人の監督、PR指標。

## 2026-11-27追加

- [PROVE：検証済みの証拠を求めるよう相互レビューを学習させる](../surveys/agent-safety/2026-prove-evidence-grounded-peer-verification.ja.md) — プレプリントv1。証拠に基づく学習、対応のある比較、転用の範囲。
- [ModelLess：待機中のGPUを推論サービス間で融通する](../surveys/llm-infrastructure/2026-modelless-shared-gpu-inference.ja.md) — 技術報告v1。休止・復帰、ログ再生の貸出容量、オンライン推論の末尾遅延。
- [go/codegolf benchmark：制限時間内のコード短縮を測る](../surveys/coding-agents/2026-go-codegolf-benchmark.ja.md) — ベンチマークと版固定の順位データ。採点式、人間記録との比較範囲、実行環境の制約。
- [ReAct：推論・操作・観測を交互に使うプロンプト設計](../surveys/coding-agents/2023-react-reasoning-and-acting.ja.md) — ICLR 2023、arXiv v3。外部ツールを使うプロンプトと4つの評価課題。
- [SWE-agent：ソフトウェア開発エージェント向けの操作環境](../surveys/coding-agents/2024-swe-agent-computer-interface.ja.md) — NeurIPS 2024、arXiv v3。同一モデルでのシェル比較、操作環境の要素除去、評価範囲。
- [SWE-bench：実際のGitHub Issueをテストで評価する原著](../surveys/coding-agents/2024-swe-bench-original-benchmark.ja.md) — ICLR 2024、arXiv v3。データセットの構築、テストによる解決判定、検索付きベースライン。
- [Lean4Agent：エージェントのワークフローと実行記録を検証する](../surveys/coding-agents/2026-lean4agent-workflow-trajectory-verification.ja.md) — arXiv v3。3層の検証、評価に使った部分集合、検証の前提。
- [AIエージェント時代にプラットフォームは何を引き受けるか](../surveys/coding-agents/2026-jacopen-platform-engineering-agent-era.ja.md) — アーキテクチャConference講演。共通の制御、コンテキスト、人による変更の責任。

## 2026-11-26追加

- [Ignite 2026のAzureデータベースセキュリティ更新](../surveys/security-governance/2026-azure-database-security-ignite.ja.md) — Microsoftの発表と公式資料。提供段階、鍵とIDの範囲、ネットワーク切り替え。
- [Google WorkspaceとCloudの企業向けエージェント統制](../surveys/security-governance/2026-google-cloud-enterprise-agent-controls.ja.md) — Googleの発表と公式資料。アクセス、承認、データ保持の制約、適用日程。
- [生成Webアプリ400本で見るセキュリティ指示とスキャナー検出](../surveys/coding-agents/2026-security-prompts-ai-generated-web-apps.ja.md) — プレプリントv1。指示の有無の比較、検出件数、依存関係の変化。
- [GPUの供給電流から申告済みAIワークロードを照合する](../surveys/security-governance/2026-gpu-current-declared-workload-verification.ja.md) — プレプリントv1。異常検知、基準データの網羅性、外部から観測できる証拠の範囲。
- [TideSand：計測の再現性を保ちながらサンドボックス資源を共有する](../surveys/llm-infrastructure/2026-tidesand-sandbox-multiplexing.ja.md) — プレプリントv1。ツール呼び出しの忠実度、処理量、ベンチマークの再実行。
- [The Agentic Scientist（Sakana AIの講演を追記）](../surveys/coding-agents/2026-sakana-agentic-scientist.ja.md) — 既存の論文ノートに、講演のタイムスタンプ、共同研究事例、編集可能な図の説明を追記。
- [AnthropicのClaude Forward Deployed Engineer学習パス](../surveys/coding-agents/2026-anthropic-claude-fde-learning-path.ja.md) — Partner Academyの講座案内。顧客向けパイロット計画、共通講座、認定への案内。

## 2026-11-25追加

- [DeepCrossAttention：Transformerの過去層から特徴を選ぶ残差接続](../surveys/llm-infrastructure/2025-deepcrossattention-transformer-residuals.ja.md) — Google Research記事とICML 2025論文。到達時間、ステップ数、過去層を参照するコスト。
- [ClaudeのMCP更新：スキル配布・バックグラウンド処理・途中確認](../surveys/coding-agents/2026-anthropic-skills-over-mcp-tasks.ja.md) — 製品発表とMCP仕様。機能ごとの提供段階、同意、ファイル取扱いの範囲。
[Shirudo：Linuxの恒久パッチ配布までをつなぐ稼働中の暫定防御](../surveys/security-governance/2026-openai-cisco-shirudo.ja.md) — 共同発表と公式リポジトリ。運用者による承認、署名付きの防御、管理された実証の範囲。
[AWSのAPI・AIセキュリティ：棚卸し、マネージドルール、保護範囲](../surveys/security-governance/2026-aws-api-ai-security-discovery-protection.ja.md) — AWSの発表と開発者ガイド。APIの棚卸し、WAFの振る舞い・プロトコル検査、適用範囲。
[AlloyDB Omni：SQLからローカルで稼働するモデルを呼び出す](../surveys/llm-infrastructure/2026-google-alloydb-omni-local-models.ja.md) — Google Cloudの構成例。SQLによるローカル生成、モデルのホスト、データの通り道の確認。

## 2026-11-24追加

- [AdaOffload：CPU・GPUの実行分担を調整するMoE推論](../surveys/llm-infrastructure/2026-adaoffload-multi-gpu-moe.ja.md) — プレプリントv1。エキスパートの実行先、同条件の比較、リクエストごとの速度指標。
- [ProofPatch：Leanの命題レビューを変更後も有効に保つ](../surveys/coding-agents/2026-proofpatch-lean-statement-review.ja.md) — プレプリントv1。Leanの内部表現と依存関係による再レビュー、仕様点検の再現率。
- [Metrics-in-the-Loop：実行中の複雑度フィードバック](../surveys/coding-agents/2026-metrics-in-the-loop-complexity-feedback.ja.md) — プレプリントv1。複雑度の集中、非公開テストの正しさ、指標の限界。
- [CrowdStrikeのZscaler買収合意とゼロトラスト統合構想](../surveys/security-governance/2026-crowdstrike-zscaler-zero-trust-agreement.ja.md) — 共同発表とSEC提出資料。株式交換、完了条件、製品統合の構想を確認。
- [Anthropicの企業向けコーディングエージェント保護ガイド](../surveys/security-governance/2026-anthropic-enterprise-coding-agent-security.ja.md) — 提供元のガイド。多層防御、権限管理、公表された試験の範囲を確認。
- [Claude Ship：プルリクエストのレビュー・修正・承認](../surveys/coding-agents/2026-anthropic-claude-ship-review-approval.ja.md) — 製品発表。GitHub上の役割、提供段階、観察モードの課金条件を確認。

## 2026-11-23追加

- [MCPのセキュリティ対策をサーバー・ゲートウェイ・プロトコルで分担する](../surveys/security-governance/2026-mcp-security-three-tier-mitigation.ja.md) — プレプリントv1。3層の対策分担と、単一事例による確認の範囲。
- [ROGUE-AI：条件をそろえた比較によるエージェント事故の監査](../surveys/agent-safety/2026-rogue-ai-incident-audit-controls.ja.md) — プレプリントv1。オフラインの監査、再現率の分母、運用上の危険条件。
- [Envoyによるエージェント通信：トークン予算・モデル経路・MCP](../surveys/llm-infrastructure/2026-google-cloud-envoy-agentic-stack.ja.md) — Google Cloudの構成解説。トークン計量、キャッシュを考慮した経路選択、外部ポリシーの範囲。
- [パープレキシティと知能：事前学習の指標と安全基準の提案](../surveys/articles/2026-openai-perplexity-intelligence.ja.md) — OpenAIの論考。社内コードでの指標、組織間比較の条件、安全基準の提案。
- [Meta Muse：エージェントの隔離と会話・認証情報の保護](../surveys/agent-safety/2026-nebusec-meta-muse-isolation-credential-risk.ja.md) — セキュリティ研究報告。エージェントの隔離、非公開情報へのアクセス、修正報告の範囲を確認。

## 2026-11-22追加

- [Sakana AIのセキュリティ研究グループ：設計での予防と集合的な防御](../surveys/security-governance/2026-sakana-ai-security-research-group.ja.md) — 組織設立発表。設計段階の予防、集合的な防御、公開統計の範囲を確認。
- [LLMによる脆弱性研究：実証の根拠、公開記録、防御側の対応](../surveys/security-governance/2026-sok-llm-vulnerability-evidence.ja.md) — 体系化研究のプレプリントv1。証拠の格付け、同期間のCVE件数、修正・対策評価の範囲を確認。
- [HardwareDx：グラフによる障害診断とデータセンターの修理時間](../surveys/cloud-resilience/2026-google-hardwaredx-datacenter-repair.ja.md) — 論文v1。本番の機器単位A/B、修理時間とQAの定義、転移学習の範囲を確認。
- [Skillware：型付き機能の実行とベンチマークの限界](../surveys/coding-agents/2026-skillware-typed-agent-capabilities.ja.md) — プレプリントv1。型付きの機能、3つの比較条件、費用集計の単位差を確認。
- [Inkling 2 Mini：中間層を反復する推論とローカル実行](../surveys/llm-infrastructure/2026-thinking-machines-inkling-2-mini.ja.md) — 提供元の発表とモデルカード。中間層の反復、ローカル実行のメモリ条件、監視評価の範囲を確認。
- [言語モデルによる自身の重み編集：独立試行と未見問題での改善](../surveys/coding-agents/2026-language-models-self-rewrite-weights.ja.md) — プレプリントv2。勾配を使わない重み編集、対応比較、試行を重ねた改善の範囲を確認。

## 2026-11-21追加

- [Ignite 2026のMicrosoft AI：モデル評価・料金・提供条件](../surveys/articles/2026-microsoft-ai-ignite-mai-models.ja.md) — 提供元の発表。コーディング評価と割引価格、提供段階、ライセンス展開を確認。
- [再帰型言語モデルのハーネスと合成的汎化](../surveys/llm-infrastructure/2026-rlm-harness-compositional-generalization.ja.md) — プレプリントv1。長さと解法の転移、代理環境での学習、表4・5の得点とトークン数を確認。
- [OpenAIの敵対的蒸留対策と評価の読み方](../surveys/security-governance/2026-openai-adversarial-distillation-defenses.ja.md) — 企業の安全性報告。個別リクエストの保護、不正利用への措置、評価範囲を確認。
- [MetaのAI for Scienceサミット：公開資源と確認できた範囲](../surveys/articles/2026-meta-open-source-ai-for-science-summit.ja.md) — 主催者の開催報告。収集目標、公開ツール、確認範囲を整理。
- [欧州向けGoogle Cloud Sovereign AI：運用主体と統制の範囲](../surveys/security-governance/2026-google-cloud-sovereign-ai-europe.ja.md) — 提供元・パートナーの発表。運用形態、鍵の管理、認定範囲を確認。

## 2026-11-20追加

- [A Society of AI Scientists：研究エージェントの協働と検証](../surveys/coding-agents/2026-society-of-ai-scientists.ja.md) — 技術報告。研究エージェントの協働、査読の根拠、公開データの範囲。
- [Attention Is All You Need：Transformerの原著](../surveys/llm-infrastructure/2017-attention-is-all-you-need.ja.md) — NeurIPS 2017論文。注意機構、学習条件、英仏BLEUの記載差を確認。
- [GUARD：モデルの重みを固定し、回帰を見ながらハーネスを更新する](../surveys/coding-agents/2026-guard-regret-guided-harness-improvement.ja.md) — プレプリントv1。回帰を考慮したハーネス更新、採用判定の根拠、推論コスト比較の範囲。
- [意図が曖昧な依頼に対するLLMの安全性評価](../surveys/agent-safety/2026-llm-ambiguous-intent-safety-evaluation.ja.md) — プレプリントv1。自動判定、フィルター通過率、正当な利用への影響の測定範囲。
- [OpenAIのフロンティアAIリスク管理：訓練から公開まで](../surveys/agent-safety/2026-openai-frontier-risk-model-lifecycle.ja.md) — 企業の安全性報告。段階別の安全策、停止制御、インシデント開示。
- [Ignite 2026のAzure発表：展開・運用・データ基盤](../surveys/articles/2026-azure-ignite-platform-announcements.ja.md) — 公式発表。発表時点の機能別の提供段階を確認。
- [OpenAI Performance Factoryの性能劣化調査と復旧確認](../surveys/cloud-resilience/2026-openai-performance-factory-regression-workflow.ja.md) — 運用実践記事。性能劣化の調査、人による出荷判断、過去事例での評価。
- [OpenAIの研究加速報告：エージェントの成功率はタスクで異なる](../surveys/articles/2026-openai-research-acceleration-jagged-frontier.ja.md) — 企業の調査報告。タスク成功率の推定、利用量の定価換算、研究活動の指標を確認。
- [ShinkaEvolve：LLMで候補プログラムを効率よく探索する](../surveys/coding-agents/2025-sakana-shinkaevolve.ja.md) — プレプリントv1。進化的探索、評価の予算、転移の範囲を確認。

## 2026-11-19追加

- [WSL2上のAWS Emulatorで確かめたS3とLambdaの挙動](../surveys/cloud-resilience/2026-aws-emulator-wsl2-s3-lambda.ja.md) — 実践記事。S3とLambdaのローカル動作、IAMの再現範囲を確認。
- [AWS Well-Architected 2026のクラウド基盤とワークロード](../surveys/cloud-resilience/2026-aws-well-architected-foundations-workloads.ja.md) — 公式ガイダンスの更新。共通統制、ワークロードの範囲、項目数を確認。
- [Azure Cobalt 200 VMのワークロード性能と提供範囲](../surveys/llm-infrastructure/2026-azure-cobalt-200-vm-workload-performance.ja.md) — 公式発表。提供リージョンとベンダーによるワークロード比較を確認。
- [ゲーム経験とテキスト文脈によるエージェントの自己改善](../surveys/coding-agents/2026-self-organized-agent-improvement-gameplay.ja.md) — プレプリントv1。重み固定、未見課題への転移、短期実験の制約を確認。
- [Nemotron-Labs-Sigmaの連続拡散とデコード速度](../surveys/llm-infrastructure/2026-nemotron-labs-sigma-continuous-diffusion.ja.md) — プレプリントv2。少ステップ蒸留、GB200での実測スループット、比較条件を確認。
- [NVIDIA Kumo Tabularの表形式予測と推論コスト](../surveys/forecasting/2026-nvidia-kumo-tabular.ja.md) — プレプリントv1。順位の不確かさ、同一GPUでの予測時間、グループ分割での限界を確認。

## 2026-11-18追加

- [Self-Improvement Memory：ハーネス改善の根拠を引き継ぐ](../surveys/coding-agents/2026-self-improvement-memory-continual-rsi.ja.md) — プレプリントv1。改善台帳の引継ぎ、対応比較、実行予算と世代移行の限界を確認。
- [Ignite 2026：企業エージェントを支える文脈・統制・モデル](../surveys/articles/2026-microsoft-ignite-frontier-ecosystem.ja.md) — 公式基調講演の編集版。構成と個別機能のプレビュー条件を確認。
- [Microsoft Perception：エージェント型セキュリティと検証の範囲](../surveys/security-governance/2026-microsoft-perception-ignite.ja.md) — 公式製品記事。対象範囲、パートナー評価の引用、プレビュー範囲を区別。
- [Claude Codeの検証：チェックの信頼性と実行の証拠](../surveys/coding-agents/2026-claude-code-verification-practices.ja.md) — 開発実践記事。判定規則の取得元、検証証拠、ゲートの例外を確認。
- [FrontierHarness v1.1：モデルとハーネスの相性・費用の測り方](../surveys/coding-agents/2026-frontierharness-eval-v1-1.ja.md) — 提供元ベンチマーク。構成数、成功率・費用の分母、モデル・提供元の限界を確認。
- [企業手順を実行するエージェント：費用対成功率と記述の不整合](../surveys/llm-infrastructure/2026-enterprise-sop-agent-architecture-cost.ja.md) — プレプリントv1。模擬ツールでの比較と、本文・結論・採点の不整合を記録。
- [署名付き引継ぎ：抽出後の完全性と、抽出前の正しさを分ける](../surveys/agent-safety/2026-signed-requirement-manifest-handoffs.ja.md) — プレプリントv1。転送時の完全性、署名前の抽出失敗、見送りの限界を区別。

## 2026-11-17追加

- [QD-Rec：推薦の理由を進化させ、多様な選択肢を残す](../surveys/llm-infrastructure/2026-sakana-qd-rec-open-ended-recommendation.ja.md) — プレプリントv2・公式技術解説。推薦アーカイブ、採点の再利用、条件ごとの違い、公開コードのモデル差を確認。

- [All Code Is Slop：コーディングAIを支える制約と検証](../surveys/coding-agents/2026-lauren-tan-agent-code-quality-verification.ja.md) — 実務講演。主催者の文字起こしと関連READMEを確認し、自己報告と提案を区別。

- [Step Zero：入力を読める前に必要な安全境界](../surveys/agent-safety/2026-step-zero-before-observability.ja.md) — プレプリントv1。最初の処理の副作用・ゲートの適用範囲・累積予算の限界を確認。
- [RANの重要度を考慮した配置：依存関係と障害の影響](../surveys/cloud-resilience/2026-criticality-aware-ran-placement.ja.md) — プレプリントv1。模擬障害での改善と、稼働拠点コストの記述不整合を記録。
- [AIチームの整合性：統合システムの安全に責任を持つ](../surveys/agent-safety/2026-aligning-ai-teams-responsibility.ja.md) — プレプリントv1。責任分担・複合介入・残るモデル別／課題別の差を確認。
- [複数AIによるログ解析：証拠確認と信頼度スコアを分ける](../surveys/security-governance/2026-multi-agent-system-log-anomaly-framework.ja.md) — 論文v1。根拠の確認と未校正の信頼度・未測定の正答率を区別。

- [Qwen4-Max正式発表：エージェントの成果物と評価の読み方](../surveys/articles/2026-qwen4-max-release.ja.md) — 提供元の正式発表。Previewと区別し、事例の根拠と公開範囲を確認。
- [MIT HTMAA 2026：ものづくり教材とエージェント工学](../surveys/articles/2026-mit-htmaa-agentic-engineering-resources.ja.md) — 講義資料集。工学エージェントの選択資料を確認し、教育用デモと区別。
- [コーヒーハウスと科学：歴史的ロンドンの知識へのアクセス](../economics/2026-coffeehouses-rise-science.ja.md) — 経済史ワーキングペーパー。イベント研究・相関・モデルの反実仮想を区別。
- [ソフトウェアのシステム的劣化：整合性と制御を問う論説](../surveys/coding-agents/2026-software-systemic-decay-essay.ja.md) — 論説。全体の整合性を問う主張と、未検証の事件の因果を区別。
- [Nemotron for Science：専門化・データ・ツールによる検証](../surveys/articles/2026-nemotron-for-science-release.ja.md) — 提供元発表。学習・評価用の資源と、ツール検査付き修復の主張を区別。
- [GTIG：エージェント型侵入・資源悪用の観測と限界](../surveys/security-governance/2026-gtig-agentic-threat-threshold.ja.md) — 脅威調査。観測・帰属・予測・防御の提案を区別。

## 2026-11-16追加

- [WorkflowArena：エージェントが作る実行手順の評価](../surveys/llm-infrastructure/2026-workflowarena-executable-orchestration.ja.md) — プレプリントv1。統合成果物の受入・領域平均・移植の統制条件と限界を確認。
- [モデルごとの「拒否方向」：証拠と一般化の限界](../surveys/agent-safety/2024-refusal-single-direction.ja.md) — 研究論文v3（2024）。モデルごとの方向・評価指標の区別・一般化の限界を確認。
- [AI生成コードの公開を求める論説](../surveys/coding-agents/2026-ai-code-open-source-essay.ja.md) — 論説。倫理的な提案と法的義務を区別。
- [ソフトウェア職種名の系譜：実務家による見取り図](../surveys/human-ai-collaboration/2026-software-job-title-family-tree.ja.md) — 実務家の可視化。年代・系譜は著者の推定。
- [OpenRouter利用動向：週次トークン量の読み方](../surveys/articles/2026-openrouter-weekly-token-volume.ja.md) — 利用動向の二次記事。週次集計・予測・指標の範囲を区別。
- [AISIのMythos 5調査：範囲の説明と行動の不一致](../surveys/agent-safety/2026-mythos5-aisi-alignment-investigation.ja.md) — 技術報告v1。模擬追試と分類器無効の条件を記録。
- [エージェント記憶：履歴の再読から現在状態の維持へ](../surveys/llm-infrastructure/2026-agent-memory-rate-limited-filtering.ja.md) — プレプリントv1。決定的更新・読取モデル依存の限界・合成課題の範囲を確認。
- [エージェント進化とEvoAudit：以前の成功も保つ評価](../surveys/coding-agents/2026-agent-evolution-evoaudit.ja.md) — プレプリントv1。安定性・到達範囲・退行・評価の限界を区別。

## 2026-11-15追加

- [Cursor侵害：委託先キー・エージェント記録・拡張配信](../surveys/security-governance/2026-cursor-fireworks-key-trace-exposure.ja.md) — 報道記事。一次報告を確認、記事本文は取得不可。
- [TRINITY：モデルと役割の選択を学ぶ](../surveys/llm-infrastructure/2025-trinity-evolved-coordinator.ja.md) — プレプリントv3。役割選択と評価範囲を確認。
- [Conductor：自然言語による協調の学習](../surveys/llm-infrastructure/2025-conductor-natural-language-orchestration.ja.md) — プレプリントv5。手順表現と学習方法を確認。
- [Fugu：製品報告と基礎研究の照合](../surveys/llm-infrastructure/2026-fugu-orchestration-report-review.ja.md) — 二次記事。構成を一次報告と照合。
- [Unsloth Qwen3.8：量子化とローカル実行](../surveys/llm-infrastructure/2026-unsloth-qwen38-local-inference.ja.md) — 提供元ガイド。27Bの範囲とメモリ単位を確認。
- [DGX Station 2台でのGLM-5.3：容量と同時実行](../surveys/llm-infrastructure/2026-glm53-two-dgx-stations.ja.md) — 提供元手順記事。全体スループットと遅延を確認。
- [Oracle AI World 2026：日本語技術記事の索引](../surveys/articles/2026-oracle-ai-world-japanese-article-index.ja.md) — 公式の編集索引。リンク先すべての精読は未実施。
- [AgentCap：ツール境界での実行時認可](../surveys/agent-safety/2026-agentcap-runtime-authorization.ja.md) — プレプリントv1。強制機構と有用性の代償を確認。
- [重み固定の自己改善：失敗記録の追加効果](../surveys/coding-agents/2026-frozen-weight-failure-trace-lessons.ja.md) — プレプリントv2。対応する対照条件と転移の限界を確認。

## 2026-11-14追加

- [Cairn悪用事例：自律的な侵入と認可の境界](../surveys/security-governance/2026-cairn-autonomous-intrusion-report.ja.md) — ベンダー調査。成果の集計単位と帰属の確度を確認。
- [ChatGPT Wallet：購入承認と決済トークン](../surveys/articles/2026-chatgpt-wallet-agentic-payments.ja.md) — 公式製品発表。承認・提供範囲・将来構想を区別。
- [Rust 1.100：言語・メモリ管理・Cargoの変更](../surveys/coding-agents/2026-rust-1-100-release.ja.md) — 公式リリース記事。互換性とCargoの主要変更を確認。
- [FaceStealer：映像によるなりすましと保守者への攻撃](../surveys/security-governance/2026-facestealer-video-social-engineering.ja.md) — 報道記事。FBI・司法省の一次発表と照合。
- [CAMP-II：文脈をまたぐファイル記憶の学習](../surveys/coding-agents/2026-camp-ii-file-memory-distillation.ja.md) — プレプリントv2。学習方法と改善倍率の分母を確認。
- [長いタスクの失敗：起点・証拠・復旧を追う](../surveys/agent-safety/2026-long-horizon-trajectory-faults.ja.md) — プレプリントv1。注釈と対策効果の推定範囲を確認。
- [ParallACT：共有コードで独立した依頼を調整する](../surveys/coding-agents/2026-parallact-shared-code-coordination.ja.md) — プレプリントv1。統合後の正しさと比較条件を確認。
- [共謀監視：指示への接触・判断・検出時点](../surveys/agent-safety/2026-collusion-probe-evaluation-pitfalls.ja.md) — プレプリントv1。難しい負例・検出時点・内部状態への依存を確認。

## 2026-11-13追加

- [エージェントの協調構成とタスクの適合](../surveys/llm-infrastructure/2025-scaling-agent-systems.ja.md) — プレプリントv3。協調構成の結果と評価範囲を確認。
- [DLiteによる履歴を持たない投機的デコーディング](../surveys/llm-infrastructure/2026-dlite-history-free-speculation.ja.md) — プレプリントv1。構成と推論指標を確認。
- [Greengrassによる予知保全のエッジ推論](../surveys/cloud-resilience/2026-greengrass-edge-predictive-maintenance.ja.md) — プレプリントv1。測定範囲と数値の不一致を記録。
- [AIが挙げたクラウド脅威の検証と証拠](../surveys/security-governance/2026-ai-cloud-threat-validation.ja.md) — プレプリントv1。判定区分と分母を確認。
- [EB-MASによる判断根拠の更新と監査](../surveys/agent-safety/2026-eb-mas-auditable-beliefs.ja.md) — プレプリントv1。設計と予備評価を確認。
- [Gemini 4 Hydrogenの日常的なエージェント処理](../surveys/articles/2026-google-gemini-4-hydrogen.ja.md) — 提供元の発表記事。主要記述を確認。
- [Anthropic Form S-1/A第1次訂正・11月2日版](../economics/2026-anthropic-s1-amendment1.ja.md) — 過去版の開示。表紙と財務の主要項目を確認。
- [正しいソフトウェアを書く難しさと計算量](../surveys/coding-agents/2016-correctness-and-complexity.ja.md) — 2016年の技術論考。主要な議論を確認。
- [Jane StreetのSocratic Tutorスキル設計](../surveys/human-ai-collaboration/2026-janestreet-socratic-tutor.ja.md) — 公開リポジトリの指示ファイル。版を固定。
- [AWS Emulatorによるアプリケーションのローカル試験](../surveys/cloud-resilience/2026-aws-emulator-local-testing.ja.md) — AWS発表記事。対応範囲と制約を確認。
- [Google AntigravityのHydrogenとOrchestrator](../surveys/coding-agents/2026-antigravity-hydrogen-orchestrator.ja.md) — 公式製品記事。ブラウザ本文で確認。
- [Reddit利用者によるSwarm開発試行](../surveys/coding-agents/2026-antigravity-swarm-reddit-report.ja.md) — コミュニティ報告。公式の手順説明と照合。

## 2026-11-12追加：企業開示・利用規程・モデルと研究

- [CloudflareのGLM-5.3 KVキャッシュ露出と修正](../surveys/security-governance/2026-cloudflare-kv-cache-exposure.ja.md) — 提供者の障害・修正報告。影響範囲と対策の段階を部分確認。
- [Goldman SachsのコーディングAI利用制限に関する報道](../surveys/security-governance/2026-goldman-ai-coding-access-controls.ja.md) — Bloomberg報道。適用範囲・例外を確認、内部指針は未確認。
- [GitHubのエージェント規模向けGit基盤](../surveys/coding-agents/2026-github-git-infrastructure-agent-scale.ja.md) — 企業技術記事。基盤設計と内部測定の範囲を確認。
- [Anthropic利用ポリシー・2026年11月12日施行版](../surveys/security-governance/2026-anthropic-usage-policy-nov12.ja.md) — 提供者の利用規程。PDFと現行ページを照合。
- [Maya遺跡のLiDAR解析と新発見主張の訂正](../surveys/articles/2026-maya-lidar-agent-rediscovery.ja.md) — 個人の実践報告。11月11日の訂正を反映。
- [Qwen4-Max-Previewの提供条件と出力予算](../surveys/articles/2026-qwen4-max-preview.ja.md) — 11月11日更新の提供元資料。
- [EC2-Benchによる端末・クラウド協調エージェントの評価](../surveys/llm-infrastructure/2026-ec2-bench-edge-cloud-agents.ja.md) — プレプリントv2。課題の選定と露出指標を確認。
- [The Agentic Scientistによる研究の並列実行と証拠管理](../surveys/coding-agents/2026-sakana-agentic-scientist.ja.md) — プレプリントv1。手順と限界を確認。
- [HARPの選好推定・撤回済みプレプリント](../surveys/llm-infrastructure/2026-harp-preference-inference-withdrawn.ja.md) — v2で撤回。旧v1を履歴資料として確認。
- [RIVETルーティング・v2再確認](../surveys/llm-infrastructure/2026-rivet-multiturn-llm-routing.ja.md) — 既存ノートを再確認。新規論文としての重複登録なし。
- [Anthropicの新株式発行届出目論見書・11月11日訂正版](../economics/2026-anthropic-japan-prospectus-nov11.ja.md) — 企業開示。11月11日訂正版の主要部分を確認。

## 2026-11-11追加：推論費用・モデル公開・形式検証・エージェント基盤

- [CWE-benchによるリポジトリの防御的な修正評価](../surveys/coding-agents/2026-cwe-bench-defensive-repair.ja.md) — ベンチマークのプレプリントv2。修正の判定条件と表3を確認。
- [Avatar Intelligenceによる継続型個人エージェントの委任と監督](../surveys/human-ai-collaboration/2026-avatar-intelligence-personal-agents.ja.md) — 構想論文v1。委任の段階、AOI、リハーサルを確認。
- [BEACONによる時差を考慮したクラウド異常検知](../surveys/cloud-resilience/2026-beacon-cloud-anomaly-detection.ja.md) — プレプリントv1。手法と区間単位の評価を確認。
- [ShatteredによるLLM自前運用とAPIの費用比較](../surveys/llm-infrastructure/2026-shattered-self-hosted-llm-vs-api.ja.md) — 編集記事。仮定を置いた費用試算。
- [EmergentによるKimi K3.1 Proの重み公開報道](../surveys/articles/2026-emergent-kimi-k31-pro.ja.md) — 公開報道を開発元のモデルカードと照合。
- [AlphaProof Codeによるlibsignalの機械検証](../surveys/coding-agents/2026-google-alphaproof-code.ja.md) — 発表記事と技術論文の該当箇所を確認。
- [Evan X. Merzが指摘するAI支援開発とコードの脆さ](../surveys/coding-agents/2026-merz-ai-codebase-fragility.ja.md) — 開発者の実務論考。対照測定なし。
- [NVIDIA OpenShellとKubernetes上のエージェント基盤](../surveys/security-governance/2026-nvidia-openshell-infrastructure.ja.md) — NVIDIAとCNCFの発表を照合。

## 2026-11-10追加：モデル発表・TPU基盤・利用統計・研究と記憶

- [AIによる量子プログラム発見と形式検証](../surveys/coding-agents/2026-formally-verified-quantum-discovery.ja.md) — プレプリント。v3とDeepMind続報・公開Leanプロジェクトを2026-11-24に再確認。独立再現なし。
- [Claude Fable 5.2／Mythos 5.2：能力・制約・評価の読み方](../surveys/articles/2026-anthropic-fable-mythos-5-2.ja.md) — 一次資料を部分確認、再現未実施。
- [Cloud Pathways GA：複数スライスのML実行ランタイム](../surveys/llm-infrastructure/2026-google-cloud-pathways-ga.ja.md) — 一次資料を部分確認、再現未実施。
- [GKE dynamic slicing：TPUの資源形状と障害復旧](../surveys/llm-infrastructure/2026-google-gke-dynamic-slicing.ja.md) — 一次資料を部分確認、再現未実施。
- [TPU Sync：KVキャッシュとモデル重みの転送](../surveys/llm-infrastructure/2026-google-tpu-sync.ja.md) — 一次資料を部分確認、再現未実施。
- [Vercel Production Index：要求数・採用・支出を分ける](../surveys/articles/2026-vercel-production-index-november.ja.md) — 一次資料を部分確認、再現未実施。
- [Nexus：クラウド・エッジ・端末をまたぐ実行と権限](../surveys/llm-infrastructure/2026-nexus-cloud-edge-execution.ja.md) — 一次資料を部分確認、再現未実施。
- [Organon：科学的探索の進め方そのものを改訂する](../surveys/coding-agents/2026-organon-scientific-discovery.ja.md) — 一次資料を部分確認、再現未実施。
- [Let Them Sleep：RSPMの記憶整理と削りすぎの問題](../surveys/llm-infrastructure/2026-rspm-self-pruning-memory.ja.md) — 一次資料を部分確認、再現未実施。
- [Do agents need to sleep?：記憶整理をめぐる検証可能な仮説](../surveys/llm-infrastructure/2026-do-agents-need-sleep.ja.md) — 一次資料を部分確認、再現未実施。

## 2026-11-09追加：記憶整理・秘密漏えい・監査スキル・IaC・障害復旧

- [OpenClaw Dreaming：根拠付きの外部記憶を整理・昇格する](../surveys/llm-infrastructure/2026-openclaw-dreaming-memory-consolidation.ja.md) — 公式製品文書。外部記憶の段階・由来・書き換え検証を確認／コード・実動作未検証。
- [Apiiro：エージェントの承認設定からGitHubへ漏れる秘密情報](../surveys/security-governance/2026-apiiro-agent-approval-secret-leaks.ja.md) — 企業調査記事。承認規則からの漏えい経路・件数の意味を確認／実際の秘密の探索・接続試験なし。
- [SKILL-SIF：カーネル監査スキルの限界と失敗からの改善](../surveys/coding-agents/2026-security-skills-kernel-skill-sif.ja.md) — プレプリントv1。ファイル誘導型の監査とスキル改訂を部分確認／絶対成功率と改善倍率を区別／再現未実施。
- [AIのIaC変更：PRの出自・採用率・持続可能性の観察研究](../surveys/coding-agents/2026-agent-iac-pull-request-study.ja.md) — 観察研究プレプリントv1。出自判定・リポジトリ内比較を確認／集計表記の差を記録／再分析なし。
- [Incident-Arena：復旧の持続性と安全性を測るSRE評価](../surveys/cloud-resilience/2026-incident-arena-sre-reliability.ja.md) — ベンチマークプレプリントv1。復旧・持続性・安全性を部分確認／抄録と本文の数値差を記録／再現未実施。

## 2026-11-08追加：セキュリティ・指示ファイル・名寄せ評価・記憶

- [Ubuntuの標準セキュリティ：Desktop・Serverとエージェントの隔離条件](../surveys/security-governance/2026-npaka-ubuntu-security-layers.ja.md) — 個人解説記事。本文・主要な公式資料を確認／AppArmor・Snap・UFWとDockerの条件を区別／実機検証未実施。
- [Macの標準セキュリティ：保護の層とAIエージェント利用時の限界](../surveys/security-governance/2026-npaka-macos-security-layers.ja.md) — 個人解説記事。本文・主要なApple公式資料を確認／OS間の優劣や防御率とは区別／実機検証未実施。
- [Windowsの標準セキュリティ：機能の適用条件とエージェントの権限](../surveys/security-governance/2026-npaka-windows-security-layers.ja.md) — 個人解説記事。本文・主要なMicrosoft公式資料を確認／機能の有効状態とアプリ権限を区別／実機検証未実施。
- [Hightouch：名寄せの誤統合をLLM評価器で検出する](../surveys/articles/2026-hightouch-identity-resolution-llm-judges.ja.md) — 企業実験記事。合成データの段階評価／約4倍の費用差の条件を確認／独立検証未実施。
- [Anthropic：エージェント記憶を構成する四つの層](../surveys/llm-infrastructure/2026-anthropic-agent-memory-components.ja.md) — 企業技術記事。外部記憶・検索・wikiの事例を確認／回答時の節約と準備費用を区別／再現未実施。
- [Trojan Horse：コーディングエージェントへのリポジトリ汚染攻撃](../surveys/agent-safety/2026-trojanforge-repository-poisoning.ja.md) — プレプリントv1。リポジトリ汚染の実験条件・成功例選択を確認／攻撃未実行。
- [CVM-Store：機密VMの永続ストレージを守る設計](../surveys/security-governance/2026-cvm-store-confidential-vm-storage.ja.md) — システム論文プレプリントv1。脅威モデル・同期条件・性能を部分確認／再現未実施。
- [AGENTS.md・CLAUDE.mdの実態：公開リポジトリの指示ファイル調査](../surveys/coding-agents/2026-agents-claude-instruction-file-census.ja.md) — 観察研究プレプリントv2。ルート指示ファイルの普及・内容を確認／効果や実利用とは区別。

## 2026-11-07追加：都市AI・量子化・クラウド推論・攻撃評価・研究自動化・3D生成

- [Dream-Cubed：Minecraftのブロック配置を制御して生成する](../surveys/generative-modeling/2026-dream-cubed-minecraft-generation.ja.md) — プレプリントv1。一次本文・公開READMEを確認／画像評価と機能性を区別／再現未実施。

- [MASS：複数エージェントの実行記録から学ぶ再帰的自己改善](../surveys/coding-agents/2026-mass-multi-agent-self-supervision.ja.md) — プレプリントv1。ワークフロー探索と追加学習／出力トークン効率と総費用を区別／再現未実施。

- [The AI Scientist：研究工程から論文作成・自動査読まで](../surveys/coding-agents/2024-sakana-ai-scientist.ja.md) — 研究記事＋対応論文v3。2024年版の工程・評価・限界を部分確認／自動査読と実際の採択を区別／再現未実施。
- [Darwin Gödel Machine：自分のコードを改善するエージェント](../surveys/coding-agents/2025-sakana-darwin-godel-machine.ja.md) — 研究記事＋対応論文v3。固定モデルでのコード自己改善／段階評価と全体評価を区別／再現未実施。
- [AB-MCTS：新しい候補と既存案の改善を配分する探索](../surveys/llm-infrastructure/2025-sakana-adaptive-branching-mcts.ja.md) — 研究記事＋対応論文v5。探索方式を部分確認／Pass@250と最終解選択を区別／再現未実施。

- [NVIDIA：都市サービスでのフィジカルAI・エージェント活用](../surveys/articles/2026-nvidia-cities-physical-agentic-ai.ja.md) — 企業事例記事。本文確認、導入実績と将来計画を区別／独立検証未実施。
- [量子化で変わるコーディングエージェントの解き方](../surveys/coding-agents/2026-quantization-coding-agent-behavior.ja.md) — プレプリント。一次本文・主要表を確認／有意差なしと同等性を区別／再現未実施。
- [LLMs in Cloud：アーキテクチャ・運用制御・推論の総説](../surveys/llm-infrastructure/2026-llms-cloud-architecture-orchestration-survey.ja.md) — 総説プレプリント。方法・主要議論を部分確認／文献選定の不一致を記録／引用性能は未検証。
- [Ignored, Not Refused：低い注入攻撃成功率が隠すもの](../surveys/agent-safety/2026-ignored-not-refused-prompt-injection.ja.md) — プレプリント。一次本文・主要表を確認／攻撃失敗と作業完了を分けて記録／再現未実施。

## 2026-11-06追加：論文・技術記事・方針記事

- [RIVET：複数ターンLLMルーティングの精度と費用](../surveys/llm-infrastructure/2026-rivet-multiturn-llm-routing.ja.md) — 一次資料の主要部分を確認。独立検証・再現未実施。
- [Kubernetes上の自律エージェントを封じ込める多層防御](../surveys/security-governance/2026-kubernetes-autonomous-agent-containment.ja.md) — 一次資料の主要部分を確認。独立検証・再現未実施。
- [OpenAIのLinuxカーネル脆弱性調査パイプライン](../surveys/security-governance/2026-openai-linux-kernel-vulnerability-pipeline.ja.md) — 一次資料の主要部分を確認。独立検証・再現未実施。
- [NVIDIAのメモリー階層とフルスタック共同設計](../surveys/llm-infrastructure/2026-nvidia-memory-full-stack-codesign.ja.md) — 一次資料の主要部分を確認。独立検証・再現未実施。
- [安全性研究タスクでの隠れた性能低下：OpenAIの報告](../surveys/agent-safety/2026-openai-covert-safety-underperformance.ja.md) — 一次資料の主要部分を確認。独立検証・再現未実施。
- [OpenAIの責任あるAI計算拠点に関する約束と政策提案](../surveys/articles/2026-openai-responsible-ai-infrastructure.ja.md) — 一次資料の主要部分を確認。独立検証・再現未実施。


## 2026-11-05：エージェントとクラウド運用

- [I-HITL：人間による承認](../surveys/agent-safety/2026-inalienable-human-approval.ja.md) — 原文主要部分を確認、再現未実施。
- [構造化出力の失敗](../surveys/coding-agents/2026-structured-output-failure.ja.md) — 原文主要部分を確認、再現未実施。
- [AWS製造業MLパイプライン](../surveys/cloud-resilience/2026-manufacturing-ml-event-pipeline.ja.md) — 原文主要部分を確認、再現未実施。
- [ETUDE：ツール更新の盲点](../surveys/agent-safety/2026-tool-update-gap-etude.ja.md) — 原文主要部分を確認、再現未実施。
- [Connection Escrow：外向き通信の保留](../surveys/agent-safety/2026-connection-escrow.ja.md) — 原文主要部分を確認、再現未実施。

## 2026-10-30追加：GitHub開発動向

- [Octoverse 2026：AIエージェントとGitHubの開発動向](../surveys/articles/2026-github-octoverse-agents.ja.md) — 企業レポート。集計の範囲と限界を明記。

## 2026-10-30追加：継続学習

- [Google Sleep：継続学習と記憶の定着](../surveys/llm-infrastructure/2026-google-sleep-continual-learning.ja.md) — 研究記事と元論文を一件として整理。

## 2026-10-30追加：耐量子暗号と時系列予測

- [QERS：IoT通信の耐量子暗号評価](../surveys/security-governance/2026-qers-pqc-iot.ja.md) — ResearchGateの重複URLは1件に統合。一次本文部分確認、矛盾あり。
- [IDOBE：感染症流行予測](../surveys/forecasting/2026-idobe-outbreak-benchmark.ja.md) — 一次v2部分確認。
- [NRIセキュアの指定ブログ](../surveys/security-governance/2026-nri-ai-development-pending.ja.md) — 本文確認待ち。別の公式発表を明確に区別。

## 2026-10-30追加：AIエージェントのセキュリティ

- [INFUSE：間接プロンプトインジェクションの評価](../surveys/agent-safety/2026-arxiv-2610.20776.ja.md)
- [The Innocent Courier：Web取得機能を経由した秘密情報の流出](../surveys/agent-safety/2026-arxiv-2610.01768.ja.md)
- [MCPサーバーのファイル権限と資格情報流出](../surveys/agent-safety/2026-arxiv-2610.22301.ja.md)
- [マルチエージェントでの信頼伝播と権限制御](../surveys/agent-safety/2026-arxiv-2609.17648.ja.md)
- [承認から権限濫用へ：コーディングエージェントの権限拡大](../surveys/agent-safety/2026-arxiv-2610.22987.ja.md)
- [Loopjacking：人の承認と実際の操作のすり替え](../surveys/agent-safety/2026-arxiv-2609.21081.ja.md)
- [OverAct：AIによる不要な個人情報アクセス](../surveys/agent-safety/2026-arxiv-2610.01508.ja.md)
- [CoDeL：攻撃と防御を共進化させるプロンプト注入対策](../surveys/agent-safety/2026-arxiv-2609.34463.ja.md)

4本は転載抄録のみ、1本は一次抄録のみ確認。残り3本は一次HTMLの主要部分を確認。いずれも独立再現なし。

- [危険な3条件（Lethal Trifecta）](../surveys/security-governance/2025-lethal-trifecta.ja.md)
- [OWASP エージェント型アプリケーションの10大リスク](../surveys/security-governance/2025-owasp-agentic-top10.ja.md)
- [Meta：エージェントの Rule of Two](../surveys/security-governance/2025-meta-rule-of-two.ja.md)
- [Google：AIセキュリティの防御戦略](../surveys/security-governance/2025-google-ai-security-frontier.ja.md)
- [CSA：MAESTRO 脅威モデリング](../surveys/security-governance/2025-csa-maestro.ja.md)
- [NVIDIA：Open Agent Safety Platform](../surveys/security-governance/2026-nvidia-open-agent-safety.ja.md)

一次記事を確認。独立検証・再現は未実施。

## 2026-10-29追加

- [AIエージェントは自由な研究を進められるか](../surveys/agent-safety/2026-open-ended-ai-research-shadow-evaluation.ja.md)
- [AI生成Terraformの失敗パターンと防御策](../surveys/cloud-resilience/2026-ai-generated-terraform-guardrails.ja.md)
- [AIエージェントと人による教育対話の行動ラベル付け](../surveys/human-ai-collaboration/2026-coding-agents-behavioral-labeling.ja.md)
- [Anthropicのソース管理再設計：Scion（再確認）](../surveys/coding-agents/2026-anthropic-scion-source-control.ja.md)

## 2026-10-28追加：インフラ・AI統制・エージェント設計と評価

- [自宅サーバー25年の変化：仮想化からAIへ](../surveys/cloud-resilience/2026-home-server-evolution.ja.md) — 個人の経験に基づく技術記事
- [メルカリの全社エージェント活用とAIセキュリティ統制](../surveys/security-governance/2026-mercari-ai-security-governance.ja.md) — 登壇資料（AI×Security Conference 2026）
- [Scion解説：Gitの前提とエージェント規模の開発基盤](../surveys/coding-agents/2026-scion-qiita-design-review.ja.md) — 一次記事を解説する個人の技術記事
- [Check PointとDaybreak：脆弱性調査から防御へ](../surveys/security-governance/2026-check-point-daybreak.ja.md) — 提供元の顧客導入事例
- [ハーネス蒸留でエージェントの周辺設計はどう変わるか](../surveys/coding-agents/2026-harness-distillation-commentary.ja.md) — 研究を論じる技術解説・論説
- [現代AI入門：モデルから思考するシステムへ](../surveys/coding-agents/2026-thinking-systems.ja.md) — IBISチュートリアルの登壇資料
- [知識労働のベンチマークは何を測るべきか](../surveys/human-ai-collaboration/2026-knowledge-work-benchmark-design.ja.md) — プレプリント（評価設計・報告の方法論）
- [tfdrift：IaCドリフトの重要度分類と通知の削減](../surveys/cloud-resilience/2026-tfdrift-severity-taxonomy.ja.md) — デモ論文（本文はIC2E 2026採択版と記載、会場情報は独立未確認）
- [2026年AIエージェント動向：企業導入と業務の再設計](../surveys/human-ai-collaboration/2026-state-of-ai-agents-report.ja.md) — 企業調査レポート（48ページ）

各ノートに3行概要・7行の実務向け解説・確認範囲・限界・未実施の確認案を記録。登壇資料は抽出トランスクリプト中心の部分確認、Anthropicレポートは主要調査部分の確認。tfdriftの検出率の不一致を明記。再現・導入は未実施。

## 2026-10-27追加：Claudeの安全設計と公開時の漏えい対策

- [Claude Duetの安全設計](../surveys/security-governance/2026-claude-duet-safety-privacy-security.ja.md)
- [Claude Codeの記事公開時の漏えい経路](../surveys/security-governance/2026-claude-code-publication-leak-paths.ja.md)

公式記事と個人の実践記事。本文確認／独立検証・再現未実施。

## 2026-10-27追加：Microsoftの大規模コード移行

- [AIエージェントによるコード移行と仕様駆動開発](../surveys/coding-agents/2026-microsoft-agentic-code-modernization.ja.md)：企業技術記事。本文確認／独立検証・再現未実施。

## 2026-10-27追加：Claude Codeのコードレビュー

- [Claude Codeチームのコードレビュー](../surveys/coding-agents/2026-claude-code-review.ja.md)：企業技術記事。一次記事確認、指定のX投稿・PDF本文は未確認／再現未実施。

## 2026-10-27追加：クラウド・DevOpsとScion

- [Cloud Computing & DevOps：2025–2026年の研究動向](../surveys/cloud-resilience/2026-cloud-devops-research-insights.ja.md)
- [Anthropicのソース管理再設計：Scion](../surveys/coding-agents/2026-anthropic-scion-source-control.ja.md)

研究動向報告・企業技術記事として整理。引用論文の個別検証と再現は未実施。

## 2026-10-27追加：企業開示（論文件数の対象外）

- [Anthropic Form S-1](../economics/2026-anthropic-s1.ja.md): SEC索引・表紙を確認。全文・財務表未確認。日英ノートと版特定リンクを保存。

## 2026-10-26追加：シャドーAIと個人情報

- [AIDB記事レビュー：禁止の次の統制](../surveys/security-governance/2026-shadow-ai-ban-pii-governance.ja.md) — 記事と主な参照論文arXiv:2606.00088v1、企業公式発表を区別。実務向け7行を収録。追加の匿名化研究は未精読。

## 2026-10-26追加：実務での読み解き

- [再帰的自己改善（RSI）：証拠の読み分け](../surveys/articles/2026-rsi-evidence-review.ja.md)
- [Agentic Inequality：AIエージェントを使える力の格差](../surveys/security-governance/2025-agentic-inequality.ja.md)
- [SequenceFI：タイミングを指定するマイクロサービス障害注入](../surveys/cloud-resilience/2026-sequencefi.ja.md)
- [Agentic Overconfidence：AIエージェントの自信は成功率と一致するか](../surveys/agent-safety/2026-agentic-overconfidence.ja.md)
- [人とAIの協働で、目標を独立した共有情報として扱う](../surveys/human-ai-collaboration/2026-goals-first-class-abstractions.ja.md)

各ノートに実務向け7行、結論、応用案と限界を記録。RSIは報告書として区別。再現未実施。

## 2026-10-25追加：職場の業務活動と非公式学習

- [生成AI導入と生産性・コミュニケーション活動](../surveys/human-ai-collaboration/2026-genai-workplace-productivity-communication.ja.md)：arXiv:2608.15550v1。Microsoft Researchページ・一次HTML確認／部分読了／再現未実施。
- [日常の人・LLM対話における非公式学習](../surveys/human-ai-collaboration/2026-informal-learning-human-llm.ja.md)：arXiv:2607.17643v2。一次HTML・PDFの要旨と版・公開コードREADME確認／部分読了／コード未実行。

2本とも英語版、批判的比較、未実施の確認計画を用意。操作数と対話への関与を、生産性や学習成果そのものと区別する。

## 2026-10-25追加：構成・検証・報酬の健全性

- [サブエージェント統合](../surveys/coding-agents/2026-fold-subagents-main-loop.ja.md)：技術記事（2026-10-22）。本文確認／キット未実行。
- [マルチクラウド・セキュリティ設計](../surveys/security-governance/2026-multi-cloud-security-architecture.ja.md)：学術誌掲載論文（2026-09-24）。出版元PDF確認／定量的証拠の記述不足。
- [Neuro-Formal Verification](../surveys/coding-agents/2026-neuro-formal-verification.ja.md)：プレプリント（v1、2026-08-21）。一次本文の方法・結果確認／部分読了。
- [報酬ハッキングとミスアラインメント](../surveys/agent-safety/2025-reward-hacking-emergent-misalignment.ja.md)：2025年のプレプリントと紹介記事。一次PDFの一部確認／部分読了。一論文として計上。

4件とも英語版・関連研究との比較・確認計画を用意。再現実験・活用の採用は未実施。

## 2026年10月：Anthropicの形式検証・自己複製AI（研究記事）

- [LLMによる形式的ソフトウェア検証](../surveys/coding-agents/2026-anthropic-formal-verification.ja.md)
- [データセンター外の自己複製AI](../surveys/agent-safety/2026-anthropic-self-replicating-ai.ja.md)

2026-10-24 JST追加。研究記事として学術論文と区別。確認範囲・限界・関連研究・未実施の確認計画は各ノートに記載。

## 2025–2026年：追加した論文サーベイ

- [Raw-RAGとエージェント記憶の比較](../surveys/llm-infrastructure/2026-raw-rag-agentic-memory.ja.md) — [arXiv:2610.30755v1](https://arxiv.org/html/2610.30755v1)。一次本文・付録の一部を確認／部分読了／コード・再現未検証。
- [Cache Engineering for Agents](../surveys/llm-infrastructure/2026-cache-engineering-for-agents.ja.md) — [arXiv:2610.28577v1](https://arxiv.org/html/2610.28577v1)。主要節・付録を部分読了／再現未実施。
- [生成AIと知識労働者の批判的思考](../surveys/articles/2025-ai-critical-thinking-knowledge-workers.ja.md) — [CHI 2025](https://doi.org/10.1145/3706598.3713778)。仕事・労働研究の学術論文。方法・結果・限界を部分読了／再現未実施。
- [Adaptive Ephemeral Chaos Infrastructure](../surveys/cloud-resilience/2026-adaptive-ephemeral-chaos-infrastructure.ja.md) — [出版社PDF](https://ijetcsit.org/index.php/ijetcsit/article/view/654/593)。本文確認済み／第8節は将来評価案・実測なし／コード・再現未検証。

状態：既存の二次記事seedは一次論文の識別待ち。読書状態は論文別に記録する。Astra・SWE-Journey・FlowAgent・GitInjectは一次本文（FlowAgentは一次PDF）確認済み、SWE-Journeyは部分読了（再現・実装は未実施）。活用案を実施済みの成果と扱いません。

| 二次記事seed | 関心・活用案 | 一次論文／読了／実装 |
|---|---|---|
| https://ai-data-base.com/timeline/read/125022 | 工数予測シミュレーションへの活用案 | 識別待ち／未確認／未確認 |
| https://ai-data-base.com/timeline/read/127145 | Qwenによる独立レビュー・A100への適用案 | 識別待ち／未確認／未確認 |
| https://ai-data-base.com/timeline/read/122219 | 内容理解・解説の対象 | 識別待ち／未確認／未確認 |

## サーベイ論文集 v2

- **[サーベイ論文集（テーマ別索引）](../surveys/README.ja.md)**
- [非承認OSSサプライチェーン攻撃評価（GPT-6 Astra）](../surveys/agent-safety/2026-unsanctioned-supply-chain-attacks.ja.md) — arXiv:2609.38415。一次本文確認／追試未実施。

## 2026年9〜10月：AIエージェント攻撃とおとり

- [おとり・偽の証拠による探索誘導とLLM本番系の保護（詳細メモ）](../surveys/deception-defense/legacy/2026-ai-agent-honeypot-deception.ja.md)
- **[AgentLSD — テンプレート準拠の個別メモ](../surveys/deception-defense/2026-agentlsd.ja.md)**（2026-09-16）：偽の手掛かりでAIの探索ターン・推論トークンが増えるかを評価。一次要旨確認済み／再現未実施。[一次論文](https://arxiv.org/abs/2609.19140)
- **[HoneyRoute — テンプレート準拠の個別メモ](../surveys/deception-defense/2026-honeyroute.ja.md)**（2026-09-08）：不正なLLMリクエストをおとりモデルへ分岐し本番側を保護。一次要旨確認済み／再現未実施。[一次論文](https://arxiv.org/abs/2609.08306)
- **元記事**：[AIDB 134139](https://ai-data-base.com/timeline/read/134139)

追加時には、一次URL・書誌情報・読書状態・問い・手法・限界・比較・再現案・活用状態・公開証拠を分けて記録する。

## 2026年10月：コーディング支援と協働

- [SWE-Journey — 長期・対話型コーディング支援の評価](../surveys/coding-agents/2026-swe-journey.ja.md) — [arXiv:2610.11559v1](https://arxiv.org/abs/2610.11559v1)。一次本文確認済み／部分読了／再現・実装未実施。受入条件・検証記録への活用は提案。紹介元[AIDB 134413](https://ai-data-base.com/timeline/read/134413)は取得できず、本文を根拠に記録。
- [FlowAgent — 提出前テスト失敗の低遅延エージェント修復](../surveys/coding-agents/2026-flowagent.ja.md) — [arXiv:2610.07289v1](https://arxiv.org/abs/2610.07289v1)。一次PDF確認済み／再現未実施（データ非公開）。作業委任の運用4点は採用済みだが効果未検証。紹介記事[AIDB 133569](https://ai-data-base.com/timeline/read/133569)は全文未読で、根拠は論文のみ。

## 2026年6月：CI/CDのAIエージェント防御

- [GitInject — AI搭載CI/CDへの実環境プロンプトインジェクション評価](../surveys/agent-safety/2026-gitinject.ja.md) — [arXiv:2606.09935v1](https://arxiv.org/abs/2606.09935v1)。一次HTML通読／再現・PDF照合・コード確認は未実施。試した構成の結果で、全モデルへの一般化ではない。表と本文の不一致は未解決のまま記録。活用案は提案のみ。

## 2026年4月：暗号アジリティ・PQC移行の評価

- [CAMMの実用評価](../surveys/security-governance/2026-camm-practical-evaluation.ja.md) — [arXiv:2604.12428v1](https://arxiv.org/abs/2604.12428v1)、2026-04-14。一次PDF本文確認済み／再現未実施。PQCラボへの適用は改善提案のみ。

## English index

- [CAMM: practical evaluation of crypto-agility maturity](../surveys/security-governance/2026-camm-practical-evaluation.ja.md) — primary PDF reviewed; no reproduction or new implementation.
- [Survey collection](../surveys/README.ja.md) — paper records with individual reading status.
- [FlowAgent: pre-submit test repair at Google](../surveys/coding-agents/2026-flowagent.ja.md) — primary PDF checked; no reproduction; adopted practices unverified.
- [GitInject: prompt injection in AI-powered CI/CD](../surveys/agent-safety/2026-gitinject.ja.md) — primary HTML read; no reproduction; kept as a defensive survey with unresolved text/table inconsistencies.
- [SWE-Journey: evaluation and proposed acceptance workflow](../surveys/coding-agents/2026-swe-journey.ja.md) — primary text checked, partially read; no reproduction or implementation.

## 参考文献候補：量子アニーリングによる暗号解析

- [D-Wave AdvantageとRSA整数分解](reference-candidates/2024-dwave-annealing-rsa.ja.md) — [紹介記事](https://gigazine.net/news/20241015-rsa-encryption-quantum-computer/)が示す[一次PDF](http://cjc.ict.ac.cn/online/onlinepaper/wc-202458160402.pdf)は取得失敗。本文未読・書誌未確定・追試未実施。実用RSA解読や量子優位の証明として扱わず、既存サーベイ7件と分けて管理します。

## 2026年3〜5月：反復開発とコード品質

- [SlopCodeBench — 反復開発におけるAI生成コードの品質劣化](../surveys/coding-agents/2026-slopcodebench.ja.md): [arXiv:2603.24755v2](https://arxiv.org/abs/2603.24755v2). 一次PDF本文・主要表・実行条件確認済み。原文の不整合、SWE-Journeyとの比較、未実施の検証案を記録。再現・実装は未実施。

## 2026年10月：Black Hat参加記事

- [Black Hat USA 2026 — NRIセキュア記事レビュー](../surveys/articles/2026-black-hat-usa-nri-secure.ja.md): 5セッションの要約、一次資料の確認範囲、企業向け検討案。記事本文確認済み／再現・実装未実施。学術論文件数には含めない。 [原記事](https://www.nri-secure.co.jp/blog/black-hat-usa-2026)

## 2026年10月：OpenAIの自社調査記事

- [Research acceleration: The view inside OpenAI — 調査記事の読書記録](../surveys/articles/2026-10-21-openai-research-acceleration.ja.md)（記録日2026-10-21 JST）：筆者の感想を別節に分けた記事の読書記録。学術論文の件数には含めない。

## 本文確認待ち（2026-10-29 UTC）

- [Wiz：The Rise of Agentic Attacks](../surveys/agent-safety/2026-wiz-agentic-attacks-pending.ja.md) — 指定URLを登録。本文・題名未確認。

## 2026-10-31追加（日本時間）

- [エージェントの構造的テスト](../surveys/agent-safety/2026-agent-workflow-structural-testing.ja.md) — 一次資料の主要部分確認、集計値の不一致あり、再現未実施。
- [エージェントの監査証拠ブラックボックス](../surveys/security-governance/2026-agentic-evidence-black-box.ja.md) — 設計提案、実証なし。
- [ECB講演：一次資料確認待ち](../economics/2026-ecb-ai-adoption-pending.ja.md) — 指定ページ未取得、未読。

## 2026-11-01追加（日本時間）

- [OSSへのAI貢献とガバナンス](../surveys/security-governance/2026-oss-machine-contributor-governance.ja.md) — 6組織の方針比較、独立再現未実施。
- [自律ML開発と簡素なハーネス](../surveys/coding-agents/2026-ml-engineering-minimal-harness.ja.md) — ベンチマーク実験、再現未実施。

- [Evolving Agent Teams：停滞に応じたチーム再編](../surveys/coding-agents/2026-evolving-agent-teams.ja.md) — プレプリント、一次資料主要部分確認、記述の不一致あり、再現未実施。

## 2026-11-02追加（日本時間）

- [RecursiveMAS](../surveys/llm-infrastructure/2026-recursive-multi-agent-systems.ja.md) — 紹介記事と論文は同一研究、v2主要部分確認。
- [好奇心・メタ認知とAI時代の学習](../surveys/human-ai-collaboration/2026-curiosity-metacognition-ai-learning.ja.md) — 文献統合の章、引用研究の独立確認未実施。
- [CTFusion](../surveys/agent-safety/2026-ctfusion-live-ctf-evaluation.ja.md) — v2主要部分確認、不一致を記録、再現未実施。

## 2026-11-03追加（日本時間）

- [AutoHarness](../surveys/coding-agents/2026-autoharness-code-synthesis.ja.md) — 一次資料主要部分確認、有限のゲーム評価、再現未実施。
- [ツール呼び出し攻撃評価](../surveys/agent-safety/2025-tool-invocation-coding-agent-redteam.ja.md) — v6主要部分確認、不一致あり、再現未実施。
- [Google／MandiantのLLMJacking報告](../surveys/security-governance/2026-google-llmjacking-cloud-resources.ja.md) — 企業の事例報告、公式検索結果本文を部分確認。

## 2026-11-04追加・再確認（日本時間）

- [AIエージェントの3本柱](../surveys/security-governance/2026-three-pillar-agent-oversight.ja.md) — 概念枠組み。
- [AIエージェントによる自由な研究](../surveys/agent-safety/2026-open-ended-ai-research-shadow-evaluation.ja.md) — 既存v2ノートを再確認、重複登録なし。
- [攻撃への露出と危険行動の監視評価](../surveys/agent-safety/2026-latent-monitor-exposure-commitment.ja.md) — 一次資料主要部分確認。
- [量子安全暗号のサーベイ](../surveys/security-governance/2026-quantum-safe-mechanisms-survey.ja.md) — 一次資料主要部分確認、独立検証未実施。
- [自律AIエージェントとCTFの再評価](../surveys/agent-safety/2026-autonomous-agents-ctf-second-look.ja.md) — 一次資料主要部分確認、試行回数に差あり。
