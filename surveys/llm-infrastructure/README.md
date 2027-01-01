**English** | [日本語](README.ja.md)

# LLM serving infrastructure and cost-efficiency

Hardware choices, scheduling, KV cache control, and long-term memory retrieval.


## Added 2027-01-02

- [How Sakana Marlin distinguishes zero stuck jobs from a stopped detector](2026-marlin-observability.md) — Monitor the detector, check completion without storing content and preserve a fallback during gateway migration.

## Added 2027-01-01

- [How CoPack shares unified memory between local agent sandboxes and KV cache](2026-copack-elastic-memory.md) — A DGX Spark experiment shows why fewer logical disk reads may still mean longer jobs.

## Added 2026-12-31

- [How Cast chooses which agents share an inference replica](2026-cast-serving.md) — Use time between calls and interference between input processing and generation to evaluate agent placement.

## Added 2026-12-29

- [Separating invoice checks from payment authority in Bedrock Managed Agents for OpenAI](2026-bedrock-managed-agents-openai.md) — Trace the Codex loop, customer tools, session access and retention through an invoice correction.

## Added 2026-12-28

- [Laptop-sized open models trail by 11.2 months on average and 16.2 months at the end of 2026](2026-epoch-laptop-eci-gap.md) — Refit Epoch AI’s published trends and examine how coding and offline recall differ.
- [How Cale selects different specialists at the same model size](2026-cale-specialists.md) — Compare math and regex/SQL performance when different traces determine which neurons survive.
- [Inspecting Cale’s early 3B reasoning checkpoint](2026-cale-3b-core.md) — Check tensor types and counts at the supplied revision and distinguish M5 throughput from coding results.

## Added 2026-12-27

- [How an always-on agent can keep working while it waits for approval](2026-anthropic-always-on-agents.md) — Trace event intake, memory, approval and delivery through Anthropic’s design for short runs.

## Added 2026-12-26

- [Comparing open-weight models on hosted APIs and local hardware](2026-abalashov-open-models-intro.md) — A reading of abalashov’s primer covering OpenCode, OpenRouter routing and the scope of offline inference in LM Studio.

## Added 2026-12-25

- [Balancing long-term memory size and answer quality with MemoraX W1](2026-memorax-w1-memory-writers.md) — How writers append corrections and what happened to QA scores when memory output fell by 52.1% on 600 internal questions.

## Added 2026-12-23

- [Google Cloud’s December AI infrastructure update and the million-sandbox GKE test](2026-google-cloud-december-ai-infrastructure.md) — Separate burst launches with ephemeral storage from latency under simulated reinforcement learning with durable state.

## Added 2026-12-21

- [Managing prompt cache reuse and write costs with Frames](2026-frames-agent-prompt-cache.md) — arXiv v2. Observations from over 200,000 calls, recalculated first-call costs, cache lifetimes, and weekly replay estimates.

## Added 2026-12-19

- [Gemini Helium’s launch, runtime settings, and cost evidence](2026-google-gemini-helium.md) — Google’s launch, API guide, pricing, and external benchmarks. Thinking levels, cache, workload costs, and rollout limits.

## Added 2026-12-18

- [NVIDIA Auto-Ontology for analytics agents](2026-nvidia-auto-ontology.md) — NVIDIA implementation and evaluator, Apache Ossie, and public leaderboards. Business definitions, SQL verification, and benchmark settings.

## Added 2026-12-17

- [Anthropic’s Rust SDK public beta and deployment checks](2026-anthropic-rust-sdk-beta.md) — Announcement, v0.1.0 source, and SDK docs. Crate transition, streaming failures, retries, and cloud routes.

## Added 2026-12-16

- [Deep Insight’s production harness and what AWS measured](2026-aws-deep-insight-production-harness.md) — AWS case, sample repo, and AgentCore quotas. Workload separation, durable artifacts, and one traced session.

## Added 2026-12-15

- [AWS AgentCore Continuous Insights and recurring failures](2026-aws-agentcore-continuous-insights.md) — AWS walkthrough and developer guide. Sampled evaluations, stable IDs, and counts per failure pattern.
- [AWS re:Invent 2026 on controlling and measuring agent fleet costs](2026-aws-reinvent-agent-fleet-cost-controls.md) — AWS recap and launch notices. Budget enforcement, estimates, and the scope of quarantine.
- [DeepSeek V4.1 Flash 1214: a model change behind the same API name](2026-deepseek-flash-1214.md) — DeepSeek changelog and model card. API aliases, benchmark conditions, and computer use.
- [NVIDIA on what to keep investing in as AI models improve](2026-nvidia-specialized-model-investment.md) — NVIDIA, Shopify and Glean. Business evaluations, specialist routing, and serving-cost comparisons.

## Added 2026-12-14

- [Where to start with the Ontology Pipeline](2026-ogawa-ontology-pipeline.md) — Ogawa’s reading guide and Talisman’s Studio. Controlled vocabulary, formal modeling, and the scope of the example graph.
- [Interlat: what latent agent communication speeds up](2026-interlat-latent-agent-communication.md) — ACL 2026. Message-generation latency, ALFWorld success rates, and deployment limits.
- [AWS and NVIDIA DAQIRI: what the edge-to-cloud lab demo measured](2026-aws-daqiri-edge-cloud-lab.md) — AWS sample, recorded runs, and NVIDIA benchmarks. Synthetic-data triage, model updates, and separate receive and inference limits.
- [Google Cloud’s agent topologies and what AX v0.4 demonstrates](2026-google-cloud-agent-topologies.md) — Google Cloud design guide and AX preview demo. Planner placement, trust boundaries, and what moves between clusters.

## Added 2026-12-13

- [Elastic weight consolidation and the limits of continual learning](2017-kirkpatrick-elastic-weight-consolidation.md) — arXiv v2 and subsequent benchmarks. Diagonal Fisher penalties, permuted MNIST and Atari, and task- versus class-incremental results.
- [EviMAD: when evidence aggregation helps recover from an incorrect majority](2026-evimad-evidential-agent-debate.md) — arXiv v1. Multiple-choice accuracy, recovery from a wrong majority, referee dependence, and token use.

## Added 2026-12-11

- [Expert tiering on DGX Spark: fitting a 188 GB MoE model into 128 GB](2026-expert-tiering-unified-memory.md) — arXiv v1 and supplement. Single-copy expert placement, decode speed, and exactness limits.
- [OpenAI Responses API compaction: what carries forward](2026-openai-responses-compaction.md) — OpenAI guide and API reference. Three compaction modes, settings and tools, and replay boundaries.
- [Agent Management Science: what changes when agent teams are organized differently](2026-asri-agent-management-science.md) — ASRI research post and artifacts. Independent exploration, correlated mistakes, costs, and re-evaluation.

## Added 2026-12-09

- [Network of Theseus: architecture conversion and the limits of the efficiency evidence](2026-mit-network-of-theseus.md) — MIT News and paper v2. Staged conversion, accuracy baselines, measured GPU latency, and unmeasured power savings.
- [OpenRouter State of AI 2026: agentic traffic and blended cost](2026-openrouter-state-of-ai-usage-cost.md) — Platform report and chart data. Agentic key classification, cached input, paid spend, and sampling limits.

## Added 2026-12-08

- [Hatchery’s event-log search baseline for agent memory](2026-hatchery-agent-memory-event-logs.md) — Hatchery benchmark report. On-demand log search, model-dependent wiki gains, and evaluation scope.

## Added 2026-12-07

- [DeepSeek API pricing and OpenRouter provider switches](2026-deepseek-api-pricing-openrouter-provider-switches.md) — i10X and official sources. Card provider changes, direct peak/off-peak rates, and input/output cost scenarios.

## Added 2026-12-06

- [PHOTON for memory-efficient hierarchical language generation](2026-photon-hierarchical-generation.md) — arXiv v2. Hierarchical KV caching, recursive generation, and the scope of quality evaluation.
- [Automatic vector compression in AlloyDB ScaNN indexes](2026-alloydb-scann-automatic-vector-compression.md) — Google Cloud article and documentation. PCA, SQ8, reordering, and the scope of the compression ratio.
- [Adaptive execution planning for LLM generative inference](2026-adaptive-optimizer-generative-inference.md) — arXiv v1. Logical and physical plans, KV-cache precision and placement, and replanning during generation.

## Added 2026-12-05

- [Microsoft Catapult and FPGA acceleration for Bing ranking](2014-microsoft-catapult-bing-fpga-ranking.md) — Qiita explainer and ISCA 2014 paper. Ranking scope, p95 latency and throughput, and recovery.
- [GKE self-service scaling to 5,000 nodes](2026-gke-self-service-5000-node-scaling.md) — Google Cloud announcement and docs. Cluster requirements, control-plane sizing, and node readiness.

## Added 2026-12-04

- [NVIDIA and SpaceX’s Kyber Galaxy orbital computing design](2026-nvidia-spacex-kyber-galaxy-orbital-computing.md) — Reporting and NVIDIA sources. Satellite hardware, radiative cooling, and the 2027 launch plan.

## Added 2026-12-03

- [Claude Managed Agents for Amazon Bedrock and its preview boundaries](2026-anthropic-claude-managed-agents-bedrock-preview.md) — Anthropic and AWS documentation. Data location, runtime, IAM, and retention.
- [Claude deployment options on AWS and AWS AI Factories](2026-anthropic-claude-aws-deployment-options.md) — Anthropic and Amazon announcements. Service operators, on-premises inference, and safeguards coverage.
- [AWS re:Invent 2026 on data foundations for agents](2026-aws-reinvent-agent-data-foundation.md) — AWS launch roundup. Aurora and S3 Tables, Athena powered by DuckDB, and AWS Context availability.
- [UltraSim for GPU-based packet-level AI cluster simulation](2026-ultrasim-gpu-packet-level-cluster-simulation.md) — arXiv v1. Training and inference traces, simulation runtime, and comparisons with simulators and deployments.

## Added 2026-12-02

- [NVIDIA GeoNeMo for Earth-observation agents](2026-nvidia-geonemo-earth-observation.md) — NVIDIA and Overture announcements. Toolkit components, ground and orbital scope, and map provenance.
- [AWS re:Invent 2026 on infrastructure and controls for agents](2026-aws-reinvent-agent-infrastructure.md) — AWS launch roundup. Model routing, runtime policies, operations, and task-level performance.

## Added 2026-12-01

- [Google Agent Retrieval’s managed ingestion and source-linked search](2026-google-agent-retrieval-searchdocuments.md) — Google Developers Blog and API docs. Managed parsing, hybrid retrieval, and citation coordinates.

## Added 2026-11-29

- [MCP tools for inspecting and steering live discrete element simulations](2026-mcp-live-discrete-element-simulation.md) — arXiv v1. Live PFC and YADE sessions, calibration tolerances, and evaluation limits.

## Added 2026-11-28

- [TimeTravelContainer for live forking of stateful tool sessions](2026-timetravelcontainer-live-forking.md) — arXiv v1. Copy-on-write forks, clone readiness, and fixed EDA workload timings.

## Added 2026-11-27

- [ModelLess: lending idle GPUs across inference tiers](2026-modelless-shared-gpu-inference.md) — Technical report v1. Sleep and wake, trace-replay capacity, and online tail latency.

## Added 2026-11-26

- [TideSand: sharing sandbox resources while preserving measurements](2026-tidesand-sandbox-multiplexing.md) — Preprint v1. Tool-call fidelity, throughput, and benchmark replay.

## Added 2026-11-25

- [DeepCrossAttention: selecting features across transformer layers](2025-deepcrossattention-transformer-residuals.md) — Google Research article and ICML 2025 paper. Training time, steps, and the cost of keeping layer history.
[AlloyDB Omni: calling locally hosted models from SQL](2026-google-alloydb-omni-local-models.md) — Google Cloud walkthrough. Local generation over SQL, model hosting, and data-boundary checks.

## Added 2026-11-24

- [AdaOffload: adaptive CPU–GPU execution for MoE inference](2026-adaoffload-multi-gpu-moe.md) — Preprint v1. Expert scheduling, matched hardware benchmarks, and per-request latency and rate.

## Added 2026-11-23

- [Envoy for agent traffic: token budgets, model routing, and MCP](2026-google-cloud-envoy-agentic-stack.md) — Google Cloud architecture article. Token accounting, cache-aware routing, and external policy boundaries.

## Added 2026-11-22

- [Inkling 2 Mini: looped inference and local deployment](2026-thinking-machines-inkling-2-mini.md) — Vendor release and model card. Repeated layer computation, local memory requirements, and monitorability evidence.

## Added 2026-11-21

- [Recursive language model harnesses and compositional generalization](2026-rlm-harness-compositional-generalization.md) — Preprint v1. Length and strategy transfer, surrogate training, and the token comparison in Tables 4–5.

## Added 2026-11-20

- [Attention Is All You Need: the original Transformer](2017-attention-is-all-you-need.md) — NeurIPS 2017. Attention architecture, training conditions, and English–French BLEU discrepancy.

## Added 2026-11-19

- [Azure Cobalt 200 VMs: workload performance and availability](2026-azure-cobalt-200-vm-workload-performance.md) — Official launch announcement. Regional availability and vendor workload comparisons.
- [Nemotron-Labs-Sigma: continuous diffusion and decoding throughput](2026-nemotron-labs-sigma-continuous-diffusion.md) — Preprint v2. Few-step distillation, measured GB200 throughput, and comparison limits checked.

## Added 2026-11-18

- [Enterprise SOP agents: cost–success trade-offs and inconsistent reporting](2026-enterprise-sop-agent-architecture-cost.md) — Preprint v1. Mock-tool comparisons and body/conclusion/scoring inconsistencies recorded.

## Added 2026-11-17

- [QD-Rec: evolving diverse reasons for recommendations](2026-sakana-qd-rec-open-ended-recommendation.md) — Preprint v2 and official technical article. Recommendation archives, judge reuse, non-uniform gains, and code/model differences checked.

## Added 2026-11-16

- [WorkflowArena: evaluating how agents organize executable work](2026-workflowarena-executable-orchestration.md) — Preprint v1. Integrated acceptance, macro-averaging, transfer controls and limitations checked.
- [Agent memory: maintaining state instead of rereading history](2026-agent-memory-rate-limited-filtering.md) — Preprint v1. Deterministic updates, reader-dependent horizon and synthetic scope checked.

## Added 2026-11-15

- [TRINITY: learned model and role selection](2025-trinity-evolved-coordinator.md) — Preprint v3. Role selection and evaluation scope checked.
- [Conductor: learning natural-language coordination](2025-conductor-natural-language-orchestration.md) — Preprint v5. Workflow representation and training checked.
- [Fugu: reviewing the product report against its foundations](2026-fugu-orchestration-report-review.md) — Secondary article. Primary architecture passages cross-checked.
- [Unsloth Qwen3.8: quantization and local serving](2026-unsloth-qwen38-local-inference.md) — Vendor guide. 27B scope and memory units checked.
- [GLM-5.3 across two DGX Stations: capacity and concurrency](2026-glm53-two-dgx-stations.md) — Vendor tutorial. Aggregate throughput and latency checked.

## Added 2026-11-13

- [Scaling agent systems through task–architecture alignment](2025-scaling-agent-systems.md) — Preprint v3. Coordination results and evaluation limits checked.
- [DLite and history-free speculative decoding](2026-dlite-history-free-speculation.md) — Preprint v1. Architecture and inference metrics checked.

## Added and rechecked 2026-11-12

- [EC2-Bench and edge–cloud agent collaboration](2026-ec2-bench-edge-cloud-agents.md) — Preprint v2. Task curation and exposure metric checked.
- [HARP preference inference — withdrawn preprint](2026-harp-preference-inference-withdrawn.md) — Withdrawn v2. Earlier v1 inspected as historical material.
- [RIVET routing — v2 rechecked](2026-rivet-multiturn-llm-routing.md) — Existing note rechecked, with no new paper entry.

## Added 2026-11-11

- [Shattered on self-hosted LLM and API costs](2026-shattered-self-hosted-llm-vs-api.md) — Editorial comparison with illustrative cost estimates.

## Added 2026-11-10

- [Cloud Pathways GA: a runtime for multi-slice ML](2026-google-cloud-pathways-ga.md) — Primary source partially checked; not reproduced.
- [GKE dynamic slicing: resource topology and recovery](2026-google-gke-dynamic-slicing.md) — Primary source partially checked; not reproduced.
- [TPU Sync: moving KV cache and model weights](2026-google-tpu-sync.md) — Primary source partially checked; not reproduced.
- [Nexus: persistent execution and authority across devices](2026-nexus-cloud-edge-execution.md) — Primary source partially checked; not reproduced.
- [Let Them Sleep: RSPM and the risk of excessive pruning](2026-rspm-self-pruning-memory.md) — Primary source partially checked; not reproduced.
- [Do agents need to sleep? A testable theory of consolidation](2026-do-agents-need-sleep.md) — Primary source partially checked; not reproduced.

## Added 2026-11-09

- [OpenClaw Dreaming: evidence-backed external-memory consolidation](2026-openclaw-dreaming-memory-consolidation.md) — Official product documentation; phases, provenance, and rewrite validation checked; code/runtime unverified.

## Added 2026-11-08

- [The components of agent memory](2026-anthropic-agent-memory-components.md) — Corporate technical article; external-memory, search, and wiki evidence checked; answering savings separated from preparation costs; not reproduced.

## Added 2026-11-07

- [Wider or Deeper? Scaling LLM Inference-Time Compute with Adaptive Branching Tree Search](2025-sakana-adaptive-branching-mcts.md) — Research article + paper v5; search partly checked; Pass@250 distinguished from final selection; not reproduced.

- [LLMs in Cloud: A Discussion on Architecture, Orchestration, and Inference](2026-llms-cloud-architecture-orchestration-survey.md) — Survey preprint; methods and discussion partly checked; selection inconsistency recorded; cited performance unverified.

## Added 2026-11-06

- [RIVET: accuracy and cost in multi-turn LLM routing](2026-rivet-multiturn-llm-routing.md) — Main primary-source sections checked; no reproduction or independent validation.
- [NVIDIA's memory hierarchy and full-stack codesign](2026-nvidia-memory-full-stack-codesign.md) — Main primary-source sections checked; no reproduction or independent validation.

- [Demystifying Cost-Efficiency in LLM Serving over Heterogeneous GPUs](2025-heterogeneous-gpu-llm-serving.md) ([arXiv:2502.00722](https://arxiv.org/abs/2502.00722), v2, 2025): benchmark of six GPU types and a MILP scheduler for GPU composition, deployment, and workload assignment under a price budget. Partially read (stops mid-§4.2); venue unconfirmed; no reproduction.

- [Cache Engineering for Agents](2026-cache-engineering-for-agents.md) ([arXiv:2610.28577v1](https://arxiv.org/html/2610.28577v1), 2026): direct agent KV control. Main sections and appendix partially read; code and reproduction unverified.

- [Raw-RAG versus agentic memory](2026-raw-rag-agentic-memory.md) ([arXiv:2610.30755v1](https://arxiv.org/html/2610.30755v1), 2026): raw-history retrieval versus complex memory management. Primary body and selected appendix material checked; partially read; code and reproduction unverified.

- [Google Sleep: continual learning and memory consolidation](2026-google-sleep-continual-learning.md) — Google blog and underlying preprint partially checked; not reproduced.

[Survey index](../README.md) | [Repository README](../../README.md)

- [Recursive Multi-Agent Systems](2026-recursive-multi-agent-systems.md) — article and paper counted as one study; primary v2 selected sections checked, no reproduction.
