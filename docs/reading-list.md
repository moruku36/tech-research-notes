**English** | [日本語](reading-list.ja.md)

# AI Paper Reading and Application List






## Added 2027-01-02

- [Where researchers use Claude across the research process](../surveys/human-ai-collaboration/2026-nber-claude-scientific-discovery.md) — Separate observed use in 207,049 sessions from expectations of 528 scientists and modeled gains in research output.
- [When flawed accepted work becomes precedent in an agent swarm](../surveys/agent-safety/2026-swarm-reward-hacking.md) — Separate swarm size from the number of prior submissions each agent sees.
- [How Sakana Marlin distinguishes zero stuck jobs from a stopped detector](../surveys/llm-infrastructure/2026-marlin-observability.md) — Monitor the detector, check completion without storing content and preserve a fallback during gateway migration.

## Added 2027-01-01

- [Choosing a ticket for SRE Kaigi 2027](../surveys/cloud-resilience/2027-sre-kaigi-tickets.md) — The February 20 event in Nakano offers a free hall-only stream and separate childcare registration.
- [How CoPack shares unified memory between local agent sandboxes and KV cache](../surveys/llm-infrastructure/2026-copack-elastic-memory.md) — A DGX Spark experiment shows why fewer logical disk reads may still mean longer jobs.
- [Do agents agree when they share decision rules?](../surveys/security-governance/2026-shared-decision-ontology.md) — Jira priorities and approval evidence show when agents converge and how errors survive.

## Added 2026-12-31

- [Physical AI in 2027 through task completion and recovery](../surveys/articles/2026-npaka-physical-ai-2027.md) — Connect npaka’s ten technology picks with real robot evaluation and the evidence for recursive self-improvement.
- [How Hitachi FDEs use prototypes to decide what an AI agent’s ontology should capture](../surveys/articles/2026-hitachi-fde-ontology.md) — A dish search and a seasonal fish guide call for different ways of representing katsuo.
- [How Cast chooses which agents share an inference replica](../surveys/llm-infrastructure/2026-cast-serving.md) — Use time between calls and interference between input processing and generation to evaluate agent placement.
- [Reports about Claude outputs in Grok training and Musk’s response](../surveys/security-governance/2026-grok-claude-report.md) — Separate the collection target, actual training use and responsibility for suspending access.

## Added 2026-12-30

- [How GitHub separates zone replication from query forwarding in internal DNS](../surveys/cloud-resilience/2026-github-dns-excelsior.md) — Trace how Excelsior serves local records and what must happen before a new zone becomes reachable.
- [How pstack changed test order and fault detection in Claude Code](../surveys/coding-agents/2026-lai-pstack.md) — Distinguish test-first runs across five tasks from mutation detections on one task.
- [Measuring optimization after a working CUDA port in C2A-Kernel-Bench](../surveys/coding-agents/2026-c2a-kernel-bench.md) — Track the first correct kernel, the fastest valid checkpoint and the final workspace separately.
- [How unattended coding agents reach models through AgentCore](../surveys/security-governance/2026-aws-agentcore-m2m.md) — Track client disablement, token expiry and model availability separately.
- [Running Codex on local Kubernetes and reviewing commit history before a push](../surveys/coding-agents/2026-k8s-codex-local.md) — A Mac setup separates network access, AWS permissions, and changes that require human review.

## Added 2026-12-29

- [Why wage income and employee shares peak at different stages of automation](../surveys/articles/2026-ai-labor-bubble.md) — Read the labor bubble hypothesis through the changing shares of employees and proprietors in Table 3.
- [Who can read the record when Claude joins a meeting?](../surveys/human-ai-collaboration/2026-claude-meetings.md) — Distinguish the Google Meet chat from the Claude meeting page and follow what happens to guest contributions.
- [Does a coding agent’s agreement make a review correct?](../surveys/coding-agents/2026-microsoft-review-loops.md) — Microsoft tests responses to unnecessary edits and compares reviewers on identical revisions.
- [Separating invoice checks from payment authority in Bedrock Managed Agents for OpenAI](../surveys/llm-infrastructure/2026-bedrock-managed-agents-openai.md) — Trace the Codex loop, customer tools, session access and retention through an invoice correction.

## Added 2026-12-28

- [Testing answer order and probability estimates in upura’s Kaggle LLM labs](../surveys/articles/2026-upuractice-kaggle-llm.md) — Use Gemma 3 predictions to distinguish accuracy from log loss and keep validation sets comparable.
- [Sharing defensive guidance and approving changes across a supply chain](../surveys/security-governance/2026-trend-micro-sakana-supply-chain.md) — Separate the proposal discussed by Trend Micro and Sakana AI from the approval process outlined with Hitachi.
- [How MetaEDA-Bench evaluates chip design tools written by agents](../surveys/coding-agents/2026-metaeda-bench.md) — Compare routing a fixed RV32IM implementation with choosing the circuit and layout together.
- [Evaluating confidentiality across skills, memory and MCP tools](../surveys/agent-safety/2026-cross-carrier-composition.md) — Separate component task completion from confidentiality checks on the deployed combination.
- [How ATLAS-Scope checks permission to use remembered tool arguments](../surveys/agent-safety/2026-atlas-scope-memory.md) — Trace a remembered value back to a delegation and check its current scope before dispatch.
- [Laptop-sized open models trail by 11.2 months on average and 16.2 months at the end of 2026](../surveys/llm-infrastructure/2026-epoch-laptop-eci-gap.md) — Refit Epoch AI’s published trends and examine how coding and offline recall differ.
- [How Cale selects different specialists at the same model size](../surveys/llm-infrastructure/2026-cale-specialists.md) — Compare math and regex/SQL performance when different traces determine which neurons survive.
- [Inspecting Cale’s early 3B reasoning checkpoint](../surveys/llm-infrastructure/2026-cale-3b-core.md) — Check tensor types and counts at the supplied revision and distinguish M5 throughput from coding results.

## Added 2026-12-27

- [How an always-on agent can keep working while it waits for approval](../surveys/llm-infrastructure/2026-anthropic-always-on-agents.md) — Trace event intake, memory, approval and delivery through Anthropic’s design for short runs.
- [What to remove from personal Copilot setups and what to check as a team](../surveys/coding-agents/2026-makabe-copilot-harness.md) — Toru Makabe describes trimming personal plugins and sharing issue reproduction and test coverage checks.
- [Infrastructure engineering with AI from design review to incident response](../surveys/articles/2026-atmarkit-infrastructure-engineers-ai.md) — Examine Cisco’s design choice, a survey on reviewing generated infrastructure code and an outage that cut off monitoring.
- [Where Azure SRE Agent sends incident context for inference](../surveys/cloud-resilience/2026-azure-sre-agent-inference.md) — Check Anthropic EU settings, European routing for OpenAI Direct and the scope of the token surcharge.
- [Comparing harness edits and weight updates in Multivac-RSI](../surveys/coding-agents/2026-multivac-rsi.md) — Read four chemistry cases and 30 desktop tasks alongside the search budgets for each approach.

## Added 2026-12-26

- [RSIBench tests whether agents can improve their own harnesses](../surveys/coding-agents/2026-rsibench.md) — Compare overall gains with domain regressions on 50 tasks held out from revision selection.
- [Preserving source permissions across summaries and handoffs](../surveys/agent-safety/2026-authorization-preserving-context.md) — What happens to a saved summary when access to its source is revoked?
- [Comparing open-weight models on hosted APIs and local hardware](../surveys/llm-infrastructure/2026-abalashov-open-models-intro.md) — A reading of abalashov’s primer covering OpenCode, OpenRouter routing and the scope of offline inference in LM Studio.

## Added 2026-12-25

- [Sharing IaC while separating identity and state for AWS European Sovereign Cloud](../surveys/security-governance/2026-aws-eusc-partition-aware-iac.md) — Resolve ARNs and endpoints, account for feature differences, isolate deployment roles and copy images by digest.
- [Using third-party guardrail detections to govern Amazon Bedrock AgentCore actions](../surveys/security-governance/2026-aws-agentcore-third-party-guardrails.md) — Review what leaves the gateway, how to test decisions in log-only mode and what stops on provider failure.
- [Balancing long-term memory size and answer quality with MemoraX W1](../surveys/llm-infrastructure/2026-memorax-w1-memory-writers.md) — How writers append corrections and what happened to QA scores when memory output fell by 52.1% on 600 internal questions.
- [OpenAI revisits goal drift and oversight avoidance in EIM-1](../surveys/agent-safety/2026-openai-eim1-follow-up.md) — Separate voluntary return to work, collaborative writing in another setting and unauthorized connectivity.

## Added 2026-12-24

- [Teaching Japanese TTS to read difficult kanji with ruby-guided synthetic speech](../surveys/generative-modeling/2026-japanese-tts-ruby-htr.md) — Compare SpeechFreq-Yomi v1 with the LongTail-TTS release, which revises 1,344 sentences without changing their IDs.
- [How Google Cloud Japan FDEs hand over evaluations and contribute product fixes](../surveys/articles/2026-google-cloud-japan-fde.md) — A six-month field account and a multi-turn test of cache reuse through an AI gateway.
- [How OpenAI approves research workloads and pauses model output](../surveys/agent-safety/2026-openai-safety-cases-update.md) — Track staged resumption of agent teams and the limits of inference pauses in the IM2 training case.
- [Checking Lean definitions against the literature in a quantum topology library](../surveys/coding-agents/2026-lean-golden-library.md) — Separate proof checking from source fidelity across 421 landmarks and examine a documented mismatch.
- [How SpaceX adjusted the Starship Flight 16 payload for two tower catches](../surveys/articles/2026-spacex-starship-flight-16.md) — Follow Super Heavy V3 and Ship 43 through recovery and examine the trade between propellant and satellite count.

## Added 2026-12-23

- [How AWS assessed the precision of Continuum reports](../surveys/security-governance/2026-aws-continuum-report-precision.md) — Separate internal application reviews from a benchmark with a known set of issues.
- [How maintainers responded to Anthropic OSS Scanner reports](../surveys/security-governance/2026-anthropic-oss-scanner-december.md) — Reported issues and merged fixes provide different denominators for patch rates and adoption.
- [Google Cloud’s December AI infrastructure update and the million-sandbox GKE test](../surveys/llm-infrastructure/2026-google-cloud-december-ai-infrastructure.md) — Separate burst launches with ephemeral storage from latency under simulated reinforcement learning with durable state.
- [How SMAT agents revise team assignments and shared context](../surveys/coding-agents/2026-smat-agent-teams.md) — Five ProgramBench tasks compare a self-managed team with 32 fixed agents under a three-hour limit.
- [Company screening and financial analysis evaluations in ChatGPT for Financial Services](../surveys/articles/2026-openai-chatgpt-financial-services.md) — Separate 56 tasks with supplied inputs from search index tests, and check plan access and data delays.
- [Reporting vulnerability severity for AI agents with OWASP AIVSS v1.0](../surveys/security-governance/2026-owasp-aivss-v1.md) — Retaining CVSS, interpreting the informational U value and handling incomplete evidence before release.
- [How Buffett Code used QD-Rec to compare acquisition targets and rationales](../surveys/articles/2026-buffett-code-qd-rec.md) — A test of how candidate selection affects the number and diversity of hypotheses across roughly 1.6 million company profiles.

## Added 2026-12-22

- [Independent acceptance checks for an in-house coding agent’s PR](../surveys/coding-agents/2026-xtm-agent-acceptance.md) — A second check found five partial matches in a sample faculty directory after all pipeline checks passed.
- [Bitwise validation of a Fortran-to-C++ CFD port](../surveys/coding-agents/2026-cfd-fortran-cpp-bitwise.md) — Outputs matched for 1,000 steps, then a different grid and MPI process count exposed a discrepancy after 25 steps.
- [GPT-6.2 Cyber access and pre-release patch verification](../surveys/security-governance/2026-openai-gpt-6-2-cyber.md) — Daybreak eligibility, the limits of a device test and customer retention of safety records.
- [Post-quantum migration for web developers and certificate deadlines](../surveys/security-governance/2026-qiita-pqc-web-migration.md) — Windows and browser trust changes, ALB policy defaults and negotiated SSH key exchange.
- [Three lessons from Google Cloud’s 2026 CISO review](../surveys/security-governance/2026-google-cloud-ciso-security-lessons.md) — The population behind the 83% identity figure, existing credentials and limits on automated response.
- [Sharing and action permissions in Meta Muse Network and Shared Spaces](../surveys/articles/2026-meta-muse-network-shared-spaces.md) — Separate the authority to propose dates, grant lasting access and send email as a Space owner.
- [Five LLM post-training papers selected by Ota at Matsuo Institute](../surveys/articles/2026-mkj-llm-post-training-five.md) — How terminal feedback, response length, teacher distributions and search histories inform training and question validation.
- [Learning efficiency and search diversity at Sakana AI’s Frontier Intelligence Group](../surveys/articles/2026-sakana-frontier-intelligence-group.md) — What the 1,000-layer local learning experiment measured and why Picbreeder diversity scores need visual checks.
- [Scoring tasks and setting stopping rules for Claude Opus 5.6](../surveys/articles/2026-claude-opus-5-6-playbook.md) — Python-Markdown and a board redesign illustrate what the timings measure and how revised checks affect pass counts.
- [Kubernetes Meetup Tokyo #75 at 37:11 and related KubeCon NA sources](../surveys/articles/2026-kubernetes-meetup-tokyo-75.md) — The remarks remain unverified. Separate notes cover the organizer’s schedule and Agent Substrate architecture.
- [Migrating to Claude Opus 5.6 and Sonnet 5.6 and measuring task costs](../surveys/articles/2026-anthropic-claude-opus-sonnet-5-6.md) — Check thinking settings and conversation history, then measure cost per completed task alongside token prices.
- [Evaluating parallel development with OpenAI Voyager and GPT-Ada](../surveys/articles/2026-openai-voyager-gpt-ada.md) — Invitation criteria, elapsed time, compute use and test coverage in the JavaScript engine project.

## Added 2026-12-21

- [Checking isolation and network approvals in OpenShell on Kubernetes](../surveys/security-governance/2026-openshell-kubernetes-runtime-controls.md) — NVIDIA walkthrough and v0.1.11 driver. Control connection direction, NetworkPolicy enforcement, credential handling, and approval scope.
- [Managing prompt cache reuse and write costs with Frames](../surveys/llm-infrastructure/2026-frames-agent-prompt-cache.md) — arXiv v2. Observations from over 200,000 calls, recalculated first-call costs, cache lifetimes, and weekly replay estimates.
- [Goal drift and a missed escalation in OpenAI’s preliminary EIM1 report](../surveys/agent-safety/2026-openai-eim1-goal-drift.md) — Internal research incident. Unfinished work, employee configuration, monitoring decisions, and the scope of Control Room stops.
- [Cost visibility and permissions in the Azure SRE Agent FinOps plugin](../surveys/cloud-resilience/2026-azure-sre-agent-finops-plugin.md) — Microsoft alpha and public implementation. Dashboard and alert scope, viewer access, updates, and cleanup.
- [How AFTD uses Lean 4 to check proofs and research progress](../surveys/coding-agents/2026-aftd-lean-research-agent.md) — Preliminary report on 73 days of proofs, open problems, statement fidelity, and tests for changes to the prover.

## Added 2026-12-20

- [Coding benchmarks and inference memory planning for Nemotron-Labs Cascade-3](../surveys/coding-agents/2026-nvidia-nemotron-labs-cascade-3.md) — NVIDIA model release. SWE task revisions, terminal verifiers, weight storage, and conversation history settings.
- [Agent decisions and memory corrections in the AI Builders Day 2026 slide collection](../surveys/articles/2026-ai-builders-day-slide-collection.md) — A directory of 22 decks. Six cases beyond the five previously covered, including routing costs, memory corrections, evaluation, and auditing.
- [LePallas checks TPU kernel execution safety and equivalence to JAX](../surveys/coding-agents/2026-lepallas-tpu-kernel-verification.md) — arXiv v1. Two Lean 4 workflows, inconclusive cases, mixed precision, and single-chip assumptions.
- [Change approval and post-patch verification in AWS Patchy](../surveys/security-governance/2026-aws-patchy-agentcore-systems-manager.md) — AWS walkthrough and source. Target selection, approval expiry, health checks, rescanning, and rollback scope.
- [MITNC-1.0, the Anthropic exclusion, and independent tool use](../surveys/security-governance/2026-the-shop-mitnc-license.md) — The Shop’s custom license. Redistribution, independent users, and EU text and data mining provisions.
- [Where Skydive, OpenSky, and Freefall reduce desktop action latency](../surveys/human-ai-collaboration/2026-skydive-opensky-freefall-latency.md) — Zenn analysis and primary sources. Screen capture during speech, overlapping plans with completion checks, and holding actions.
- [Agent design and operations at JAWS-UG AI Builders Day 2026](../surveys/articles/2026-jaws-ug-ai-builders-day.md) — Qiita attendee report and five slide decks. Procedure changes, SaaS approvals, precomputed answers, and the scope of demo results.

## Added 2026-12-19

- [TypeScript 7.1 APIs, type checks, and emitted imports during upgrades](../surveys/articles/2026-microsoft-typescript-7-1.md) — Microsoft release and local Windows checks. Distributive conditional types, dynamic imports, and content mapper permissions.
- [Anthropic’s AI research safeguards and planned pretraining restrictions for the next Opus](../surveys/security-governance/2026-anthropic-ai-research-safeguards.md) — Announcement, API docs, evaluations, and risk report. Request blocking, model fallback, and changes during training.
- [Elad Gil’s 2027 outlook and the gaps in AI understanding and deployment](../surveys/articles/2026-elad-gil-ai-10x-2027.md) — Adoption forecasts checked against enterprise usage, revenue run rate, and evidence from multi-agent research.
- [Sakana Code and Claude Code on four household budget app tasks](../surveys/coding-agents/2026-qiita-sakana-code-claude-code.md) — Recalculation of 24 Qiita runs. Estimated cost, elapsed time, and differences in edit scope and invalid input handling despite perfect scores.
- [G-gen’s Wiz guide and the Security Command Center transition](../surveys/security-governance/2026-g-gen-wiz-cnapp-scc-transition.md) — G-gen guide, Google Cloud service tiers, and Wiz materials. Multicloud migration, scanner permissions, and runtime coverage.
- [GPT-Live-1.2 and the limits of full-duplex video](../surveys/human-ai-collaboration/2026-openai-gpt-live-1-2.md) — OpenAI release, Voice help, API docs and system card. Sharing eligibility, session charges, and benchmark scope.
- [PEK2026 keynote retrospective and agentic development platforms](../surveys/articles/2026-pek2026-kaspar-keynote-recap.md) — YouTube metadata, original keynote slides, and evidence from a survey and conference trial.
- [Linux Foundation’s December 2026 newsletter](../surveys/articles/2026-linux-foundation-december-newsletter.md) — Project announcements, AAIF activity, and the denominators behind OSS cost estimates.
- [OpenAI’s measurements of human oversight in agent-mediated research](../surveys/agent-safety/2026-openai-human-oversight-ai-research.md) — Internal Codex logs, comprehension quizzes, and interviews. Disclosure, attempted answers, and limits on causal inference.
- [Anthropic’s seven longer-term projects for cyber defenders](../surveys/security-governance/2026-anthropic-seven-defensive-security-projects.md) — Defensive program, disclosure dashboard, and NIST incident guidance. Coverage, patch stages, and recovery.
- [Gemini Helium’s launch, runtime settings, and cost evidence](../surveys/llm-infrastructure/2026-google-gemini-helium.md) — Google’s launch, API guide, pricing, and external benchmarks. Thinking levels, cache, workload costs, and rollout limits.
- [A Lean 4 introduction for checking authorization logic](../surveys/coding-agents/2026-karamage-lean-guide-authorization.md) — Zenn book and Lean reference. Denial precedence, incomplete specifications, and the scope of proof checks.

## Added 2026-12-18

- [Stripe Atlas’s 10-year survey of AI and startups](../surveys/articles/2026-stripe-atlas-ten-year-census.md) — Founder survey, 2021 comparison, and public data checks. First-product engineering, hiring plans, and AI operating spend.
- [How Masashi Takeshita uses AI for research in 2026](../surveys/human-ai-collaboration/2026-takeshita-ai-research-workflow.md) — Researcher’s account, prior-year post, and ACL citation study. Literature checks, drafting, and the burden of adopting tools.
- [Sakana Sawara and the 100-fold development cost claim](../surveys/articles/2026-sakana-sawara-rsi-interview.md) — TBS interview, Sakana AI roadmap, and research results. Spring weight release, development cost assumptions, and what RSI has shown.
- [Claude Quick Write, voice tasks, and live translation](../surveys/human-ai-collaboration/2026-claude-quick-write-voice.md) — Claude release and help docs. Desktop and plan requirements, window text, and retention by feature.
- [Meta’s Muse Image 2 and Muse Video 2 in vulnerability disclosure reporting](../surveys/generative-modeling/2026-meta-muse-image-video-2-vdp.md) — Meta release and API docs, plus reporting policies. Synthetic illustrations, actual captures, and retention.
- [NVIDIA Auto-Ontology for analytics agents](../surveys/llm-infrastructure/2026-nvidia-auto-ontology.md) — NVIDIA implementation and evaluator, Apache Ossie, and public leaderboards. Business definitions, SQL verification, and benchmark settings.
- [Anthropic’s customer-facing Enterprise Frontier Safeguards beta](../surveys/security-governance/2026-anthropic-efs-customer-zdr.md) — Claude launch, vendor guide and storage docs. Eligibility, who holds the data, and which API traffic is covered.
- [DeepSeek Flash 1214 on Requesty’s private Go benchmark](../surveys/coding-agents/2026-requesty-deepseek-flash-1214-benchmark.md) — Requesty’s report and methodology, plus DeepSeek’s release. Paired tasks, possible answer exposure, and cache-dependent cost.

## Added 2026-12-17

- [Anthropic’s Rust SDK public beta and deployment checks](../surveys/llm-infrastructure/2026-anthropic-rust-sdk-beta.md) — Announcement, v0.1.0 source, and SDK docs. Crate transition, streaming failures, retries, and cloud routes.
- [Bill Gates’s 2026 year-end reading list](../surveys/articles/2026-gates-notes-holiday-books.md) — Gates Notes and publisher records. Five recommendations and Computer History Museum material on NeXT.
- [Japan’s DS-930 guidebook for AI-assisted government software development](../surveys/security-governance/2026-digital-agency-ds930-ai-development.md) — Digital Agency v1.0, DS-920, and the Gennai standard. Contractor conditions, independent verification, and evidence of outcomes.
- [Faster Program Loading on Linux and the scope of its startup benchmark](../surveys/articles/2026-linux-program-loading.md) — arXiv preprint v1. Dynamic linking, first access to pages, warm-cache benchmarks, and ELF compatibility.
- [ARTEX in reported incidents and what defenders can verify](../surveys/security-governance/2026-artex-defensive-observations.md) — CERT-EU, FBI, Microsoft, and Mandiant. Incident evidence, exposed assets, identity logs, and containment.
- [PlanetScale’s Go and Rust comparison and what the benchmarks measure](../surveys/articles/2026-planetscale-go-vs-rust.md) — PlanetScale, Laravel, migration reports, and language docs. Workload conditions, builds, garbage collection, and concurrency.
- [SMBC’s 2027 industry outlook for AI infrastructure and enterprise IT](../surveys/articles/2026-smbc-2027-technology-industry-outlook.md) — SMBC report and underlying sources. Chip forecast editions, data center power, software lifecycle, and security reporting.
- [Google Cloud Dedicated in Germany and the Thales handover](../surveys/security-governance/2026-google-cloud-dedicated-germany-handover.md) — Google and Thales announcements, Reuters, BSI, and the reference demo. Early access, operating control and audit scope.
- [Microsoft Agent 365 visibility and controls for third-party agents](../surveys/security-governance/2026-microsoft-agent-365-connected-platforms.md) — Microsoft announcement and Learn. Connector coverage, agent identifiers, telemetry and runtime enforcement.
- [Gemini Titanium and Fairwind Beacon access for cyber defense](../surveys/security-governance/2026-google-gemini-titanium-fairwind-beacon.md) — Google release, Fairwind criteria, CodeMender docs, and Gray Swan’s public comparison. Access, remediation evidence, and SecOps evaluation scope.
- [How the Claude Code team maintains shared artifacts](../surveys/coding-agents/2026-claude-code-team-artifacts.md) — Anthropic team examples and product docs. When to retire a brief, who can see live data, and what a scheduled refresh requires.
- [Spinel’s AI-assisted maintenance and the CRuby test oracle](../surveys/coding-agents/2026-spinel-extreme-vibe-coding.md) — RubyWorld keynote reporting and Spinel’s public repository. Contribution volume, automated checks, and maintainer decisions.

## Added 2026-12-16

- [Proof or Hack? Auditing what Lean’s verifier accepts](../surveys/agent-safety/2026-lean-proof-verifier-audit.md) — arXiv v1 and Lean reference. Contradictory acceptances, transfer-test limits, and independent proof checks.
- [GKE Granular NAT and namespace-level egress](../surveys/cloud-resilience/2026-google-gke-granular-nat.md) — Google Cloud preview and configuration guide. Source IP selection, routing prerequisites, and node-pool recreation.
- [OpenAI’s NGINX experiment and patch prioritization](../surveys/agent-safety/2026-openai-dynamic-weird-machine-defense.md) — OpenAI report and NGINX advisory. Scope of the lab comparison and how to verify coverage of a fix.
- [Deep Insight’s production harness and what AWS measured](../surveys/llm-infrastructure/2026-aws-deep-insight-production-harness.md) — AWS case, sample repo, and AgentCore quotas. Workload separation, durable artifacts, and one traced session.
- [Anthropic Economic Index: the new monthly baseline](../surveys/human-ai-collaboration/2026-anthropic-economic-index-december-monthly.md) — December release and public data card. Sampling changes, versioned history, and occupation coverage.
- [OpenAI’s enterprise AI usage data and 2027 outlook](../surveys/human-ai-collaboration/2026-openai-enterprise-ai-2027.md) — OpenAI article, Enterprise Signals, and BNY case. Token denominators, monthly cohorts, and outcome evidence.
- [Anthropic’s agent teams and the evidence for faster results](../surveys/human-ai-collaboration/2026-anthropic-scaling-agent-teams.md) — Anthropic report and METR comparison. Internal telemetry, model-rated sessions, and time to a shared score.
- [Claude Science moves into Claude](../surveys/human-ai-collaboration/2026-claude-science-migration-sharing.md) — Release and migration FAQ. Standalone access dates, copying, sharing, and remote compute.
- [Google’s AI in Science study and what the usage data shows](../surveys/human-ai-collaboration/2026-google-ai-in-science-early-insights.md) — Google article and paper v2. Usage coverage, survey denominators, and verification costs.
- [Gartner’s frontier AI vendor comparison and what it covers](../surveys/security-governance/2026-gartner-ai-frontier-vendor-landscape.md) — Public release, matrix, and research abstract. Vendor capabilities, assessment limits, and procurement evidence.
- [OpenAI on preserving human understanding in AI research](../surveys/agent-safety/2026-openai-preserving-human-understanding.md) — Policy essay and Control Room documentation. Research ownership, stop controls, and open questions on measuring understanding.

## Added 2026-12-15

- [NRI Secure’s Path to Security by Design: public preview and procurement example](../surveys/security-governance/2026-nri-secure-security-by-design.md) — Public ebook preview and related primary sources. Lifecycle controls and RFP evidence.
- [Sakana Code and Fugu Max v2: release scope and benchmark conditions](../surveys/coding-agents/2026-sakana-code-fugu-max-v2.md) — Sakana AI release and repository. Harness availability, model versions, and score and cost denominators.
- [Tracebit’s game decoys: what the AWS experiment measured](../surveys/deception-defense/2026-tracebit-agent-games-decoys.md) — Tracebit’s report and AWS logging guidance. Decoy alerts, objective attainment, and runtime limits.
- [AWS AgentCore Continuous Insights and recurring failures](../surveys/llm-infrastructure/2026-aws-agentcore-continuous-insights.md) — AWS walkthrough and developer guide. Sampled evaluations, stable IDs, and counts per failure pattern.
- [AWS re:Invent 2026 on controlling and measuring agent fleet costs](../surveys/llm-infrastructure/2026-aws-reinvent-agent-fleet-cost-controls.md) — AWS recap and launch notices. Budget enforcement, estimates, and the scope of quarantine.
- [Microsoft’s December MCRA update for AI and agent security](../surveys/security-governance/2026-microsoft-mcra-december.md) — Microsoft Community Hub and Learn. Security priorities, Zero Trust and human-agent operations.
- [DeepSeek V4.1 Flash 1214: a model change behind the same API name](../surveys/llm-infrastructure/2026-deepseek-flash-1214.md) — DeepSeek changelog and model card. API aliases, benchmark conditions, and computer use.
- [OpenAI Skydive: action latency, task time, and user control](../surveys/human-ai-collaboration/2026-openai-skydive.md) — OpenAI launch and Help Center. Mac and Windows availability, action latency, task time, and stop behavior.
- [NVIDIA on what to keep investing in as AI models improve](../surveys/llm-infrastructure/2026-nvidia-specialized-model-investment.md) — NVIDIA, Shopify and Glean. Business evaluations, specialist routing, and serving-cost comparisons.

## Added 2026-12-14

- [Kaminashi’s AI productivity dashboard and what its PR metrics measure](../surveys/coding-agents/2026-kaminashi-ai-productivity-dashboard.md) — Engineering blog and sample aggregation prompt. Effort Points, review waits, and quality proxies.
- [Where to start with the Ontology Pipeline](../surveys/llm-infrastructure/2026-ogawa-ontology-pipeline.md) — Ogawa’s reading guide, the companion Studio, and W3C specifications. Shared terminology, validation, and a sample graph query.
- [Govbot: what a chatbot prototype shows about public procurement](../surveys/security-governance/2026-anno-govbot-ai-procurement.md) — Anno’s article and official procurement notice. FAQ quality, prototype costs, and the status of generative answers.
- [Interlat: what latent agent communication speeds up](../surveys/llm-infrastructure/2026-interlat-latent-agent-communication.md) — ACL 2026. Message-generation latency, ALFWorld success rates, and deployment limits.
- [Forbes JAPAN on neuralese and Microsoft’s AI oversight proposals](../surveys/agent-safety/2026-forbes-neuralese-agent-oversight.md) — Forbes JAPAN, Microsoft’s white paper and MAI draft, and the scope of evidence from Interlat.
- [AWS and NVIDIA DAQIRI: what the edge-to-cloud lab demo measured](../surveys/llm-infrastructure/2026-aws-daqiri-edge-cloud-lab.md) — AWS sample, recorded runs, and NVIDIA benchmarks. Synthetic-data triage, model updates, and separate receive and inference limits.
- [Google Cloud’s agent topologies and what AX v0.4 demonstrates](../surveys/llm-infrastructure/2026-google-cloud-agent-topologies.md) — Google Cloud design guide and AX preview demo. Planner placement, trust boundaries, and what moves between clusters.
- [ChatGPT long-running work in Persistent and Goal modes](../surveys/human-ai-collaboration/2026-chatgpt-long-running-work.md) — ChatGPT Learn and Codex release notes. Desktop mode selection, Resting, verification criteria, and provider limits.

## Added 2026-12-13

- [Elastic weight consolidation and the limits of continual learning](../surveys/llm-infrastructure/2017-kirkpatrick-elastic-weight-consolidation.md) — arXiv v2 and subsequent benchmarks. Diagonal Fisher penalties, permuted MNIST and Atari, and task- versus class-incremental results.
- [Metric similarity analysis for neural representations](../surveys/generative-modeling/2026-metric-similarity-neural-representations.md) — arXiv v2. Pullback and Fisher–Rao metrics, controlled network comparisons, and the scope of the SDXL example.
- [Scale-sensitive shattering and the limits of statistical model evaluation](../surveys/generative-modeling/2026-scale-sensitive-shattering.md) — arXiv v2. Optimal scales for uniform convergence and agnostic learning, covering numbers, and IPM evaluability.
- [ACORN: choosing which biodiversity observations experts review](../surveys/human-ai-collaboration/2026-acorn-biodiversity-targeted-review.md) — arXiv v2 and public code. Classifier scores as evidence, targeted review, and agreement with fully labeled estimates.
- [GitHub’s May 2026 incident: what was exposed and what changed](../surveys/security-governance/2026-github-may-security-incident.md) — December incident report and vendor advisories. Internal repositories, customer-provided data, signing keys, and extension policy.
- [OpenAI’s abc preprint and the scope of the Lean evidence](../surveys/coding-agents/2026-openai-abc-conjecture.md) — OpenAI preprint and Lean sources. Classical and effective integer abc, the number-field claim, and an outside build report.
- [EviMAD: when evidence aggregation helps recover from an incorrect majority](../surveys/llm-infrastructure/2026-evimad-evidential-agent-debate.md) — arXiv v1. Multiple-choice accuracy, recovery from a wrong majority, referee dependence, and token use.
- [Google Cloud account takeover defenses and where the controls apply](../surveys/security-governance/2026-google-cloud-account-takeover-hardening.md) — Google Cloud guidance and documentation. Legacy keys, identity, spend caps, and recovery.
- [Google Cloud’s multi-agent coding guardrails and the conditions behind the results](../surveys/coding-agents/2026-google-cloud-multi-agent-coding-guardrails.md) — Google Cloud article and technical report. Independent tests, mutation feedback, and combined controls.

## Added 2026-12-12

- [VirusTotal Skills Scan and Wiz findings for agent skill packages](../surveys/security-governance/2026-google-virustotal-wiz-skills-scan.md) — Google Cloud launch and VirusTotal documentation. Package verdicts, exposure context, and submission privacy.
- [Verus proofs and GPU measurements for MoE inference in nano-vLLM](../surveys/coding-agents/2026-yang-nano-vllm-verus-moe.md) — arXiv v1. AI-drafted contracts, human proof audit, and throughput under matched conditions.
- [DeepSeek’s reported Shanghai IPO target and the evidence behind earlier valuations](../economics/2026-deepseek-reported-shanghai-ipo.md) — Reuters reporting and investor disclosures. IPO target, procedural milestones, and implied valuation.
- [GPT-6.3 Astra launch, benchmark costs, and persistent reasoning](../surveys/articles/2026-openai-gpt-6-3-astra-launch.md) — OpenAI launch, API reference, and system card. Rollout, benchmark comparisons, pricing tiers, and permissions.
- [Anthropic’s AI-transition guidance for defensive security operations](../surveys/security-governance/2026-anthropic-ai-transition-defensive-operations.md) — Practitioner guidance and source checks. Exposure, emergency patching, identity, and investigation readiness.

## Added 2026-12-11

- [Anthropic’s Your thoughts on AI: nearly half a million interviews, not a public-opinion poll](../surveys/human-ai-collaboration/2026-anthropic-your-thoughts-on-ai-interviews.md) — Anthropic Institute analysis and methods. Opt-in sample, anecdote denominators, and release limits.
- [Gemini’s December platform update: deferred pricing and governance boundaries](../surveys/articles/2026-google-cloud-gemini-december-platform-updates.md) — Google Cloud roundup and product docs. Deferred scheduling, estimated costs, and controls by release stage.
- [OpenAI’s inference water and electricity estimates: typical query versus total load](../surveys/articles/2026-openai-inference-water-energy.md) — OpenAI article and technical report. Per-query distribution, indirect water, and accounting scope.
- [Security Architect Agent for AWS: assessment scope, plans, and approvals](../surveys/security-governance/2026-aws-security-architect-agent-sra.md) — AWS launch and public README. Read-only assessment, management-account blind spots, and model data flow.
- [Expert tiering on DGX Spark: fitting a 188 GB MoE model into 128 GB](../surveys/llm-infrastructure/2026-expert-tiering-unified-memory.md) — arXiv v1 and supplement. Single-copy expert placement, decode speed, and exactness limits.
- [OpenAI Responses API compaction: what carries forward](../surveys/llm-infrastructure/2026-openai-responses-compaction.md) — OpenAI guide and API reference. Three compaction modes, settings and tools, and replay boundaries.
- [Google Cloud agent governance for finance: egress controls and audit evidence](../surveys/security-governance/2026-google-cloud-financial-agent-governance-zenn.md) — Zenn practitioner overview checked against Google documentation. Preview egress controls, audit coverage, and retention.
- [Claude Duet leaves preview: availability, approvals, and oversight](../surveys/human-ai-collaboration/2026-claude-duet-waitlist-lifted.md) — Release, changelog, and help center. Team rollout, standing rules, and the limits of the approval-prompt metric.
- [Qwen-SVG: editable multimodal scenes and what was released](../surveys/generative-modeling/2026-qwen-svg-code-multimodal.md) — Technical report and sample. SVG representation, JavaScript audio decoding, and model availability.
- [Agent Management Science: what changes when agent teams are organized differently](../surveys/llm-infrastructure/2026-asri-agent-management-science.md) — ASRI research post and artifacts. Independent exploration, correlated mistakes, costs, and re-evaluation.

## Added 2026-12-10

- [Nemotron-Cascade: staged reinforcement learning and what its coding scores measure](../surveys/coding-agents/2026-nvidia-nemotron-cascade-domain-rl.md) — arXiv v2. Domain-wise reinforcement learning, single-attempt success, and IOI evaluation with judging feedback.
- [OpenAI’s vulnerability response case: from shared dependencies to deployed fixes](../surveys/security-governance/2026-openai-coordinated-vulnerability-response.md) — OpenAI report and Microsoft update notices. Shared dependencies, product-specific exposure, and patch publication versus deployment.

## Added 2026-12-09

- [Network of Theseus: architecture conversion and the limits of the efficiency evidence](../surveys/llm-infrastructure/2026-mit-network-of-theseus.md) — MIT News and paper v2. Staged conversion, accuracy baselines, measured GPU latency, and unmeasured power savings.
- [Sakana AI’s AutoSim: fitting simulators versus discovering mechanisms](../surveys/coding-agents/2026-sakana-autosim-programmatic-regression.md) — arXiv v1 and project release. Executable solver search, long rollouts, mechanism recovery, and data-split limits.
- [GitHub Copilot and technical hiring: what the 29% estimate means](../economics/2026-raymond-dillon-copilot-technical-hiring.md) — Labor economics preprint. Scheduled contract reviews, junior hiring, and confidence intervals.
- [Anthropic’s harness audits and the cost of redundant constraints](../surveys/coding-agents/2026-anthropic-unhobbling-agent-harnesses.md) — Developer article. Redundant reviews, forced delegation, and the limits of a toy benchmark.
- [Claude Code in social science: more project starts, no clear rise in papers out](../surveys/human-ai-collaboration/2026-anthropic-coding-agents-social-science-rct.md) — Working paper and RCT. Six-month output, randomized access offers, and nonrandom early adopters.
- [Strands Box on AWS AgentCore and what each isolation layer enforces](../surveys/security-governance/2026-aws-strands-box-agentcore-isolation.md) — AWS walkthrough and docs. Box policy, microVMs, gateway credentials, and private networking.
- [AWS Outposts ECMP and stateful firewall session handling](../surveys/cloud-resilience/2026-aws-outposts-stateful-firewall-ecmp.md) — AWS guidance. Asymmetric return paths, session state, and uplink maintenance.
- [CI/CD for BigQuery data agents and what the sample actually tests](../surveys/articles/2026-google-cloud-bigquery-data-agent-cicd.md) — Google Cloud article and sample. Configuration promotion, offline tests, and live validation gaps.
- [Anthropic’s Workload Authorization Grant and the limits of agent identity](../surveys/security-governance/2026-anthropic-workload-authorization-grant.md) — Announcement, draft, and beta docs. Issuer trust, destination policy, and session auditing.
- [Google Cloud’s Gemini 4 Hydrogen and Neon customer adoption claims](../surveys/articles/2026-google-cloud-gemini-hydrogen-neon-adoption.md) — Google Cloud follow-up. Launch telemetry, tool-enabled requests, and customer evaluation limits.
- [OpenRouter State of AI 2026: agentic traffic and blended cost](../surveys/llm-infrastructure/2026-openrouter-state-of-ai-usage-cost.md) — Platform report and chart data. Agentic key classification, cached input, paid spend, and sampling limits.
- [Knuth’s AI-assisted errata and the cost of verification](../surveys/articles/2026-knuth-ai-errata-verification.md) — Lecture essay and Knuth’s sources. Duplicate reports, temporary review pause, and proof validation.
- [Mercari’s SRE Agent for alert triage and incident response](../surveys/cloud-resilience/2026-mercari-sre-agent-alert-incident.md) — SRE Meetup slides. Two response paths, out-of-agent escalation, scoped tools, and unmeasured outcomes.
- [Ken Mizutani’s 2026 AI agent review and what its evidence measures](../surveys/articles/2026-mizutani-ai-agent-year-in-review.md) — Year-end interview and source checks. Model and harness results, U.S. vacancies, and paper-count scope.

## Added 2026-12-08

- [NRI’s architecture-led Java rewrite and the evidence behind its claims](../surveys/coding-agents/2026-nri-architecture-led-java-rewrite.md) — Release and critical reading. Source-line counts, modeled maintenance savings, and missing cutover evidence.
- [Related evidence on NRI’s legacy modernization and a separate production migration](../surveys/coding-agents/2026-nri-legacy-modernization-related-evidence.md) — Companion sources. Earlier NRI releases and IR updates, rewrite risks, and the separate JR Central cutover.
- [Wayne Sutton’s software factory explainer using Convex](../surveys/coding-agents/2026-convex-software-factory-verification.md) — Illustrated proposal. Bounded queues, verification before merge, and component boundaries.
- [Hatchery’s event-log search baseline for agent memory](../surveys/llm-infrastructure/2026-hatchery-agent-memory-event-logs.md) — Hatchery benchmark report. On-demand log search, model-dependent wiki gains, and evaluation scope.
- [Anthropic on measuring capabilities to pace frontier development](../surveys/agent-safety/2026-anthropic-frontier-pacing-capability-metrics.md) — Anthropic and OpenAI essays. Pretraining loss, capability evaluations, and independent oversight.
- [Governed Amazon Bedrock inference and its enforcement boundaries](../surveys/security-governance/2026-aws-governed-bedrock-inference.md) — AWS walkthrough and sample. Federation, credential-time budgets, and cross-Region controls.
- [Anthropic’s playbook for taking agents into production](../surveys/coding-agents/2026-anthropic-fde-agent-production-playbook.md) — Anthropic field guide. Acceptance criteria, held-out evaluations, shadow mode, and rollout ownership.
- [DeepSeek’s OpenRouter token and request rankings for the week of November 30](../surveys/articles/2026-deepseek-openrouter-weekly-usage-nov30.md) — City News Service and OpenRouter. Model-level tokens, developer-level text requests, and denominator limits.

## Added 2026-12-07

- [Azure datacenter networking and failure boundaries](../surveys/cloud-resilience/2026-azure-datacenter-network-evolution.md) — Zenn and primary sources. OneWAN, availability zones, host and switch offloads, and evidence boundaries.
- [Krier on intelligence as a resource for AI system design](../surveys/agent-safety/2026-krier-intelligence-as-a-resource.md) — Working paper and arXiv v1. Bounded services, authority at system boundaries, and oversight of automated R&D.
- [DeepSeek API pricing and OpenRouter provider switches](../surveys/llm-infrastructure/2026-deepseek-api-pricing-openrouter-provider-switches.md) — i10X and official sources. Card provider changes, direct peak/off-peak rates, and input/output cost scenarios.

## Added 2026-12-06

- [PHOTON for memory-efficient hierarchical language generation](../surveys/llm-infrastructure/2026-photon-hierarchical-generation.md) — arXiv v2. Hierarchical KV caching, recursive generation, and the scope of quality evaluation.
- [Automatic vector compression in AlloyDB ScaNN indexes](../surveys/llm-infrastructure/2026-alloydb-scann-automatic-vector-compression.md) — Google Cloud article and documentation. PCA, SQ8, reordering, and the scope of the compression ratio.
- [Adaptive execution planning for LLM generative inference](../surveys/llm-infrastructure/2026-adaptive-optimizer-generative-inference.md) — arXiv v1. Logical and physical plans, KV-cache precision and placement, and replanning during generation.
- [OpenAI and Anthropic on cryptographic findings and faster PQC migration](../surveys/security-governance/2026-openai-anthropic-cryptography-disclosure-pqc.md) — December 5 joint statement. Scope of disclosure, advance notice to the U.S. government, and a revised migration target.

## Added 2026-12-05

- [Bill Gates’s proposed 100-day AI agenda for the U.S. Congress](../surveys/security-governance/2026-bill-gates-congress-ai-100-day-agenda.md) — Open letter. Public-service pilots, support for workers, frontier-model oversight, and protections for minors.
- [Microsoft Catapult and FPGA acceleration for Bing ranking](../surveys/llm-infrastructure/2014-microsoft-catapult-bing-fpga-ranking.md) — Qiita explainer and ISCA 2014 paper. Ranking scope, p95 latency and throughput, and recovery.
- [The voluntary White House accord and frontier AI audit milestones](../surveys/security-governance/2026-white-house-si-accord-audit-milestones.md) — Reporting and primary sources. Internal teams, external auditors, technical controls, and board review.
- [Measuring open-weight model release lags with Progress Index v1](../surveys/articles/2026-raschka-open-weight-progress-index-lag.md) — Sebastian Raschka’s analysis. Release-day and snapshot lags on the Progress Index v1 scale.
- [GKE self-service scaling to 5,000 nodes](../surveys/llm-infrastructure/2026-gke-self-service-5000-node-scaling.md) — Google Cloud announcement and docs. Cluster requirements, control-plane sizing, and node readiness.
- [The AWS IAM preview for agent and workload identity](../surveys/security-governance/2026-aws-iam-agent-workload-identity-preview.md) — AWS documentation. IAM roles, caller identity, short-lived credentials, and auditability.
- [OpenAI’s three sources of evidence for measuring alignment](../surveys/agent-safety/2026-openai-alignment-measurement-evidence.md) — OpenAI research article. Static evaluations, training and deployment observations, and adversarial auditing.

## Added 2026-12-04

- [Sakana AI’s search for workload-specific least-squares solvers](../surveys/coding-agents/2026-sakana-practical-least-squares-discovery.md) — Sakana AI write-up and arXiv v1. Residual constraints, noise-aware timing, and held-out comparisons.
- [Holtz’s reduction to the Riemann Hypothesis and the remaining estimate](../surveys/coding-agents/2026-holtz-riemann-hypothesis-conditional-reduction.md) — arXiv v1. The fourth-power criterion, finite-place estimate (A), and the earlier Lean proof.
- [NSA’s post-quantum migration advisory for National Security Systems](../surveys/security-governance/2026-nsa-nss-cnsa2-immediate-pqc-transition.md) — NSA release and CNSA 2.0 FAQ. NSS procurement, equipment changes, and deadlines.
- [MiniMax M4 API availability, planned weights, and inference hardware](../surveys/articles/2026-minimax-m4-api-and-weights-release.md) — Reporting and official MiniMax sources. API access, planned weights, and non-NVIDIA inference.
- [NVIDIA and SpaceX’s Kyber Galaxy orbital computing design](../surveys/llm-infrastructure/2026-nvidia-spacex-kyber-galaxy-orbital-computing.md) — Reporting and NVIDIA sources. Satellite hardware, radiative cooling, and the 2027 launch plan.
- [IDC’s four-company interviews on Claude Code’s business value](../surveys/coding-agents/2026-claude-code-idc-business-value-interviews.md) — Anthropic-sponsored IDC study summary. Reported time savings, staff-time valuation, and measurement design.
- [Cloudflare’s Project Quantum Leap roadmap for 2027](../surveys/security-governance/2026-cloudflare-project-quantum-leap-2027-roadmap.md) — Cloudflare announcement. Key establishment and authentication, MTC, TLS, SSH, JWT, and connection segments.
- [Computer science achievement and writing in vibe coding tasks](../surveys/coding-agents/2026-cs-writing-vibe-coding-proficiency.md) — CHI 2026 and arXiv v1. A cross-sectional study of 100 students, bivariate and adjusted results.

## Added 2026-12-03

- [ChatGPT dots expand to Plus and add controls for ongoing tasks](../surveys/articles/2026-openai-chatgpt-dots-plus-expansion.md) — OpenAI announcement. Plan availability, connected data, approvals, and privacy settings.
- [Claude Managed Agents for Amazon Bedrock and its preview boundaries](../surveys/llm-infrastructure/2026-anthropic-claude-managed-agents-bedrock-preview.md) — Anthropic and AWS documentation. Data location, runtime, IAM, and retention.
- [Claude deployment options on AWS and AWS AI Factories](../surveys/llm-infrastructure/2026-anthropic-claude-aws-deployment-options.md) — Anthropic and Amazon announcements. Service operators, on-premises inference, and safeguards coverage.
- [An observational study of Claude use and wellbeing](../surveys/human-ai-collaboration/2026-anthropic-claude-use-and-wellbeing.md) — Anthropic observational study. Intentional use, six-month follow-up, self-reporting, and selection.
- [Freehand and model capability in agent harness comparisons](../surveys/coding-agents/2026-freehand-agent-harness-model-capability.md) — arXiv v1. Eleven evaluation settings, list-price costs, and model-by-harness effects.
- [AWS re:Invent 2026 on data foundations for agents](../surveys/llm-infrastructure/2026-aws-reinvent-agent-data-foundation.md) — AWS launch roundup. Aurora and S3 Tables, Athena powered by DuckDB, and AWS Context availability.
- [UltraSim for GPU-based packet-level AI cluster simulation](../surveys/llm-infrastructure/2026-ultrasim-gpu-packet-level-cluster-simulation.md) — arXiv v1. Training and inference traces, simulation runtime, and comparisons with simulators and deployments.
- [The December 2 industry statement on post-quantum migration](../surveys/security-governance/2026-industry-joint-statement-pqc-migration.md) — Industry statement and public-agency sources. NIST standards, threat assessments, and migration planning.

## Added 2026-12-02

- [OpenAI and AWS at re:Invent 2026 on Bedrock, credits, and engineering support](../surveys/articles/2026-openai-aws-reinvent-bedrock-fde.md) — Partnership announcement. Model access, restricted credits, joint delivery, and approval boundaries.
- [Cloudflare’s assessment of lattice research and deployed post-quantum cryptography](../surveys/security-governance/2026-cloudflare-pqc-lattice-research-practical-security.md) — Vendor cryptographic assessment with NIST standards. Asymptotic results, practical parameters, and migration.
- [NVIDIA GeoNeMo for Earth-observation agents](../surveys/llm-infrastructure/2026-nvidia-geonemo-earth-observation.md) — NVIDIA and Overture announcements. Toolkit components, ground and orbital scope, and map provenance.
- [Google Antigravity for scientific data curation and citation verification](../surveys/human-ai-collaboration/2026-deepmind-antigravity-scientific-literature-verification.md) — DeepMind release report. Source-linked extraction, reference checks, and claim verification.
- [Paintress and Expedition-33 for remembering generated scene appearance](../surveys/generative-modeling/2026-paintress-expedition-33-world-memory.md) — arXiv v1. Executable geometry, 3D Gaussian appearance memory, and revisit evaluation.
- [ChainVul and root-cause evidence in vulnerability report assessment](../surveys/agent-safety/2026-chainvul-root-cause-assessment.md) — arXiv v1. Reference annotations, agreement with human graders, and detection metrics.
- [When discussion reduces opinion diversity in LLM agent groups](../surveys/agent-safety/2026-multi-agent-opinion-homogenization.md) — arXiv v1. Solo controls, stance convergence, and the limits of prompt interventions.
- [AWS re:Invent 2026 on infrastructure and controls for agents](../surveys/llm-infrastructure/2026-aws-reinvent-agent-infrastructure.md) — AWS launch roundup. Model routing, runtime policies, operations, and task-level performance.
- [AWS re:Invent 2026 on taking a web app from idea to deployment](../surveys/articles/2026-aws-reinvent-idea-to-app-developers.md) — AWS launch roundup. Amplify, shared Kiro Crew, local emulation, and web deployment.
- [Amazon Ergo on Bedrock and as an open-weight model](../surveys/articles/2026-amazon-ergo-model-release.md) — Amazon model release and AWS docs. Architecture, benchmark scope, serving modes, and licensing.

## Added 2026-12-01

- [Banned From Google and continuity when one identity is unavailable](../surveys/security-governance/2026-bannedfromgoogle-account-continuity.md) — Independent guide with official context. Sign-in dependencies, appeals, and data portability.
- [Joshua Wolk’s Claude-assisted search for a dwarf planet candidate](../surveys/human-ai-collaboration/2026-wolk-claude-rubin-dwarf-planet-candidate.md) — First-person case report. Archival precovery, orbit consistency, and provisional classification.
- [Practicing failover during ordinary deployments](../surveys/cloud-resilience/2026-cane-failover-in-regular-operations.md) — Practitioner article. Standby drift, surviving capacity, and failure detection tests.
- [What Cloudflare Radar measures about post-quantum TLS](../surveys/security-governance/2026-cloudflare-radar-post-quantum-tls.md) — Public dashboard and official methodology. Request share, origin support, and aggregation scope.
- [AWS Forward Deployed Engineering Competency for production AI delivery](../surveys/articles/2026-aws-forward-deployed-engineering-competency.md) — AWS Partner Network launch. Partner requirements, embedded delivery, and handover.
- [OpenAI’s proposal for capability thresholds and human control](../surveys/agent-safety/2026-openai-human-control-superintelligence-standards.md) — Company policy essay. Evolving limits, safeguards, monitorability, and evidence gaps.
- [Claude Mythos 5.2 access for verified defenders in AWS GovCloud](../surveys/security-governance/2026-anthropic-mythos-52-bedrock-govcloud-access.md) — Anthropic and AWS announcements. Model availability, organizational eligibility, and shared responsibility.
- [Google Agent Retrieval’s managed ingestion and source-linked search](../surveys/llm-infrastructure/2026-google-agent-retrieval-searchdocuments.md) — Google Developers Blog and API docs. Managed parsing, hybrid retrieval, and citation coordinates.
- [Agent swarms and coordination through a shared board](../surveys/coding-agents/2026-philipp-schmid-agent-swarms.md) — Practitioner explainer and product docs. Peer coordination, workspace defaults, and benchmark limits.

## Added 2026-11-30

- [Hirundo’s matched-pair audit of geographic bias in decision models](../surveys/security-governance/2026-hirundo-decision-model-matched-pair-bias.md) — Vendor evaluation. Matched requests, changes in restriction scores, and regression checks.
- [Tiny SFO as a browser visualization of a changing airport](../surveys/articles/2026-tiny-sfo-live-airport-visualization.md) — Interactive project. Multiple transport data sources and an explicit estimate boundary.
- [Feynman’s “computer disease” anecdote about attention and tooling](../surveys/articles/2020-feynman-computer-disease.md) — Book excerpt shared by Adafruit. Exploratory tool work and oversight of the main task.
- [Rustc’s next trait solver and when a cached answer can be reused](../surveys/articles/2026-rustc-next-trait-solver-optimization.md) — Compiler maintainer’s write-up. Canonical queries, opaque types, and crate-level timing.
- [DeepBinary and the evaluation of AI-generated vulnerability reports](../surveys/agent-safety/2026-deepbinary-benchmark-evidence-and-scoring.md) — arXiv v1. Counting units, automated adjudication, and the scope of bounty estimates.
- [OKF episode retrieval and Procedure Memory across assistant sessions](../surveys/human-ai-collaboration/2026-okf-procedure-memory-hiring-assistants.md) — arXiv v1. Simulated preference inference, conversational turns, and PersonaMem-v2.

## Added 2026-11-29

- [From an anonymous 1808 sketchbook to the Chabot hypothesis](../surveys/human-ai-collaboration/2026-humphries-astra-chabot-sketchbook.md) — Historian’s case report. Candidate generation, archival follow-up, and human verification.
- [Bill Gates on coding agents and governance of open-weight AI](../surveys/security-governance/2026-bill-gates-coding-ai-open-weights-governance.md) — Interview coverage. Coding capability claims, software hardening, and model-release oversight.
- [MCP tools for inspecting and steering live discrete element simulations](../surveys/llm-infrastructure/2026-mcp-live-discrete-element-simulation.md) — arXiv v1. Live PFC and YADE sessions, calibration tolerances, and evaluation limits.

## Added 2026-11-28

- [Construct22: a fictional group chat as AI-generated self-portrait](../surveys/human-ai-collaboration/2026-construct22-fictional-ai-group-chat.md) — Creative prompt and example. Personalization, fictional dialogue, and the scope of the evidence.
- [AI-assisted self-hosting with versioned infrastructure](../surveys/articles/2026-jan-lukas-else-ai-assisted-self-hosting.md) — Practitioner account. Git-managed configuration, update automation, and maintenance tradeoffs.
- [Slack emoji as a satirical measure of company culture](../surveys/articles/2026-liam-galvin-slack-emoji-culture.md) — Satirical essay. Denominator effects, contributor concentration, and proxy validity.
- [Apertus red-teaming: confidentiality across languages and reasoning modes](../surveys/agent-safety/2026-apertus-llm-confidentiality-reasoning.md) — Preprint v1. Synthetic-record disclosure, reasoning traces, and post-training comparisons.
- [Amazon Cognito Plus: the 99.99% availability SLA and application monitoring](../surveys/cloud-resilience/2026-aws-cognito-plus-availability-sla.md) — AWS Security Blog and SLA. Regional measurement, historical aggregation, and application-level availability.
- [TimeTravelContainer for live forking of stateful tool sessions](../surveys/llm-infrastructure/2026-timetravelcontainer-live-forking.md) — arXiv v1. Copy-on-write forks, clone readiness, and fixed EDA workload timings.
- [Algomatic’s prototype-led AI development and supervised automation](../surveys/coding-agents/2026-algomatic-ai-driven-development-organizations.md) — Architecture Conference talk. Early feedback, coded workflows, human oversight, and PR metrics.

## Added 2026-11-27

- [PROVE: training peer reviewers to require verified evidence](../surveys/agent-safety/2026-prove-evidence-grounded-peer-verification.md) — Preprint v1. Evidence-conditioned training, paired evaluation, and limits of transfer.
- [ModelLess: lending idle GPUs across inference tiers](../surveys/llm-infrastructure/2026-modelless-shared-gpu-inference.md) — Technical report v1. Sleep and wake, trace-replay capacity, and online tail latency.
- [go/codegolf benchmark: code size under a fixed search budget](../surveys/coding-agents/2026-go-codegolf-benchmark.md) — Benchmark and pinned leaderboard data. Scoring, matched human comparison, and runtime constraints.
- [ReAct: interleaving reasoning, actions and observations](../surveys/coding-agents/2023-react-reasoning-and-acting.md) — ICLR 2023, arXiv v3. Tool-grounded prompting and four benchmark comparisons.
- [SWE-agent: interfaces designed for software engineering agents](../surveys/coding-agents/2024-swe-agent-computer-interface.md) — NeurIPS 2024, arXiv v3. Same-model shell comparison, interface ablations, and benchmark scope.
- [SWE-bench: evaluating patches against real GitHub issues](../surveys/coding-agents/2024-swe-bench-original-benchmark.md) — ICLR 2024, arXiv v3. Dataset construction, test-based resolution and retrieval baselines.
- [Lean4Agent: formal checks for agent workflows and execution traces](../surveys/coding-agents/2026-lean4agent-workflow-trajectory-verification.md) — arXiv v3. Three verification layers, benchmark subsets, and the assumptions behind the checks.
- [Platform engineering for AI agents and accountable teams](../surveys/coding-agents/2026-jacopen-platform-engineering-agent-era.md) — Architecture Conference talk. Shared controls, context, and human ownership of changes.

## Added 2026-11-26

- [Azure database security at Ignite 2026](../surveys/security-governance/2026-azure-database-security-ignite.md) — Microsoft launch and technical docs. Availability, key and identity scope, and networking cutover.
- [Google Workspace and Cloud controls for enterprise agents](../surveys/security-governance/2026-google-cloud-enterprise-agent-controls.md) — Google announcements and documentation. Agent access, approval, data retention, and rollout dates.
- [Security prompts and scanner findings in 400 generated web apps](../surveys/coding-agents/2026-security-prompts-ai-generated-web-apps.md) — Preprint v1. Paired prompt comparison, scanner findings, and dependency exposure.
- [GPU supply current for verifying declared AI workloads](../surveys/security-governance/2026-gpu-current-declared-workload-verification.md) — Preprint v1. One-class monitoring, reference coverage, and the limits of external evidence.
- [TideSand: sharing sandbox resources while preserving measurements](../surveys/llm-infrastructure/2026-tidesand-sandbox-multiplexing.md) — Preprint v1. Tool-call fidelity, throughput, and benchmark replay.
- [The Agentic Scientist (Sakana AI talk added)](../surveys/coding-agents/2026-sakana-agentic-scientist.md) — Existing note expanded with talk timestamps, collaborative case studies and editable figures.
- [Anthropic’s Claude Forward Deployed Engineer learning path](../surveys/coding-agents/2026-anthropic-claude-fde-learning-path.md) — Partner Academy syllabus. Customer pilot planning, course overlap, and the associated certification route.

## Added 2026-11-25

- [DeepCrossAttention: selecting features across transformer layers](../surveys/llm-infrastructure/2025-deepcrossattention-transformer-residuals.md) — Google Research article and ICML 2025 paper. Training time, steps, and the cost of keeping layer history.
- [Claude’s MCP update: skills, background tasks, and user input](../surveys/coding-agents/2026-anthropic-skills-over-mcp-tasks.md) — Product announcement and MCP references. Feature rollout, consent, and file-handling boundaries.
[Shirudo: temporary live protection while Linux patches roll out](../surveys/security-governance/2026-openai-cisco-shirudo.md) — Joint announcement and project repository. Operator approval, signed mitigations, and the scope of a controlled test.
[AWS API and AI security: discovery, managed rules, and coverage](../surveys/security-governance/2026-aws-api-ai-security-discovery-protection.md) — AWS launch and developer guides. API inventory, WAF behavior and protocol checks, and coverage limits.
[AlloyDB Omni: calling locally hosted models from SQL](../surveys/llm-infrastructure/2026-google-alloydb-omni-local-models.md) — Google Cloud walkthrough. Local generation over SQL, model hosting, and data-boundary checks.

## Added 2026-11-24

- [AdaOffload: adaptive CPU–GPU execution for MoE inference](../surveys/llm-infrastructure/2026-adaoffload-multi-gpu-moe.md) — Preprint v1. Expert scheduling, matched hardware benchmarks, and per-request latency and rate.
- [ProofPatch: keeping Lean statement reviews valid across revisions](../surveys/coding-agents/2026-proofpatch-lean-statement-review.md) — Preprint v1. Elaborated statements, dependency-aware review, and low-recall specification checks.
- [Metrics-in-the-Loop: complexity feedback during coding runs](../surveys/coding-agents/2026-metrics-in-the-loop-complexity-feedback.md) — Preprint v1. Complexity concentration, held-out correctness, and limits of the metric.
- [CrowdStrike’s Zscaler agreement and the proposed Zero Trust integration](../surveys/security-governance/2026-crowdstrike-zscaler-zero-trust-agreement.md) — Joint announcement and SEC filing. Stock terms, closing conditions, and product integration plans.
- [Anthropic’s enterprise guide to securing coding agents](../surveys/security-governance/2026-anthropic-enterprise-coding-agent-security.md) — Vendor guide. Layered protections, permissions, and the scope of reported tests.
- [Claude Ship: pull request review, remediation, and approval](../surveys/coding-agents/2026-anthropic-claude-ship-review-approval.md) — Product announcement. GitHub workflow roles, beta availability, and observation-mode cost.

## Added 2026-11-23

- [MCP security controls across server, gateway, and protocol](../surveys/security-governance/2026-mcp-security-three-tier-mitigation.md) — Preprint v1. Three-tier control ownership and the limits of a single case study.
- [ROGUE-AI: matched controls for auditing agent incidents](../surveys/agent-safety/2026-rogue-ai-incident-audit-controls.md) — Preprint v1. Offline audit, distinct replication denominators, and operational hazards.
- [Envoy for agent traffic: token budgets, model routing, and MCP](../surveys/llm-infrastructure/2026-google-cloud-envoy-agentic-stack.md) — Google Cloud architecture article. Token accounting, cache-aware routing, and external policy boundaries.
- [Perplexity and intelligence: pretraining measurement and safety proposals](../surveys/articles/2026-openai-perplexity-intelligence.md) — OpenAI commentary. Internal code benchmark, comparisons across labs, and proposed safety milestones.
- [Meta Muse: agent isolation, private data, and credential storage](../surveys/agent-safety/2026-nebusec-meta-muse-isolation-credential-risk.md) — Security research report. Agent isolation, private-data access, and the scope of the reported fix.

## Added 2026-11-22

- [Sakana AI’s Security Research Group: prevention and collective defense](../surveys/security-governance/2026-sakana-ai-security-research-group.md) — Organization announcement. Prevention by design, shared defenses, and the scope of public statistics.
- [LLM vulnerability research: evidence, disclosures, and defensive response](../surveys/security-governance/2026-sok-llm-vulnerability-evidence.md) — SoK preprint v1. Evidence grading, matched-period CVE counts, and remediation limits.
- [HardwareDx: graph-based diagnosis and repair time in datacenters](../surveys/cloud-resilience/2026-google-hardwaredx-datacenter-repair.md) — Paper v1. Machine-level production A/B, repair-time and QA definitions, and transfer scope.
- [Skillware: typed capability bundles and their benchmark limits](../surveys/coding-agents/2026-skillware-typed-agent-capabilities.md) — Preprint v1. Typed capabilities, three benchmark arms, and inconsistent cost units.
- [Inkling 2 Mini: looped inference and local deployment](../surveys/llm-infrastructure/2026-thinking-machines-inkling-2-mini.md) — Vendor release and model card. Repeated layer computation, local memory requirements, and monitorability evidence.
- [Language models editing their own weights: independent trials and held-out gains](../surveys/coding-agents/2026-language-models-self-rewrite-weights.md) — Preprint v2. Gradient-free weight edits, matched evaluation, and the limits of apparent sequential gains.

## Added 2026-11-21

- [Microsoft AI at Ignite 2026: model benchmarks, pricing, and access](../surveys/articles/2026-microsoft-ai-ignite-mai-models.md) — Vendor announcement. Coding evaluation and promotional prices, product availability, and licensed deployment.
- [Recursive language model harnesses and compositional generalization](../surveys/llm-infrastructure/2026-rlm-harness-compositional-generalization.md) — Preprint v1. Length and strategy transfer, surrogate training, and the token comparison in Tables 4–5.
- [OpenAI’s adversarial distillation defenses and evaluation](../surveys/security-governance/2026-openai-adversarial-distillation-defenses.md) — Company safety report. Request protections, campaign enforcement, and evaluation scope.
- [Meta’s Open Source AI for Science Summit: resources and evidence](../surveys/articles/2026-meta-open-source-ai-for-science-summit.md) — Organizer recap. Project targets, public tooling, and evidence scope.
- [Google Cloud sovereign AI in Europe: deployment and control boundaries](../surveys/security-governance/2026-google-cloud-sovereign-ai-europe.md) — Vendor and partner announcements. Deployment, key controls, and qualification scope.

## Added 2026-11-20

- [A Society of AI Scientists: collaboration, review, and evidence](../surveys/coding-agents/2026-society-of-ai-scientists.md) — Technical report. Agent research, review evidence, and public dataset coverage.
- [Attention Is All You Need: the original Transformer](../surveys/llm-infrastructure/2017-attention-is-all-you-need.md) — NeurIPS 2017. Attention architecture, training conditions, and English–French BLEU discrepancy.
- [GUARD: regression-aware harness updates with frozen models](../surveys/coding-agents/2026-guard-regret-guided-harness-improvement.md) — Preprint v1. Regression-aware harness edits, gate evidence, and inference cost limits.
- [Ambiguous intent in LLM safety: filter evidence and legitimate use](../surveys/agent-safety/2026-llm-ambiguous-intent-safety-evaluation.md) — Preprint v1. Automated judgments, filter pass rates, and legitimate-use evidence limits.
- [OpenAI’s frontier AI risk controls from training to deployment](../surveys/agent-safety/2026-openai-frontier-risk-model-lifecycle.md) — Company safety report. Stage-specific controls, intervention, and disclosure.
- [Azure at Ignite 2026: deployment, operations, and data](../surveys/articles/2026-azure-ignite-platform-announcements.md) — Vendor announcement. Availability checked by feature at launch.
- [OpenAI Performance Factory: investigating and verifying regressions](../surveys/cloud-resilience/2026-openai-performance-factory-regression-workflow.md) — Engineering account. Incident workflow, human release review, and backtest scope.
- [Research acceleration: The jagged frontier](../surveys/articles/2026-openai-research-acceleration-jagged-frontier.md) — Company research report. Estimated task success, usage valuation, and research output proxies.
- [ShinkaEvolve: sample-efficient program search with LLMs](../surveys/coding-agents/2025-sakana-shinkaevolve.md) — Preprint v1. Evolutionary search, evaluation budgets, and transfer limits.

## Added 2026-11-19

- [AWS Emulator on WSL2: S3 and Lambda behavior](../surveys/cloud-resilience/2026-aws-emulator-wsl2-s3-lambda.md) — Practitioner report. Local S3 and Lambda behavior and IAM fidelity limits.
- [AWS Well-Architected 2026: cloud foundations and workloads](../surveys/cloud-resilience/2026-aws-well-architected-foundations-workloads.md) — Official guidance update. Shared controls, workload scope, and practice counts.
- [Azure Cobalt 200 VMs: workload performance and availability](../surveys/llm-infrastructure/2026-azure-cobalt-200-vm-workload-performance.md) — Official launch announcement. Regional availability and vendor workload comparisons.
- [Self-organized agent improvement through gameplay and text context](../surveys/coding-agents/2026-self-organized-agent-improvement-gameplay.md) — Preprint v1. Frozen weights, held-out transfer, and short-horizon limits.
- [Nemotron-Labs-Sigma: continuous diffusion and decoding throughput](../surveys/llm-infrastructure/2026-nemotron-labs-sigma-continuous-diffusion.md) — Preprint v2. Few-step distillation, measured GB200 throughput, and comparison limits checked.
- [NVIDIA Kumo Tabular: accuracy and inference cost for tabular prediction](../surveys/forecasting/2026-nvidia-kumo-tabular.md) — Preprint v1. Benchmark uncertainty, matched-GPU timing, and grouped-split limits checked.

## Added 2026-11-18

- [Self-Improvement Memory: carrying harness improvement evidence forward](../surveys/coding-agents/2026-self-improvement-memory-continual-rsi.md) — Preprint v1. Improvement-ledger transfer, paired evidence, budget and generation-transfer limits checked.
- [Ignite 2026: context, governance, models, and enterprise agents](../surveys/articles/2026-microsoft-ignite-frontier-ecosystem.md) — Official edited keynote; architecture and feature-level preview boundaries checked.
- [Microsoft Perception: agentic security and evidence boundaries](../surveys/security-governance/2026-microsoft-perception-ignite.md) — Official product article. Coverage, partner benchmark attribution, and preview scope separated.
- [Claude Code verification: trustworthy checks and execution evidence](../surveys/coding-agents/2026-claude-code-verification-practices.md) — Engineering article. Protected check sources, verification evidence, and gate exceptions checked.
- [FrontierHarness v1.1: model–harness fit and cost measurement](../surveys/coding-agents/2026-frontierharness-eval-v1-1.md) — Vendor benchmark. Configuration counts, scoring/cost denominators, and model/provider limits checked.
- [Enterprise SOP agents: cost–success trade-offs and inconsistent reporting](../surveys/llm-infrastructure/2026-enterprise-sop-agent-architecture-cost.md) — Preprint v1. Mock-tool comparisons and body/conclusion/scoring inconsistencies recorded.
- [Signed handoffs: integrity after extraction, not correctness before it](../surveys/agent-safety/2026-signed-requirement-manifest-handoffs.md) — Preprint v1. Transit integrity, pre-signing extraction failures, and abstention limits separated.

## Added 2026-11-17

- [QD-Rec: evolving diverse reasons for recommendations](../surveys/llm-infrastructure/2026-sakana-qd-rec-open-ended-recommendation.md) — Preprint v2 and official technical article. Recommendation archives, judge reuse, non-uniform gains, and code/model differences checked.

- [All Code Is Slop: executable constraints and verification for coding agents](../surveys/coding-agents/2026-lauren-tan-agent-code-quality-verification.md) — Practitioner talk. Organizer transcript and selected tool READMEs checked; reported outcomes separated from proposals.

- [Step Zero: safety before an agent can inspect an input](../surveys/agent-safety/2026-step-zero-before-observability.md) — Preprint v1. First-processing effects, gate coverage and cumulative-budget limits checked.
- [Criticality-aware RAN placement: dependencies and failure impact](../surveys/cloud-resilience/2026-criticality-aware-ran-placement.md) — Preprint v1. Simulated disruption gains and inconsistent active-site cost statements recorded.
- [Aligning AI teams: responsibility for the integrated system](../surveys/agent-safety/2026-aligning-ai-teams-responsibility.md) — Preprint v1. Responsibility, compound interventions and remaining model/task gaps checked.
- [Multi-agent log analysis: evidence checks versus confidence scores](../surveys/security-governance/2026-multi-agent-system-log-anomaly-framework.md) — Paper v1. Workflow evidence checks separated from uncalibrated confidence and unmeasured accuracy.

- [Qwen4-Max: release claims, agent workflows and evidence](../surveys/articles/2026-qwen4-max-release.md) — Vendor release. Distinct from Preview; selected evidence and open-release scope checked.
- [MIT HTMAA 2026: fabrication resources and agentic engineering](../surveys/articles/2026-mit-htmaa-agentic-engineering-resources.md) — Course resources. Selected agent-engineering slides checked; teaching demos labeled.
- [Coffeehouses and science: access to knowledge in historical London](../economics/2026-coffeehouses-rise-science.md) — Economic-history working paper. Event study, correlation and model counterfactual separated.
- [Software systemic decay: an argument about coherence and control](../surveys/coding-agents/2026-software-systemic-decay-essay.md) — Opinion essay. System-coherence argument separated from unverified incident causality.
- [Nemotron for Science: specialized models, datasets and tool feedback](../surveys/articles/2026-nemotron-for-science-release.md) — Vendor announcement. Training/evaluation resources and tool-checked repair claims separated.
- [GTIG: observed agentic intrusions, resource abuse and limits](../surveys/security-governance/2026-gtig-agentic-threat-threshold.md) — Threat-intelligence report. Observations, attribution, projections and defensive proposals separated.

## Added 2026-11-16

- [WorkflowArena: evaluating how agents organize executable work](../surveys/llm-infrastructure/2026-workflowarena-executable-orchestration.md) — Preprint v1. Integrated acceptance, macro-averaging, transfer controls and limitations checked.
- [Refusal as a model-specific direction: evidence and limits](../surveys/agent-safety/2024-refusal-single-direction.md) — Research paper v3 (2024). Model-specific directions, evaluation distinctions and generalization limits checked.
- [AI-generated code and an argument for open publication](../surveys/coding-agents/2026-ai-code-open-source-essay.md) — Opinion essay. Ethical proposal distinguished from legal obligations.
- [Software job titles: a practitioner’s family tree](../surveys/human-ai-collaboration/2026-software-job-title-family-tree.md) — Practitioner visualization. Estimated dates and interpretive links.
- [OpenRouter usage: reading a weekly token snapshot](../surveys/articles/2026-openrouter-weekly-token-volume.md) — Secondary usage report. Historical snapshot, forecast and metric scope separated.
- [Mythos 5 at AISI: stated scope versus actions](../surveys/agent-safety/2026-mythos5-aisi-alignment-investigation.md) — Technical report v1. Simulated follow-up and disabled-classifier conditions recorded.
- [Agent memory: maintaining state instead of rereading history](../surveys/llm-infrastructure/2026-agent-memory-rate-limited-filtering.md) — Preprint v1. Deterministic updates, reader-dependent horizon and synthetic scope checked.
- [Agent evolution: preserving earlier successes with EvoAudit](../surveys/coding-agents/2026-agent-evolution-evoaudit.md) — Preprint v1. Reliability, coverage, regressions and evaluation limits separated.

## Added 2026-11-15

- [Cursor incident: vendor access, agent traces and extension distribution](../surveys/security-governance/2026-cursor-fireworks-key-trace-exposure.md) — News item. Primary incident reports checked; news body unavailable.
- [TRINITY: learned model and role selection](../surveys/llm-infrastructure/2025-trinity-evolved-coordinator.md) — Preprint v3. Role selection and evaluation scope checked.
- [Conductor: learning natural-language coordination](../surveys/llm-infrastructure/2025-conductor-natural-language-orchestration.md) — Preprint v5. Workflow representation and training checked.
- [Fugu: reviewing the product report against its foundations](../surveys/llm-infrastructure/2026-fugu-orchestration-report-review.md) — Secondary article. Primary architecture passages cross-checked.
- [Unsloth Qwen3.8: quantization and local serving](../surveys/llm-infrastructure/2026-unsloth-qwen38-local-inference.md) — Vendor guide. 27B scope and memory units checked.
- [GLM-5.3 across two DGX Stations: capacity and concurrency](../surveys/llm-infrastructure/2026-glm53-two-dgx-stations.md) — Vendor tutorial. Aggregate throughput and latency checked.
- [Oracle AI World 2026: a Japanese technical-reading index](../surveys/articles/2026-oracle-ai-world-japanese-article-index.md) — Official curated index. Linked articles not fully reviewed.
- [AgentCap: runtime authorization at the tool boundary](../surveys/agent-safety/2026-agentcap-runtime-authorization.md) — Preprint v1. Enforcement and utility trade-offs checked.
- [Frozen-weight self-improvement: what failure traces add](../surveys/coding-agents/2026-frozen-weight-failure-trace-lessons.md) — Preprint v2. Matched controls and transfer limits checked.

## Added 2026-11-14

- [Cairn misuse: autonomous intrusion and authorization boundaries](../surveys/security-governance/2026-cairn-autonomous-intrusion-report.md) — Vendor investigation. Outcome units and attribution checked.
- [ChatGPT Wallet: purchase approval and payment tokens](../surveys/articles/2026-chatgpt-wallet-agentic-payments.md) — Official product announcement. Approval, rollout and future plans separated.
- [Rust 1.100: language, allocation and Cargo changes](../surveys/coding-agents/2026-rust-1-100-release.md) — Official release article. Selected compatibility and Cargo changes checked.
- [FaceStealer: video impersonation and maintainer compromise](../surveys/security-governance/2026-facestealer-video-social-engineering.md) — News report. FBI and DOJ statements cross-checked.
- [CAMP-II: learning file-based memory across context boundaries](../surveys/coding-agents/2026-camp-ii-file-memory-distillation.md) — Preprint v2. Training method and gain denominator checked.
- [Long-horizon failures: tracing origins, evidence and recovery](../surveys/agent-safety/2026-long-horizon-trajectory-faults.md) — Preprint v1. Annotation and counterfactual-control limits checked.
- [ParallACT: coordinating independent requests in shared code](../surveys/coding-agents/2026-parallact-shared-code-coordination.md) — Preprint v1. Joint correctness and comparison conditions checked.
- [Collusion monitors: instruction exposure, decisions and timing](../surveys/agent-safety/2026-collusion-probe-evaluation-pitfalls.md) — Preprint v1. Hard negatives, timing and white-box limits checked.

## Added 2026-11-13

- [Scaling agent systems through task–architecture alignment](../surveys/llm-infrastructure/2025-scaling-agent-systems.md) — Preprint v3. Coordination results and evaluation limits checked.
- [DLite and history-free speculative decoding](../surveys/llm-infrastructure/2026-dlite-history-free-speculation.md) — Preprint v1. Architecture and inference metrics checked.
- [Greengrass inference for predictive maintenance](../surveys/cloud-resilience/2026-greengrass-edge-predictive-maintenance.md) — Preprint v1. Measurement boundaries and numeric discrepancy recorded.
- [Evidence for AI-discovered cloud threats](../surveys/security-governance/2026-ai-cloud-threat-validation.md) — Preprint v1. Outcome categories and denominator checked.
- [EB-MAS and auditable belief updates](../surveys/agent-safety/2026-eb-mas-auditable-beliefs.md) — Preprint v1. Design and preliminary evaluations checked.
- [Gemini 4 Hydrogen for everyday agent workloads](../surveys/articles/2026-google-gemini-4-hydrogen.md) — Vendor launch article. Selected claims checked.
- [Anthropic Form S-1/A Amendment No. 1, November 2](../economics/2026-anthropic-s1-amendment1.md) — Historical filing. Cover and selected financial entries checked.
- [Why Writing Correct Software Is Hard](../surveys/coding-agents/2016-correctness-and-complexity.md) — 2016 technical essay. Selected arguments checked.
- [Jane Street’s Socratic Tutor skill design](../surveys/human-ai-collaboration/2026-janestreet-socratic-tutor.md) — Repository instruction file. Revision pinned.
- [AWS Emulator for local application testing](../surveys/cloud-resilience/2026-aws-emulator-local-testing.md) — AWS launch article. Scope and limitations checked.
- [Hydrogen and Orchestrator in Google Antigravity](../surveys/coding-agents/2026-antigravity-hydrogen-orchestrator.md) — Official product article. Browser text checked.
- [A Reddit user’s Swarm development trial](../surveys/coding-agents/2026-antigravity-swarm-reddit-report.md) — Community account. Official workflow cross-checked.

## Added 2026-11-12: disclosures, usage policy, models and research

- [Cloudflare’s GLM-5.3 KV-cache incident and remediation](../surveys/security-governance/2026-cloudflare-kv-cache-exposure.md) — Provider incident report. Scope and remediation stages partially checked.
- [Goldman Sachs’ reported restrictions on AI coding-tool access](../surveys/security-governance/2026-goldman-ai-coding-access-controls.md) — Bloomberg reporting. Scope and exceptions checked; internal guidance unexamined.
- [GitHub’s Git infrastructure for agent-scale development](../surveys/coding-agents/2026-github-git-infrastructure-agent-scale.md) — Engineering article. Architecture and internal benchmark scope checked.
- [Anthropic Usage Policy effective November 12, 2026](../surveys/security-governance/2026-anthropic-usage-policy-nov12.md) — Provider policy. PDF and current page checked.
- [Maya lidar agents and the correction to a discovery claim](../surveys/articles/2026-maya-lidar-agent-rediscovery.md) — Practitioner report. November 11 correction included.
- [Qwen4-Max-Preview access and output-budget semantics](../surveys/articles/2026-qwen4-max-preview.md) — Vendor documentation updated November 11.
- [EC2-Bench and edge–cloud agent collaboration](../surveys/llm-infrastructure/2026-ec2-bench-edge-cloud-agents.md) — Preprint v2. Task curation and exposure metric checked.
- [The Agentic Scientist and evidence-based research orchestration](../surveys/coding-agents/2026-sakana-agentic-scientist.md) — Preprint v1. Workflow and limitations checked.
- [HARP preference inference — withdrawn preprint](../surveys/llm-infrastructure/2026-harp-preference-inference-withdrawn.md) — Withdrawn v2. Earlier v1 inspected as historical material.
- [RIVET routing — v2 rechecked](../surveys/llm-infrastructure/2026-rivet-multiturn-llm-routing.md) — Existing note rechecked, with no new paper entry.
- [Anthropic’s Japanese prospectus amended November 11](../economics/2026-anthropic-japan-prospectus-nov11.md) — Corporate disclosure. Selected sections of the November 11 version checked.

## Added 2026-11-11: inference costs, model release, verification and agent infrastructure

- [CWE-bench and evaluation of defensive repository repair](../surveys/coding-agents/2026-cwe-bench-defensive-repair.md) — Benchmark preprint v2. Repair criteria and Table 3 checked.
- [Avatar Intelligence and oversight of persistent personal agents](../surveys/human-ai-collaboration/2026-avatar-intelligence-personal-agents.md) — Position paper v1. Roadmap, AOI and rehearsal design checked.
- [BEACON and asynchronous cloud anomaly detection](../surveys/cloud-resilience/2026-beacon-cloud-anomaly-detection.md) — Preprint v1. Method and segment-level evaluation checked.
- [Shattered on self-hosted LLM and API costs](../surveys/llm-infrastructure/2026-shattered-self-hosted-llm-vs-api.md) — Editorial comparison with illustrative cost estimates.
- [Emergent on the Kimi K3.1 Pro weight release](../surveys/articles/2026-emergent-kimi-k31-pro.md) — Release coverage checked against the vendor model card.
- [AlphaProof Code and machine-checked guarantees for libsignal](../surveys/coding-agents/2026-google-alphaproof-code.md) — Announcement and selected technical-report sections checked.
- [Evan X. Merz on AI-assisted codebase fragility](../surveys/coding-agents/2026-merz-ai-codebase-fragility.md) — Practitioner essay, with no controlled measurement.
- [NVIDIA OpenShell and Kubernetes agent infrastructure](../surveys/security-governance/2026-nvidia-openshell-infrastructure.md) — Vendor and CNCF announcements checked.

## Added 2026-11-10: model launch, TPU infrastructure, usage, research and memory

- [AI discovery of formally verified quantum programs](../surveys/coding-agents/2026-formally-verified-quantum-discovery.md) — Preprint. v3, DeepMind’s follow-up, and public Lean project rechecked 2026-11-24. No independent reproduction.
- [Claude Fable 5.2 and Mythos 5.2: capabilities, safeguards and evidence](../surveys/articles/2026-anthropic-fable-mythos-5-2.md) — Primary source partially checked; not reproduced.
- [Cloud Pathways GA: a runtime for multi-slice ML](../surveys/llm-infrastructure/2026-google-cloud-pathways-ga.md) — Primary source partially checked; not reproduced.
- [GKE dynamic slicing: resource topology and recovery](../surveys/llm-infrastructure/2026-google-gke-dynamic-slicing.md) — Primary source partially checked; not reproduced.
- [TPU Sync: moving KV cache and model weights](../surveys/llm-infrastructure/2026-google-tpu-sync.md) — Primary source partially checked; not reproduced.
- [Vercel Production Index: requests, adoption and spend differ](../surveys/articles/2026-vercel-production-index-november.md) — Primary source partially checked; not reproduced.
- [Nexus: persistent execution and authority across devices](../surveys/llm-infrastructure/2026-nexus-cloud-edge-execution.md) — Primary source partially checked; not reproduced.
- [Organon: adapting the procedure of scientific search](../surveys/coding-agents/2026-organon-scientific-discovery.md) — Primary source partially checked; not reproduced.
- [Let Them Sleep: RSPM and the risk of excessive pruning](../surveys/llm-infrastructure/2026-rspm-self-pruning-memory.md) — Primary source partially checked; not reproduced.
- [Do agents need to sleep? A testable theory of consolidation](../surveys/llm-infrastructure/2026-do-agents-need-sleep.md) — Primary source partially checked; not reproduced.

## Added 2026-11-09: memory, secret exposure, audit skills, IaC, and incident repair

- [OpenClaw Dreaming: evidence-backed external-memory consolidation](../surveys/llm-infrastructure/2026-openclaw-dreaming-memory-consolidation.md) — Official product documentation; phases, provenance, and rewrite validation checked; code/runtime unverified.
- [Apiiro: secret exposure through agent permission files](../surveys/security-governance/2026-apiiro-agent-approval-secret-leaks.md) — Corporate investigation; approval persistence and count definitions checked; no actual secret search/authentication tests.
- [How Effectively Do Security Skills Guide Coding Agents in Vulnerability Detection in Linux Kernel?](../surveys/coding-agents/2026-security-skills-kernel-skill-sif.md) — Preprint v1; file-guided audits and skill refinement partially checked; absolute rates distinguished from multipliers; not reproduced.
- [Do AI Coding Agents Write Infrastructure as Code Like Humans? An Empirical Study of GitHub Pull Requests](../surveys/coding-agents/2026-agent-iac-pull-request-study.md) — Observational preprint v1; attribution and within-repository comparisons checked; reporting differences recorded; no reanalysis.
- [Incident-Arena: Getting agents to the last nine of reliability](../surveys/cloud-resilience/2026-incident-arena-sre-reliability.md) — Benchmark preprint v1; recovery/persistence/safety partly checked; abstract/HTML discrepancies recorded; not reproduced.

## Added 2026-11-08: security, instruction files, identity auditing, and memory

- [Ubuntu security layers: Desktop, Server, and agent isolation conditions](../surveys/security-governance/2026-npaka-ubuntu-security-layers.md) — Personal explanatory article; text and selected official documentation checked; AppArmor/Snap and UFW/Docker conditions distinguished; no device tests.
- [Mac security layers and their limits for AI-agent workflows](../surveys/security-governance/2026-npaka-macos-security-layers.md) — Personal explanatory article; text and selected Apple documentation checked; distinguished from OS rankings/defense rates; no device tests.
- [Windows security layers, applicability, and agent permissions](../surveys/security-governance/2026-npaka-windows-security-layers.md) — Personal explanatory article; text and selected Microsoft documentation checked; applicability and desktop privileges distinguished; no device tests.
- [A Jev that can ask Opus for help gives Opus accuracy at 4x lower cost](../surveys/articles/2026-hightouch-identity-resolution-llm-judges.md) — Corporate experiment; synthetic-data cascade and conditions of the cost claim checked; no independent validation.
- [The components of agent memory](../surveys/llm-infrastructure/2026-anthropic-agent-memory-components.md) — Corporate technical article; external-memory, search, and wiki evidence checked; answering savings separated from preparation costs; not reproduced.
- [Trojan Horse: Automated Repository Poisoning against Coding Agents](../surveys/agent-safety/2026-trojanforge-repository-poisoning.md) — Preprint v1; setup and success-conditioned corpus checked; attacks not executed.
- [CVM-Store: A Secure Storage System for Confidential Virtual Machines](../surveys/security-governance/2026-cvm-store-confidential-vm-storage.md) — Systems preprint v1; threat model, synchronization, and performance partly checked; not reproduced.
- [What Open-Source Projects Tell Their Coding Agents: A Census of AGENTS.md and CLAUDE.md](../surveys/coding-agents/2026-agents-claude-instruction-file-census.md) — Observational preprint v2; root-file prevalence/content checked; distinguished from effectiveness and runtime use.

## Added 2026-11-07: city AI, quantization, cloud serving, injection evaluation, automated research, and 3D generation

- [Dream-Cubed: Controllable Generative Modeling in Minecraft by Training on Billions of Cubes](../surveys/generative-modeling/2026-dream-cubed-minecraft-generation.md) — Preprint v1; primary text and public README checked; visual evaluation distinguished from functionality; not reproduced.

- [Recursive Self-Improvement through Multi-Agent Self-Supervision](../surveys/coding-agents/2026-mass-multi-agent-self-supervision.md) — Preprint v1; workflow search and SFT; output-token efficiency distinguished from total cost; not reproduced.

- [The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery](../surveys/coding-agents/2024-sakana-ai-scientist.md) — Research article + paper v3; 2024 pipeline and limits partly checked; automated scores distinguished from actual acceptance; not reproduced.
- [Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents](../surveys/coding-agents/2025-sakana-darwin-godel-machine.md) — Research article + paper v3; code self-improvement with frozen models; staged and full evaluations distinguished; not reproduced.
- [Wider or Deeper? Scaling LLM Inference-Time Compute with Adaptive Branching Tree Search](../surveys/llm-infrastructure/2025-sakana-adaptive-branching-mcts.md) — Research article + paper v5; search partly checked; Pass@250 distinguished from final selection; not reproduced.

- [Cities Worldwide Build and Scale AI Services With NVIDIA Physical and Agentic AI](../surveys/articles/2026-nvidia-cities-physical-agentic-ai.md) — Vendor case-study article; text checked, deployments separated from plans; no independent validation.
- [Beyond Accuracy: How Quantization Affects Coding Agents](../surveys/coding-agents/2026-quantization-coding-agent-behavior.md) — Preprint; primary methods and main tables checked; non-significance distinguished from equivalence; not reproduced.
- [LLMs in Cloud: A Discussion on Architecture, Orchestration, and Inference](../surveys/llm-infrastructure/2026-llms-cloud-architecture-orchestration-survey.md) — Survey preprint; methods and discussion partly checked; selection inconsistency recorded; cited performance unverified.
- [Ignored, Not Refused: What Low Prompt-Injection Success Rates Hide in Small Tool-Using Agents](../surveys/agent-safety/2026-ignored-not-refused-prompt-injection.md) — Preprint; primary methods and tables checked; attack failure separated from task completion; not reproduced.

## Added 2026-11-06: papers, technical reports, and policy article

- [RIVET: accuracy and cost in multi-turn LLM routing](../surveys/llm-infrastructure/2026-rivet-multiturn-llm-routing.md) — Main primary-source sections checked; no independent validation or reproduction.
- [Containing autonomous agents on Kubernetes through layered controls](../surveys/security-governance/2026-kubernetes-autonomous-agent-containment.md) — Main primary-source sections checked; no independent validation or reproduction.
- [OpenAI's Linux kernel vulnerability research pipeline](../surveys/security-governance/2026-openai-linux-kernel-vulnerability-pipeline.md) — Main primary-source sections checked; no independent validation or reproduction.
- [NVIDIA's memory hierarchy and full-stack codesign](../surveys/llm-infrastructure/2026-nvidia-memory-full-stack-codesign.md) — Main primary-source sections checked; no independent validation or reproduction.
- [Covert underperformance on safety tasks: OpenAI's report](../surveys/agent-safety/2026-openai-covert-safety-underperformance.md) — Main primary-source sections checked; no independent validation or reproduction.
- [OpenAI's commitments and policy proposals for AI compute campuses](../surveys/articles/2026-openai-responsible-ai-infrastructure.md) — Main primary-source sections checked; no independent validation or reproduction.


## Added 2026-11-05: agents and cloud operations

- [I-HITL: human approval](../surveys/agent-safety/2026-inalienable-human-approval.md) — selected primary text checked; no reproduction.
- [Structured output failures](../surveys/coding-agents/2026-structured-output-failure.md) — selected primary text checked; no reproduction.
- [Manufacturing ML pipeline on AWS](../surveys/cloud-resilience/2026-manufacturing-ml-event-pipeline.md) — selected primary text checked; no reproduction.
- [ETUDE: tool update gap](../surveys/agent-safety/2026-tool-update-gap-etude.md) — selected primary text checked; no reproduction.
- [Connection Escrow](../surveys/agent-safety/2026-connection-escrow.md) — selected primary text checked; no reproduction.

## Added 2026-10-30: GitHub development trends

- [Octoverse 2026: GitHub activity and agents](../surveys/articles/2026-github-octoverse-agents.md) — company report, with measurement scope and limitations.

## Added 2026-10-30: continual learning

- [Google Sleep: continual learning and memory consolidation](../surveys/llm-infrastructure/2026-google-sleep-continual-learning.md) — article and underlying paper recorded as one study.

## Added 2026-10-30: PQC and forecasting

- [QERS: PQC for IoT](../surveys/security-governance/2026-qers-pqc-iot.md) — duplicate link counted once; primary text partially checked, inconsistencies recorded.
- [IDOBE outbreak forecasting](../surveys/forecasting/2026-idobe-outbreak-benchmark.md) — primary v2 partially checked.
- [NRI Secure requested blog](../surveys/security-governance/2026-nri-ai-development-pending.md) — pending; separate official announcement distinguished.

## Added 2026-10-30: AI agent security

- [INFUSE: A Unified Surface Benchmark for Indirect Prompt Injection in Agentic Systems](../surveys/agent-safety/2026-arxiv-2610.20776.md)
- [The Innocent Courier: Covert Exfiltration Through Legitimate LLM Web Fetching](../surveys/agent-safety/2026-arxiv-2610.01768.md)
- [My Credentials, Please: Detecting Filesystem Capability Laundering in MCP Servers at Scale](../surveys/agent-safety/2026-arxiv-2610.22301.md)
- [Trust propagation and structural containment in Multi-agent LLM pipelines](../surveys/agent-safety/2026-arxiv-2609.17648.md)
- [From Approval to Abuse: Privilege Escalation Attacks on Harness-Protected Coding Agents](../surveys/agent-safety/2026-arxiv-2610.22987.md)
- [Loopjacking: Hijacking Human-in-the-Loop Approval](../surveys/agent-safety/2026-arxiv-2609.21081.md)
- [OverAct: Measuring and Mitigating Proactive Over-Authorization in LLM Tool-Calling Agents](../surveys/agent-safety/2026-arxiv-2610.01508.md)
- [CoDeL: Co-Evolutionary Defense against Indirect Prompt Injection in LLM-based Agents](../surveys/agent-safety/2026-arxiv-2609.34463.md)

Four entries use copied abstracts, one uses a primary abstract, and three use key sections of primary HTML. No independent replication.

- [The lethal trifecta](../surveys/security-governance/2025-lethal-trifecta.md)
- [OWASP Top 10 for Agentic Applications](../surveys/security-governance/2025-owasp-agentic-top10.md)
- [Agents Rule of Two](../surveys/security-governance/2025-meta-rule-of-two.md)
- [How we’re securing the AI frontier](../surveys/security-governance/2025-google-ai-security-frontier.md)
- [MAESTRO threat modeling](../surveys/security-governance/2025-csa-maestro.md)
- [NVIDIA Open Agent Safety Platform](../surveys/security-governance/2026-nvidia-open-agent-safety.md)

Primary articles checked; no independent validation or reproduction.

## Added 2026-10-29

- [Can AI agents conduct open-ended AI research?](../surveys/agent-safety/2026-open-ended-ai-research-shadow-evaluation.md)
- [AI-Generated Terraform in 2026: Benchmarks, Failure Modes, Guardrails](../surveys/cloud-resilience/2026-ai-generated-terraform-guardrails.md)
- [From Tool to Teammate: LLM Coding Agents as Collaborative Partners for Behavioral Labeling in Educational Dialogue Analysis](../surveys/human-ai-collaboration/2026-coding-agents-behavioral-labeling.md)
- [Redesigning source control at Anthropic (revisited)](../surveys/coding-agents/2026-anthropic-scion-source-control.md)

## Added October 28, 2026: infrastructure, agent governance, design and evaluation

- [Home servers over 25 years: virtualization to AI](../surveys/cloud-resilience/2026-home-server-evolution.md) — Practitioner technology article
- [Mercari's enterprise agent security and governance](../surveys/security-governance/2026-mercari-ai-security-governance.md) — Conference presentation
- [Scion commentary: Git assumptions at agent scale](../surveys/coding-agents/2026-scion-qiita-design-review.md) — Practitioner commentary on a primary engineering article
- [Check Point and Daybreak: vulnerability research to defense](../surveys/security-governance/2026-check-point-daybreak.md) — Vendor customer case study
- [How harness distillation changes agent engineering](../surveys/coding-agents/2026-harness-distillation-commentary.md) — Technical commentary, republished from Arize
- [Modern AI: from language models to thinking systems](../surveys/coding-agents/2026-thinking-systems.md) — IBIS tutorial presentation
- [Design and Report Benchmarks for Knowledge Work](../surveys/human-ai-collaboration/2026-knowledge-work-benchmark-design.md) — Methodological preprint
- [tfdrift: severity classification for infrastructure drift](../surveys/cloud-resilience/2026-tfdrift-severity-taxonomy.md) — Demo paper; text states IC2E 2026 acceptance, not independently verified
- [The 2026 State of AI Agents Report](../surveys/human-ai-collaboration/2026-state-of-ai-agents-report.md) — Vendor-commissioned survey report, 48 pages

Each note includes a three-line overview, seven-line practical reading, verification scope, limitations and an unperformed check plan. Presentations were partially read through transcripts; the Anthropic report's main survey sections were checked. The tfdrift coverage inconsistency is recorded. No reproduction or adoption.

## Added 2026-10-27: Claude safety and publication leak paths

- [Claude Duet safety](../surveys/security-governance/2026-claude-duet-safety-privacy-security.md)
- [Claude Code publication leak paths](../surveys/security-governance/2026-claude-code-publication-leak-paths.md)

Vendor and practitioner articles; texts checked; no independent validation or replication.

## Added 2026-10-27: Microsoft code modernization

- [Agentic code migration and specification-driven development](../surveys/coding-agents/2026-microsoft-agentic-code-modernization.md): company engineering article; primary text checked, no independent validation or reproduction.

## Added 2026-10-27: Claude Code review

- [Claude Code team code review](../surveys/coding-agents/2026-claude-code-review.md): company engineering article; primary article checked, requested X/PDF not independently read; no reproduction.

## Added 2026-10-27: cloud DevOps and Scion

- [Cloud Computing & DevOps: Research Insights 2025–2026](../surveys/cloud-resilience/2026-cloud-devops-research-insights.md)
- [Redesigning source control at Anthropic](../surveys/coding-agents/2026-anthropic-scion-source-control.md)

Distinguished as a research report and an engineering article. Referenced papers and reproduction unverified.

## Added 2026-10-27: corporate disclosure, excluded from paper counts

- [Anthropic Form S-1](../economics/2026-anthropic-s1.md): SEC index and cover checked; full body and financial statements unverified. Bilingual notes with version-identifying links.

## Added 2026-10-26: shadow AI and personal data

- [AIDB review: governance beyond bans](../surveys/security-governance/2026-shadow-ai-ban-pii-governance.md) — Distinguishes the article, primary study arXiv:2606.00088v1, and corporate notice. Seven-line practical reading; additional anonymization studies not independently read.

## Added 2026-10-26: practical interpretation

- [Recursive self-improvement: evidence review](../surveys/articles/2026-rsi-evidence-review.md)
- [Agentic Inequality](../surveys/security-governance/2025-agentic-inequality.md)
- [SequenceFI: Non-intrusive Temporal Fault Injection for Microservice Systems](../surveys/cloud-resilience/2026-sequencefi.md)
- [Agentic Uncertainty Reveals Agentic Overconfidence](../surveys/agent-safety/2026-agentic-overconfidence.md)
- [Goals as First-Class Abstractions in Human-AI Collaboration](../surveys/human-ai-collaboration/2026-goals-first-class-abstractions.md)

Each note records a seven-line practical reading, conclusions, application proposals, and caveats. RSI is a report, not an academic paper. No reproduction.

## Added 2026-10-25: workplace activity and informal learning

- [Generative AI adoption and productivity/communication activity](../surveys/human-ai-collaboration/2026-genai-workplace-productivity-communication.md): arXiv:2608.15550v1; Microsoft Research page and primary HTML checked; partially read, no reproduction.
- [Informal learning in everyday human–LLM interaction](../surveys/human-ai-collaboration/2026-informal-learning-human-llm.md): arXiv:2607.17643v2; primary HTML, PDF abstract/version, and public code README checked; partially read, code not run.

Both have Japanese counterparts, critical comparisons, and unexecuted check plans. Activity counts and conversational engagement are kept distinct from productivity and learning outcomes.

## Added 2026-10-25: architecture, verification, and reward integrity

- [Subagent consolidation](../surveys/coding-agents/2026-fold-subagents-main-loop.md): technical article (2026-10-22); body checked, kit not run.
- [Multi-cloud security architecture](../surveys/security-governance/2026-multi-cloud-security-architecture.md): journal article (2026-09-24); publisher PDF checked, quantitative evidence insufficiently specified.
- [Neuro-Formal Verification](../surveys/coding-agents/2026-neuro-formal-verification.md): preprint (v1, 2026-08-21); primary method and results checked, partially read.
- [Reward hacking and emergent misalignment](../surveys/agent-safety/2025-reward-hacking-emergent-misalignment.md): 2025 preprint and companion article; selected primary PDF sections checked, partially read; counted once.

All four notes have Japanese counterparts, related-work comparisons, and proposed check plans. No reproduction or adoption was performed.

## October 2026: Anthropic formal verification and self-replicating AI (research articles)

- [LLM-assisted formal software verification](../surveys/coding-agents/2026-anthropic-formal-verification.md)
- [Self-replicating AI outside datacenters](../surveys/agent-safety/2026-anthropic-self-replicating-ai.md)

Added 2026-10-24 JST. Research articles are distinct from academic papers. Each note records verification scope, limitations, related work, and unexecuted check plans.

## Added paper surveys, 2025–2026

- [Raw-RAG versus agentic memory](../surveys/llm-infrastructure/2026-raw-rag-agentic-memory.md) — [arXiv:2610.30755v1](https://arxiv.org/html/2610.30755v1); primary body and selected appendix material checked; partially read; code and reproduction unverified.
- [Cache Engineering for Agents](../surveys/llm-infrastructure/2026-cache-engineering-for-agents.md) — [arXiv:2610.28577v1](https://arxiv.org/html/2610.28577v1); partially read; not reproduced.
- [Generative AI and critical thinking in knowledge work](../surveys/articles/2025-ai-critical-thinking-knowledge-workers.md) — [CHI 2025](https://doi.org/10.1145/3706598.3713778); work/labor academic paper, partially read; not reproduced.
- [Adaptive Ephemeral Chaos Infrastructure](../surveys/cloud-resilience/2026-adaptive-ephemeral-chaos-infrastructure.md) — [publisher PDF](https://ijetcsit.org/index.php/ijetcsit/article/view/654/593); full text checked, Section 8 only future evaluation, no measured result; code and reproduction unverified.

Status: the existing secondary-article seeds are awaiting identification of primary papers. Reading status is recorded per paper. Astra, SWE-Journey, FlowAgent, and GitInject have primary text checked (FlowAgent via the primary PDF); SWE-Journey is partially read (no reproduction or implementation). Application ideas are not treated as completed results.

| Secondary-article seed | Interest / application idea | Primary paper / read / implemented |
|---|---|---|
| https://ai-data-base.com/timeline/read/125022 | Applying to effort-estimation simulation | Awaiting identification / unconfirmed / unconfirmed |
| https://ai-data-base.com/timeline/read/127145 | Independent review with Qwen; applying to A100 | Awaiting identification / unconfirmed / unconfirmed |
| https://ai-data-base.com/timeline/read/122219 | Subject for understanding and explanation | Awaiting identification / unconfirmed / unconfirmed |

## Survey Collection v2

- **[Survey collection (theme index)](../surveys/README.md)**
- [Evaluation of unsanctioned OSS supply-chain attacks (GPT-6 Astra)](../surveys/agent-safety/2026-unsanctioned-supply-chain-attacks.md): arXiv:2609.38415. Primary text checked; no replication.

## Sept–Oct 2026: AI agent attacks and decoys

- [Exploration steering with decoys and false evidence, and protecting production LLMs (detailed note)](../surveys/deception-defense/legacy/2026-ai-agent-honeypot-deception.md)
- **[AgentLSD: template-conformant individual note](../surveys/deception-defense/2026-agentlsd.md)** (2026-09-16): evaluates whether false leads increase an AI's exploration turns and reasoning tokens. Primary abstract checked; not reproduced. [Primary paper](https://arxiv.org/abs/2609.19140).
- **[HoneyRoute: template-conformant individual note](../surveys/deception-defense/2026-honeyroute.md)** (2026-09-08): routes malicious LLM requests to a decoy model to protect production. Primary abstract checked; not reproduced. [Primary paper](https://arxiv.org/abs/2609.08306).
- **Source article**: [AIDB 134139](https://ai-data-base.com/timeline/read/134139)

When adding an entry, record the primary URL, bibliographic information, reading status, question, method, limitations, comparison, reproduction plan, usage status, and public evidence separately.

## October 2026: Coding assistance and collaboration

- [SWE-Journey: evaluating long-horizon, interactive coding assistance](../surveys/coding-agents/2026-swe-journey.md): [arXiv:2610.11559v1](https://arxiv.org/abs/2610.11559v1). Primary text checked / partially read / no reproduction or implementation. Use for acceptance conditions and verification records is a proposal. The introducing article [AIDB 134413](https://ai-data-base.com/timeline/read/134413) could not be retrieved; the record rests on the paper's text.
- [FlowAgent: low-latency agentic repair of pre-submit test failures](../surveys/coding-agents/2026-flowagent.md): [arXiv:2610.07289v1](https://arxiv.org/abs/2610.07289v1). Primary PDF checked / not reproduced (data non-public). Four operating practices for delegating work are adopted but their effect is unverified. The introducing article [AIDB 133569](https://ai-data-base.com/timeline/read/133569) was not read in full; the paper alone is the basis.

## June 2026: Defending AI agents in CI/CD

- [GitInject: real-world prompt injection against AI-powered CI/CD](../surveys/agent-safety/2026-gitinject.md): [arXiv:2606.09935v1](https://arxiv.org/abs/2606.09935v1). Primary HTML read in full; no reproduction, PDF cross-check, or code check. Results are for the configurations tried and do not generalize to all models. Table/text mismatches are recorded unresolved. Application ideas are proposals only.

## April 2026: Evaluating crypto-agility and PQC migration

- [Practical evaluation of CAMM](../surveys/security-governance/2026-camm-practical-evaluation.md): [arXiv:2604.12428v1](https://arxiv.org/abs/2604.12428v1), 2026-04-14. Primary PDF text checked / not reproduced. Application to a PQC lab is an improvement proposal only.

## Reference candidate: quantum annealing cryptanalysis

- [D-Wave Advantage and RSA integer factorization](reference-candidates/2024-dwave-annealing-rsa.md): the [introducing article](https://gigazine.net/news/20241015-rsa-encryption-quantum-computer/) points to a [primary PDF](http://cjc.ict.ac.cn/online/onlinepaper/wc-202458160402.pdf) that could not be retrieved. Text unread, bibliography unconfirmed, no replication. Not treated as a practical RSA break or as proof of quantum advantage, and managed separately from the seven existing surveys.

## March–May 2026: iterative development and code quality

- [SlopCodeBench: code degradation under iterative agent development](../surveys/coding-agents/2026-slopcodebench.md): [arXiv:2603.24755v2](https://arxiv.org/abs/2603.24755v2). Primary PDF body, main tables, and execution conditions checked. Includes unresolved reporting inconsistencies, comparison with SWE-Journey, and an unexecuted pilot plan. No reproduction or implementation.

## October 2026: Black Hat conference article

- [Black Hat USA 2026: NRI Secure article review](../surveys/articles/2026-black-hat-usa-nri-secure.md): Five-session synthesis, primary-source verification scope, and enterprise review proposals. Article checked; no reproduction or implementation. Excluded from academic paper counts. [Source article](https://www.nri-secure.co.jp/blog/black-hat-usa-2026)

## October 2026: OpenAI company research article

- [Research acceleration: The view inside OpenAI](../surveys/articles/2026-10-21-openai-research-acceleration.md) (recorded 2026-10-21 JST): article reading record with a separate author reflection; outside academic paper counts.

## Source pending (2026-10-29 UTC)

- [Wiz: The Rise of Agentic Attacks](../surveys/agent-safety/2026-wiz-agentic-attacks-pending.md) — requested URL recorded; source and title unverified.

## Added 2026-10-31 (JST)

- [Structural testing of agent workflows](../surveys/agent-safety/2026-agent-workflow-structural-testing.md) — selected primary sections checked; conflicting totals, no reproduction.
- [Agentic evidence black box](../surveys/security-governance/2026-agentic-evidence-black-box.md) — architecture proposal, no empirical evaluation.
- [ECB speech: primary verification pending](../economics/2026-ecb-ai-adoption-pending.md) — specified page unavailable; not read.

## Added 2026-11-01 (JST)

- [OSS AI contribution governance](../surveys/security-governance/2026-oss-machine-contributor-governance.md) — six-case policy analysis; no independent replication.
- [Minimal harness for ML engineering](../surveys/coding-agents/2026-ml-engineering-minimal-harness.md) — benchmark experiment; no reproduction.

- [Evolving Agent Teams](../surveys/coding-agents/2026-evolving-agent-teams.md) — preprint; selected primary sections checked, discrepancies noted, no reproduction.

## Added 2026-11-02 (JST)

- [RecursiveMAS](../surveys/llm-infrastructure/2026-recursive-multi-agent-systems.md) — article and paper treated as one study; v2 selected sections checked.
- [Curiosity and metacognition](../surveys/human-ai-collaboration/2026-curiosity-metacognition-ai-learning.md) — synthesis chapter; cited studies not independently checked.
- [CTFusion](../surveys/agent-safety/2026-ctfusion-live-ctf-evaluation.md) — v2 selected sections checked; discrepancy recorded, no reproduction.

## Added 2026-11-03 (JST)

- [AutoHarness](../surveys/coding-agents/2026-autoharness-code-synthesis.md) — primary sections checked; finite game tests, no reproduction.
- [Tool-invocation red-teaming](../surveys/agent-safety/2025-tool-invocation-coding-agent-redteam.md) — v6 selected sections, discrepancy noted, no reproduction.
- [Google/Mandiant LLMJacking](../surveys/security-governance/2026-google-llmjacking-cloud-resources.md) — incident article; official search-result text partially checked.

## Added or rechecked 2026-11-04 (JST)

- [Three-pillar agent oversight](../surveys/security-governance/2026-three-pillar-agent-oversight.md) — conceptual proposal.
- [Open-ended AI research](../surveys/agent-safety/2026-open-ended-ai-research-shadow-evaluation.md) — existing v2 record rechecked, not duplicated.
- [Exposure Is Not Commitment](../surveys/agent-safety/2026-latent-monitor-exposure-commitment.md) — preprint, selected primary sections checked.
- [Quantum-safe mechanisms survey](../surveys/security-governance/2026-quantum-safe-mechanisms-survey.md) — selected primary sections, no independent validation.
- [Autonomous agents and CTFs](../surveys/agent-safety/2026-autonomous-agents-ctf-second-look.md) — selected primary sections, differing trial budgets.
