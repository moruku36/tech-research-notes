**日本語** | [English](README.md)

# LLM推論基盤と費用対効果

LLM推論のハードウェア選択、スケジューリング、KVキャッシュ制御、長期記憶検索。


## 2027-01-02追加

- [Sakana Marlinの長時間ジョブで「異常ゼロ」と「監視停止」を見分ける](2026-marlin-observability.ja.md) — 検知器の健全性、本文を保存しない完了判定、AI Gateway移行時の切り戻しを整理する。

## 2027-01-01追加

- [CoPackでローカルエージェントの作業メモリとKVキャッシュを融通する](2026-copack-elastic-memory.ja.md) — DGX Sparkの実験から、ディスク読み出しの削減が処理時間の短縮に直結しない理由を読む。

## 2026-12-31追加

- [Castはどのエージェントを同じ推論サーバーに載せるか](2026-cast-serving.ja.md) — 再利用までの時間と入力処理が生成を遅らせる影響から、エージェントの配置を考える。

## 2026-12-29追加

- [Amazon Bedrock Managed Agents for OpenAIで請求書の照合と支払い権限を分ける](2026-bedrock-managed-agents-openai.ja.md) — Codexの実行ループ、顧客側のツール、セッションへのアクセスとデータ保持を確認する。

## 2026-12-28追加

- [ノートPCで動く公開モデルと最先端の差は平均11.2カ月、直近では16.2カ月](2026-epoch-laptop-eci-gap.ja.md) — Epoch AIの公開表から傾向線を再計算し、コード作成と検索なしの知識問題で差がどう変わるかを読む。
- [Caleで同じ規模のモデルに異なる得意分野を持たせる](2026-cale-specialists.ja.md) — 数学と正規表現・SQLの実験から、残すニューロンの選び方と他分野への影響を読む。
- [Caleの初期3B推論モデルを配布ファイルから確認する](2026-cale-3b-core.ja.md) — 指定コミットの重みの型と要素数を確認し、Apple M5での速度とコード課題の成績を区別する。

## 2026-12-27追加

- [常時稼働エージェントが承認を待つ間に別の仕事を進める仕組み](2026-anthropic-always-on-agents.ja.md) — Anthropicの設計例から、イベントの受け付け、記憶、承認後の再開、通知の分担を読む。

## 2026-12-26追加

- [オープンウェイトモデルを外部APIと手元のPCで試すときの比較軸](2026-abalashov-open-models-intro.ja.md) — abalashovの入門記事。OpenCodeの役割、OpenRouterの接続先、LM Studioでオフラインにできる範囲を整理する。

## 2026-12-25追加

- [MemoraX W1で長期記憶に残す情報量と回答品質を比べる](2026-memorax-w1-memory-writers.ja.md) — 訂正を追記する設計と、内部600問で記憶の出力を52.1%減らしたときの回答品質を確認する。

## 2026-12-23追加

- [Google Cloudの12月のAI基盤更新とGKEの100万環境起動試験](2026-google-cloud-december-ai-infrastructure.ja.md) — 一時DBでの一斉起動と、状態を永続化する模擬強化学習の待ち時間を区別する。

## 2026-12-21追加

- [Framesで管理するプロンプトキャッシュの再利用と書き込み費](2026-frames-agent-prompt-cache.ja.md) — arXiv v2。約20万回の呼び出しの観測、初回入力費の再計算、有効期間と週間費用の試算。

## 2026-12-19追加

- [Gemini Heliumの提供条件と費用対効果](2026-google-gemini-helium.ja.md) — Googleの発表、APIガイド、価格表、外部評価。思考レベル、キャッシュ、処理費用、提供範囲。

## 2026-12-18追加

- [NVIDIA Auto-Ontologyで分析エージェントに業務定義を渡す](2026-nvidia-auto-ontology.ja.md) — NVIDIAの実装・評価ツール、Apache Ossie、公開順位表。業務定義、SQL検証、評価条件。

## 2026-12-17追加

- [Anthropic公式Rust SDKの公開ベータと導入時の確認点](2026-anthropic-rust-sdk-beta.ja.md) — 公開告知、v0.1.0ソース、公式資料。crateの移管、ストリーミングの失敗、再試行、クラウド接続経路。

## 2026-12-16追加

- [AWS Deep Insightの本番向けハーネスと計測範囲](2026-aws-deep-insight-production-harness.ja.md) — AWSの事例、サンプル、AgentCoreのクォータ。実行環境の分離、成果物の保存、1セッションの計測。

## 2026-12-15追加

- [AWS AgentCore Continuous Insightsで繰り返す失敗を追う](2026-aws-agentcore-continuous-insights.ja.md) — AWSの実演と開発者ガイド。サンプリング、ID、失敗分類ごとの件数。
- [AWS re:Invent 2026──エージェント群の費用観測と制御](2026-aws-reinvent-agent-fleet-cost-controls.ja.md) — AWS総括と個別発表。予算による遮断、費用推計、隔離の適用範囲。
- [DeepSeek V4.1 Flash 1214──API名を維持したモデル更新](2026-deepseek-flash-1214.ja.md) — DeepSeekの更新ログとモデルカード。API名、ベンチマークの条件、コンピューター操作。
- [NVIDIAが提案する、モデルが進化しても残る投資先](2026-nvidia-specialized-model-investment.ja.md) — NVIDIA・Shopify・Glean。業務評価、特化モデルへの振り分け、推論提供費の比較。

## 2026-12-14追加

- [Ontology Pipeline──オントロジーをどこから作り始めるか](2026-ogawa-ontology-pipeline.ja.md) — 小川氏の読書ガイドとTalisman氏のStudio。統制語彙、形式化、サンプルグラフで確認した範囲。
- [Interlat──潜在表現の通信で何が速くなったか](2026-interlat-latent-agent-communication.ja.md) — ACL 2026。メッセージ生成時間、ALFWorldの成功率、運用への適用範囲。
- [AWSとNVIDIA DAQIRI──実験データをエッジとクラウドで処理する実証](2026-aws-daqiri-edge-cloud-lab.ja.md) — AWSのサンプル・実行ログとNVIDIAの計測。合成データの振り分け、モデル更新、受信と推論の性能差。
- [Google Cloudのエージェント配置3方式とAX v0.4の実証範囲](2026-google-cloud-agent-topologies.ja.md) — Google Cloudの設計ガイドとAXプレビューの実行例。推論ループの置き場所、信頼境界、クラスタ間で移せるもの。

## 2026-12-13追加

- [EWCは壊滅的忘却をどこまで抑えられるか](2017-kirkpatrick-elastic-weight-consolidation.ja.md) — arXiv v2と後続比較。Fisher情報行列の対角近似、画素置換MNISTとAtari、タスク増分とクラス増分の違い。
- [EviMAD──誤った多数意見を証拠の集約でどこまで覆せるか](2026-evimad-evidential-agent-debate.ja.md) — arXiv v1。選択式課題の正答率、誤った多数意見からの回復、審判モデルへの依存、トークン使用量。

## 2026-12-11追加

- [統合メモリでのExpert Tiering──188 GBのMoEを128 GB機で動かす](2026-expert-tiering-unified-memory.ja.md) — arXiv v1と補足資料。エキスパートの単一コピー配置、デコード速度、出力一致の範囲。
- [OpenAI Responses APIのCompaction──引き継がれる状態と引き継ぎ直す設定](2026-openai-responses-compaction.ja.md) — OpenAI公式ガイドとAPIリファレンス。3方式の違い、設定・ツールの継続、出力の再利用。
- [Agent Management Science──エージェントの編成で何が変わるか](2026-asri-agent-management-science.ja.md) — ASRIの研究記事と公開補足。独立探索、協調による誤答の一致、費用と再評価の限界。

## 2026-12-09追加

- [Network of Theseus──モデル構造の変換と推論効率の実測範囲](2026-mit-network-of-theseus.ja.md) — MIT Newsと論文v2。段階的な構造変換、精度差の比較条件、GPU遅延の実測と省電力の未検証。
- [OpenRouter年次報告2026に見るエージェント型の利用と実効単価](2026-openrouter-state-of-ai-usage-cost.ja.md) — プラットフォーム報告と図表データ。キー分類、キャッシュ入力、有償支出、集計範囲。

## 2026-12-08追加

- [Hatcheryの原ログ検索によるエージェント記憶](2026-hatchery-agent-memory-event-logs.ja.md) — Hatcheryの評価報告。必要時の原ログ検索、モデルによるwikiの効果の違い、評価範囲。

## 2026-12-07追加

- [DeepSeek API料金とOpenRouterの表示先切り替え](2026-deepseek-api-pricing-openrouter-provider-switches.ja.md) — i10Xの記事と公式資料。表示先の切り替え、直販の時間帯別料金、入出力別の費用。

## 2026-12-06追加

- [PHOTONによる省メモリーな階層型言語生成](2026-photon-hierarchical-generation.ja.md) — arXiv v2。階層型KVキャッシュ、再帰生成、品質評価の範囲。
- [AlloyDB ScaNN索引の自動ベクトル圧縮](2026-alloydb-scann-automatic-vector-compression.ja.md) — Google Cloudの技術記事と公式文書。PCA、SQ8、再ランキング、圧縮比の範囲。
- [LLM生成推論の適応的な実行計画](2026-adaptive-optimizer-generative-inference.ja.md) — arXiv v1。論理計画と物理計画、KVキャッシュの精度と配置、生成中の再計画。

## 2026-12-05追加

- [Microsoft CatapultによるBingランキングのFPGA高速化](2014-microsoft-catapult-bing-fpga-ranking.ja.md) — Qiitaの解説とISCA 2014原論文。ランキングの処理範囲、p95遅延と処理量、障害時の再構成。
- [GKEの5,000ノードまでのセルフサービス拡張](2026-gke-self-service-5000-node-scaling.ja.md) — Google Cloudの発表と公式文書。構成要件、制御プレーン、ノードがReadyになるまでの時間。

## 2026-12-04追加

- [NVIDIAとSpaceXの軌道上計算基盤Kyber Galaxy](2026-nvidia-spacex-kyber-galaxy-orbital-computing.ja.md) — 報道とNVIDIA公式資料。衛星向け構成、放熱、2027年の打ち上げ計画。

## 2026-12-03追加

- [Claude Managed Agents for Amazon Bedrockの実行境界とプレビュー制約](2026-anthropic-claude-managed-agents-bedrock-preview.ja.md) — Anthropic・AWSの公式資料。データの所在、実行環境、IAM、保持期間。
- [AWS上でのClaudeの提供形態とAWS AI Factories](2026-anthropic-claude-aws-deployment-options.ja.md) — AnthropicとAmazonの発表。処理主体、オンプレミス推論、監視機能の適用範囲。
- [AWS re:Invent 2026のエージェント向けデータ基盤](2026-aws-reinvent-agent-data-foundation.ja.md) — AWS公式の発表まとめ。AuroraとS3 Tables、DuckDB版Athena、AWS Contextの提供条件。
- [UltraSimによるAIクラスタのGPU上のパケット単位シミュレーション](2026-ultrasim-gpu-packet-level-cluster-simulation.ja.md) — arXiv v1。学習・推論の通信トレース、実行時間、シミュレータ間と実機の比較。

## 2026-12-02追加

- [地球観測エージェント向けのNVIDIA GeoNeMo](2026-nvidia-geonemo-earth-observation.ja.md) — NVIDIAとOvertureの発表。ツールの構成、地上・軌道上での用途、地図の出典。
- [AWS re:Invent 2026で発表されたエージェントの基盤と統制](2026-aws-reinvent-agent-infrastructure.ja.md) — AWS公式の発表まとめ。モデル選択、実行時の権限、運用、タスク全体の性能。

## 2026-12-01追加

- [Google Agent Retrievalのマネージド取り込みと出典位置付き検索](2026-google-agent-retrieval-searchdocuments.ja.md) — Google公式記事とAPI文書。自動解析、ハイブリッド検索、出典の位置情報。

## 2026-11-29追加

- [MCPで実行中の離散要素シミュレーションを観測・操作する](2026-mcp-live-discrete-element-simulation.ja.md) — arXiv v1。PFC・YADEとの接続、校正の許容誤差、評価範囲。

## 2026-11-28追加

- [TimeTravelContainerで状態を保持したツールセッションを分岐する](2026-timetravelcontainer-live-forking.ja.md) — arXiv v1。コピーオンライト、複製完了までの時間、固定EDA処理での比較。

## 2026-11-27追加

- [ModelLess：待機中のGPUを推論サービス間で融通する](2026-modelless-shared-gpu-inference.ja.md) — 技術報告v1。休止・復帰、ログ再生の貸出容量、オンライン推論の末尾遅延。

## 2026-11-26追加

- [TideSand：計測の再現性を保ちながらサンドボックス資源を共有する](2026-tidesand-sandbox-multiplexing.ja.md) — プレプリントv1。ツール呼び出しの忠実度、処理量、ベンチマークの再実行。

## 2026-11-25追加

- [DeepCrossAttention：Transformerの過去層から特徴を選ぶ残差接続](2025-deepcrossattention-transformer-residuals.ja.md) — Google Research記事とICML 2025論文。到達時間、ステップ数、過去層を参照するコスト。
[AlloyDB Omni：SQLからローカルで稼働するモデルを呼び出す](2026-google-alloydb-omni-local-models.ja.md) — Google Cloudの構成例。SQLによるローカル生成、モデルのホスト、データの通り道の確認。

## 2026-11-24追加

- [AdaOffload：CPU・GPUの実行分担を調整するMoE推論](2026-adaoffload-multi-gpu-moe.ja.md) — プレプリントv1。エキスパートの実行先、同条件の比較、リクエストごとの速度指標。

## 2026-11-23追加

- [Envoyによるエージェント通信：トークン予算・モデル経路・MCP](2026-google-cloud-envoy-agentic-stack.ja.md) — Google Cloudの構成解説。トークン計量、キャッシュを考慮した経路選択、外部ポリシーの範囲。

## 2026-11-22追加

- [Inkling 2 Mini：中間層を反復する推論とローカル実行](2026-thinking-machines-inkling-2-mini.ja.md) — 提供元の発表とモデルカード。中間層の反復、ローカル実行のメモリ条件、監視評価の範囲を確認。

## 2026-11-21追加

- [再帰型言語モデルのハーネスと合成的汎化](2026-rlm-harness-compositional-generalization.ja.md) — プレプリントv1。長さと解法の転移、代理環境での学習、表4・5の得点とトークン数を確認。

## 2026-11-20追加

- [Attention Is All You Need：Transformerの原著](2017-attention-is-all-you-need.ja.md) — NeurIPS 2017論文。注意機構、学習条件、英仏BLEUの記載差を確認。

## 2026-11-19追加

- [Azure Cobalt 200 VMのワークロード性能と提供範囲](2026-azure-cobalt-200-vm-workload-performance.ja.md) — 公式発表。提供リージョンとベンダーによるワークロード比較を確認。
- [Nemotron-Labs-Sigmaの連続拡散とデコード速度](2026-nemotron-labs-sigma-continuous-diffusion.ja.md) — プレプリントv2。少ステップ蒸留、GB200での実測スループット、比較条件を確認。

## 2026-11-18追加

- [企業手順を実行するエージェント：費用対成功率と記述の不整合](2026-enterprise-sop-agent-architecture-cost.ja.md) — プレプリントv1。模擬ツールでの比較と、本文・結論・採点の不整合を記録。

## 2026-11-17追加

- [QD-Rec：推薦の理由を進化させ、多様な選択肢を残す](2026-sakana-qd-rec-open-ended-recommendation.ja.md) — プレプリントv2・公式技術解説。推薦アーカイブ、採点の再利用、条件ごとの違い、公開コードのモデル差を確認。

## 2026-11-16追加

- [WorkflowArena：エージェントが作る実行手順の評価](2026-workflowarena-executable-orchestration.ja.md) — プレプリントv1。統合成果物の受入・領域平均・移植の統制条件と限界を確認。
- [エージェント記憶：履歴の再読から現在状態の維持へ](2026-agent-memory-rate-limited-filtering.ja.md) — プレプリントv1。決定的更新・読取モデル依存の限界・合成課題の範囲を確認。

## 2026-11-15追加

- [TRINITY：モデルと役割の選択を学ぶ](2025-trinity-evolved-coordinator.ja.md) — プレプリントv3。役割選択と評価範囲を確認。
- [Conductor：自然言語による協調の学習](2025-conductor-natural-language-orchestration.ja.md) — プレプリントv5。手順表現と学習方法を確認。
- [Fugu：製品報告と基礎研究の照合](2026-fugu-orchestration-report-review.ja.md) — 二次記事。構成を一次報告と照合。
- [Unsloth Qwen3.8：量子化とローカル実行](2026-unsloth-qwen38-local-inference.ja.md) — 提供元ガイド。27Bの範囲とメモリ単位を確認。
- [DGX Station 2台でのGLM-5.3：容量と同時実行](2026-glm53-two-dgx-stations.ja.md) — 提供元手順記事。全体スループットと遅延を確認。

## 2026-11-13追加

- [エージェントの協調構成とタスクの適合](2025-scaling-agent-systems.ja.md) — プレプリントv3。協調構成の結果と評価範囲を確認。
- [DLiteによる履歴を持たない投機的デコーディング](2026-dlite-history-free-speculation.ja.md) — プレプリントv1。構成と推論指標を確認。

## 2026-11-12追加・再確認

- [EC2-Benchによる端末・クラウド協調エージェントの評価](2026-ec2-bench-edge-cloud-agents.ja.md) — プレプリントv2。課題の選定と露出指標を確認。
- [HARPの選好推定・撤回済みプレプリント](2026-harp-preference-inference-withdrawn.ja.md) — v2で撤回。旧v1を履歴資料として確認。
- [RIVETルーティング・v2再確認](2026-rivet-multiturn-llm-routing.ja.md) — 既存ノートを再確認。新規論文としての重複登録なし。

## 2026-11-11追加

- [ShatteredによるLLM自前運用とAPIの費用比較](2026-shattered-self-hosted-llm-vs-api.ja.md) — 編集記事。仮定を置いた費用試算。

## 2026-11-10追加

- [Cloud Pathways GA：複数スライスのML実行ランタイム](2026-google-cloud-pathways-ga.ja.md) — 一次資料を部分確認、再現未実施。
- [GKE dynamic slicing：TPUの資源形状と障害復旧](2026-google-gke-dynamic-slicing.ja.md) — 一次資料を部分確認、再現未実施。
- [TPU Sync：KVキャッシュとモデル重みの転送](2026-google-tpu-sync.ja.md) — 一次資料を部分確認、再現未実施。
- [Nexus：クラウド・エッジ・端末をまたぐ実行と権限](2026-nexus-cloud-edge-execution.ja.md) — 一次資料を部分確認、再現未実施。
- [Let Them Sleep：RSPMの記憶整理と削りすぎの問題](2026-rspm-self-pruning-memory.ja.md) — 一次資料を部分確認、再現未実施。
- [Do agents need to sleep?：記憶整理をめぐる検証可能な仮説](2026-do-agents-need-sleep.ja.md) — 一次資料を部分確認、再現未実施。

## 2026-11-09追加

- [OpenClaw Dreaming：根拠付きの外部記憶を整理・昇格する](2026-openclaw-dreaming-memory-consolidation.ja.md) — 公式製品文書。外部記憶の段階・由来・書き換え検証を確認／コード・実動作未検証。

## 2026-11-08追加

- [Anthropic：エージェント記憶を構成する四つの層](2026-anthropic-agent-memory-components.ja.md) — 企業技術記事。外部記憶・検索・wikiの事例を確認／回答時の節約と準備費用を区別／再現未実施。

## 2026-11-07追加

- [AB-MCTS：新しい候補と既存案の改善を配分する探索](2025-sakana-adaptive-branching-mcts.ja.md) — 研究記事＋対応論文v5。探索方式を部分確認／Pass@250と最終解選択を区別／再現未実施。

- [LLMs in Cloud：アーキテクチャ・運用制御・推論の総説](2026-llms-cloud-architecture-orchestration-survey.ja.md) — 総説プレプリント。方法・主要議論を部分確認／文献選定の不一致を記録／引用性能は未検証。

## 2026-11-06追加

- [RIVET：複数ターンLLMルーティングの精度と費用](2026-rivet-multiturn-llm-routing.ja.md) — 一次資料の主要部分を確認。再現・独立検証は未実施。
- [NVIDIAのメモリー階層とフルスタック共同設計](2026-nvidia-memory-full-stack-codesign.ja.md) — 一次資料の主要部分を確認。再現・独立検証は未実施。

- [Demystifying Cost-Efficiency in LLM Serving over Heterogeneous GPUs](2025-heterogeneous-gpu-llm-serving.ja.md)（[arXiv:2502.00722](https://arxiv.org/abs/2502.00722)、v2、2025）— 6種類のGPUの計測と、価格予算のもとでGPU構成・配置・負荷割り当てを決めるMILPスケジューラ。部分読了（§4.2の途中まで）／会場未確認／再現未実施。

- [Cache Engineering for Agents](2026-cache-engineering-for-agents.ja.md)（[arXiv:2610.28577v1](https://arxiv.org/html/2610.28577v1)、2026）— エージェントのKVキャッシュを直接制御する研究。本文主要節・付録を部分読了／コード・再現未実施。

- [Raw-RAGとエージェント記憶の比較](2026-raw-rag-agentic-memory.ja.md)（[arXiv:2610.30755v1](https://arxiv.org/html/2610.30755v1)、2026）— 原履歴検索と複雑な記憶管理の比較。一次本文・付録の一部を確認／部分読了／コード・再現未検証。

- [Google Sleep：継続学習と記憶の定着](2026-google-sleep-continual-learning.ja.md) — Google記事と元論文を部分確認、再現未実施。

[サーベイ索引](../README.ja.md) | [リポジトリREADME](../../README.ja.md)

- [RecursiveMAS：潜在表現によるエージェント協調](2026-recursive-multi-agent-systems.ja.md) — 紹介記事と論文を1研究に整理、v2主要部分確認、再現未実施。
