**English** | [日本語](README.ja.md)

# Coding agents, code review, and software engineering

Benchmarks and industrial studies of AI coding assistants, automated repair, and automated review.


## Added 2026-12-30

- [How pstack changed test order and fault detection in Claude Code](2026-lai-pstack.md) — Distinguish test-first runs across five tasks from mutation detections on one task.
- [Measuring optimization after a working CUDA port in C2A-Kernel-Bench](2026-c2a-kernel-bench.md) — Track the first correct kernel, the fastest valid checkpoint and the final workspace separately.
- [Running Codex on local Kubernetes and reviewing commit history before a push](2026-k8s-codex-local.md) — A Mac setup separates network access, AWS permissions, and changes that require human review.

## Added 2026-12-29

- [Does a coding agent’s agreement make a review correct?](2026-microsoft-review-loops.md) — Microsoft tests responses to unnecessary edits and compares reviewers on identical revisions.

## Added 2026-12-28

- [How MetaEDA-Bench evaluates chip design tools written by agents](2026-metaeda-bench.md) — Compare routing a fixed RV32IM implementation with choosing the circuit and layout together.

## Added 2026-12-27

- [What to remove from personal Copilot setups and what to check as a team](2026-makabe-copilot-harness.md) — Toru Makabe describes trimming personal plugins and sharing issue reproduction and test coverage checks.
- [Comparing harness edits and weight updates in Multivac-RSI](2026-multivac-rsi.md) — Read four chemistry cases and 30 desktop tasks alongside the search budgets for each approach.

## Added 2026-12-26

- [RSIBench tests whether agents can improve their own harnesses](2026-rsibench.md) — Compare overall gains with domain regressions on 50 tasks held out from revision selection.

## Added 2026-12-24

- [Checking Lean definitions against the literature in a quantum topology library](2026-lean-golden-library.md) — Separate proof checking from source fidelity across 421 landmarks and examine a documented mismatch.

## Added 2026-12-23

- [How SMAT agents revise team assignments and shared context](2026-smat-agent-teams.md) — Five ProgramBench tasks compare a self-managed team with 32 fixed agents under a three-hour limit.

## Added 2026-12-22

- [Independent acceptance checks for an in-house coding agent’s PR](2026-xtm-agent-acceptance.md) — A second check found five partial matches in a sample faculty directory after all pipeline checks passed.
- [Bitwise validation of a Fortran-to-C++ CFD port](2026-cfd-fortran-cpp-bitwise.md) — Outputs matched for 1,000 steps, then a different grid and MPI process count exposed a discrepancy after 25 steps.

## Added 2026-12-21

- [How AFTD uses Lean 4 to check proofs and research progress](2026-aftd-lean-research-agent.md) — Preliminary report on 73 days of proofs, open problems, statement fidelity, and tests for changes to the prover.

## Added 2026-12-20

- [Coding benchmarks and inference memory planning for Nemotron-Labs Cascade-3](2026-nvidia-nemotron-labs-cascade-3.md) — NVIDIA model release. SWE task revisions, terminal verifiers, weight storage, and conversation history settings.
- [LePallas checks TPU kernel execution safety and equivalence to JAX](2026-lepallas-tpu-kernel-verification.md) — arXiv v1. Two Lean 4 workflows, inconclusive cases, mixed precision, and single-chip assumptions.

## Added 2026-12-19

- [Sakana Code and Claude Code on four household budget app tasks](2026-qiita-sakana-code-claude-code.md) — Recalculation of 24 Qiita runs. Estimated cost, elapsed time, and differences in edit scope and invalid input handling despite perfect scores.
- [A Lean 4 introduction for checking authorization logic](2026-karamage-lean-guide-authorization.md) — Zenn book and Lean reference. Denial precedence, incomplete specifications, and the scope of proof checks.

## Added 2026-12-18

- [DeepSeek Flash 1214 on Requesty’s private Go benchmark](2026-requesty-deepseek-flash-1214-benchmark.md) — Requesty’s report and methodology, plus DeepSeek’s release. Paired tasks, possible answer exposure, and cache-dependent cost.

## Added 2026-12-17

- [How the Claude Code team maintains shared artifacts](2026-claude-code-team-artifacts.md) — Anthropic team examples and product docs. When to retire a brief, who can see live data, and what a scheduled refresh requires.
- [Spinel’s AI-assisted maintenance and the CRuby test oracle](2026-spinel-extreme-vibe-coding.md) — RubyWorld keynote reporting and Spinel’s public repository. Contribution volume, automated checks, and maintainer decisions.

## Added 2026-12-15

- [Sakana Code and Fugu Max v2: release scope and benchmark conditions](2026-sakana-code-fugu-max-v2.md) — Sakana AI release, repository and pricing docs. Public harness, model versions and the scope of the benchmark comparisons.

## Added 2026-12-14

- [Kaminashi’s AI productivity dashboard and what its PR metrics measure](2026-kaminashi-ai-productivity-dashboard.md) — Engineering blog and metric definitions. PR size, review coverage, and the limits of activity and quality proxies.

## Added 2026-12-13

- [OpenAI’s abc preprint and the scope of the Lean evidence](2026-openai-abc-conjecture.md) — OpenAI preprint and Lean sources. Classical and effective integer abc, the number-field claim, and an outside build report.
- [Google Cloud’s multi-agent coding guardrails and the conditions behind the results](2026-google-cloud-multi-agent-coding-guardrails.md) — Google Cloud article and technical report. Independent tests, mutation feedback, and combined controls.

## Added 2026-12-12

- [Verus proofs and GPU measurements for MoE inference in nano-vLLM](2026-yang-nano-vllm-verus-moe.md) — arXiv v1. AI-drafted contracts, human proof audit, and throughput under matched conditions.

## Added 2026-12-10

- [Nemotron-Cascade: staged reinforcement learning and what its coding scores measure](2026-nvidia-nemotron-cascade-domain-rl.md) — arXiv v2. Domain-wise reinforcement learning, single-attempt success, and IOI evaluation with judging feedback.

## Added 2026-12-09

- [Sakana AI’s AutoSim: fitting simulators versus discovering mechanisms](2026-sakana-autosim-programmatic-regression.md) — arXiv v1 and project release. Executable solver search, long rollouts, mechanism recovery, and data-split limits.
- [Anthropic’s harness audits and the cost of redundant constraints](2026-anthropic-unhobbling-agent-harnesses.md) — Developer article. Redundant reviews, forced delegation, and the limits of a toy benchmark.

## Added 2026-12-08

- [NRI’s architecture-led Java rewrite and the evidence behind its claims](2026-nri-architecture-led-java-rewrite.md) — Release and critical reading. Source-line counts, modeled maintenance savings, and missing cutover evidence.
- [Related evidence on NRI’s legacy modernization and a separate production migration](2026-nri-legacy-modernization-related-evidence.md) — Companion sources. Earlier NRI releases and IR updates, rewrite risks, and the separate JR Central cutover.
- [Wayne Sutton’s software factory explainer using Convex](2026-convex-software-factory-verification.md) — Illustrated proposal. Bounded queues, verification before merge, and component boundaries.
- [Anthropic’s playbook for taking agents into production](2026-anthropic-fde-agent-production-playbook.md) — Anthropic field guide. Acceptance criteria, held-out evaluations, shadow mode, and rollout ownership.

## Added 2026-12-04

- [Sakana AI’s search for workload-specific least-squares solvers](2026-sakana-practical-least-squares-discovery.md) — Sakana AI write-up and arXiv v1. Residual constraints, noise-aware timing, and held-out comparisons.
- [Holtz’s reduction to the Riemann Hypothesis and the remaining estimate](2026-holtz-riemann-hypothesis-conditional-reduction.md) — arXiv v1. The fourth-power criterion, finite-place estimate (A), and the earlier Lean proof.
- [IDC’s four-company interviews on Claude Code’s business value](2026-claude-code-idc-business-value-interviews.md) — Anthropic-sponsored IDC study summary. Reported time savings, staff-time valuation, and measurement design.
- [Computer science achievement and writing in vibe coding tasks](2026-cs-writing-vibe-coding-proficiency.md) — CHI 2026 and arXiv v1. A cross-sectional study of 100 students, bivariate and adjusted results.

## Added 2026-12-03

- [Freehand and model capability in agent harness comparisons](2026-freehand-agent-harness-model-capability.md) — arXiv v1. Eleven evaluation settings, list-price costs, and model-by-harness effects.

## Added 2026-12-01

- [Agent swarms and coordination through a shared board](2026-philipp-schmid-agent-swarms.md) — Practitioner explainer and product docs. Peer coordination, workspace defaults, and benchmark limits.

## Added 2026-11-28

- [Algomatic’s prototype-led AI development and supervised automation](2026-algomatic-ai-driven-development-organizations.md) — Architecture Conference talk. Early feedback, coded workflows, human oversight, and PR metrics.

## Added 2026-11-27

- [go/codegolf benchmark: code size under a fixed search budget](2026-go-codegolf-benchmark.md) — Benchmark and pinned leaderboard data. Scoring, matched human comparison, and runtime constraints.
- [ReAct: interleaving reasoning, actions and observations](2023-react-reasoning-and-acting.md) — ICLR 2023, arXiv v3. Tool-grounded prompting and four benchmark comparisons.
- [SWE-agent: interfaces designed for software engineering agents](2024-swe-agent-computer-interface.md) — NeurIPS 2024, arXiv v3. Same-model shell comparison, interface ablations, and benchmark scope.
- [SWE-bench: evaluating patches against real GitHub issues](2024-swe-bench-original-benchmark.md) — ICLR 2024, arXiv v3. Dataset construction, test-based resolution and retrieval baselines.
- [Lean4Agent: formal checks for agent workflows and execution traces](2026-lean4agent-workflow-trajectory-verification.md) — arXiv v3. Three verification layers, benchmark subsets, and the assumptions behind the checks.
- [Platform engineering for AI agents and accountable teams](2026-jacopen-platform-engineering-agent-era.md) — Architecture Conference talk. Shared controls, context, and human ownership of changes.

## Added 2026-11-26

- [Security prompts and scanner findings in 400 generated web apps](2026-security-prompts-ai-generated-web-apps.md) — Preprint v1. Paired prompt comparison, scanner findings, and dependency exposure.
- [The Agentic Scientist (Sakana AI talk added)](2026-sakana-agentic-scientist.md) — Existing note expanded with talk timestamps, collaborative case studies and editable figures.
- [Anthropic’s Claude Forward Deployed Engineer learning path](2026-anthropic-claude-fde-learning-path.md) — Partner Academy syllabus. Customer pilot planning, course overlap, and the associated certification route.

## Added 2026-11-25

- [Claude’s MCP update: skills, background tasks, and user input](2026-anthropic-skills-over-mcp-tasks.md) — Product announcement and MCP references. Feature rollout, consent, and file-handling boundaries.

## Added 2026-11-24

- [ProofPatch: keeping Lean statement reviews valid across revisions](2026-proofpatch-lean-statement-review.md) — Preprint v1. Elaborated statements, dependency-aware review, and low-recall specification checks.
- [Metrics-in-the-Loop: complexity feedback during coding runs](2026-metrics-in-the-loop-complexity-feedback.md) — Preprint v1. Complexity concentration, held-out correctness, and limits of the metric.
- [Claude Ship: pull request review, remediation, and approval](2026-anthropic-claude-ship-review-approval.md) — Product announcement. GitHub workflow roles, beta availability, and observation-mode cost.

## Added 2026-11-22

- [Skillware: typed capability bundles and their benchmark limits](2026-skillware-typed-agent-capabilities.md) — Preprint v1. Typed capabilities, three benchmark arms, and inconsistent cost units.
- [Language models editing their own weights: independent trials and held-out gains](2026-language-models-self-rewrite-weights.md) — Preprint v2. Gradient-free weight edits, matched evaluation, and the limits of apparent sequential gains.

## Added 2026-11-20

- [A Society of AI Scientists: collaboration, review, and evidence](2026-society-of-ai-scientists.md) — Technical report. Agent research, review evidence, and public dataset coverage.
- [GUARD: regression-aware harness updates with frozen models](2026-guard-regret-guided-harness-improvement.md) — Preprint v1. Regression-aware harness edits, gate evidence, and inference cost limits.
- [ShinkaEvolve: sample-efficient program search with LLMs](2025-sakana-shinkaevolve.md) — Preprint v1. Evolutionary search, evaluation budgets, and transfer limits.

## Added 2026-11-19

- [Self-organized agent improvement through gameplay and text context](2026-self-organized-agent-improvement-gameplay.md) — Preprint v1. Frozen weights, held-out transfer, and short-horizon limits.

## Added 2026-11-18

- [Self-Improvement Memory: carrying harness improvement evidence forward](2026-self-improvement-memory-continual-rsi.md) — Preprint v1. Improvement-ledger transfer, paired evidence, budget and generation-transfer limits checked.
- [Claude Code verification: trustworthy checks and execution evidence](2026-claude-code-verification-practices.md) — Engineering article. Protected check sources, verification evidence, and gate exceptions checked.
- [FrontierHarness v1.1: model–harness fit and cost measurement](2026-frontierharness-eval-v1-1.md) — Vendor benchmark. Configuration counts, scoring/cost denominators, and model/provider limits checked.

## Added 2026-11-17

- [All Code Is Slop: executable constraints and verification for coding agents](2026-lauren-tan-agent-code-quality-verification.md) — Practitioner talk. Organizer transcript and selected tool READMEs checked; reported outcomes separated from proposals.

- [Software systemic decay: an argument about coherence and control](2026-software-systemic-decay-essay.md) — Opinion essay. System-coherence argument separated from unverified incident causality.

## Added 2026-11-16

- [AI-generated code and an argument for open publication](2026-ai-code-open-source-essay.md) — Opinion essay. Ethical proposal distinguished from legal obligations.
- [Agent evolution: preserving earlier successes with EvoAudit](2026-agent-evolution-evoaudit.md) — Preprint v1. Reliability, coverage, regressions and evaluation limits separated.

## Added 2026-11-15

- [Frozen-weight self-improvement: what failure traces add](2026-frozen-weight-failure-trace-lessons.md) — Preprint v2. Matched controls and transfer limits checked.

## Added 2026-11-14

- [Rust 1.100: language, allocation and Cargo changes](2026-rust-1-100-release.md) — Official release article. Selected compatibility and Cargo changes checked.
- [CAMP-II: learning file-based memory across context boundaries](2026-camp-ii-file-memory-distillation.md) — Preprint v2. Training method and gain denominator checked.
- [ParallACT: coordinating independent requests in shared code](2026-parallact-shared-code-coordination.md) — Preprint v1. Joint correctness and comparison conditions checked.

## Added 2026-11-13

- [Why Writing Correct Software Is Hard](2016-correctness-and-complexity.md) — 2016 technical essay. Selected arguments checked.
- [Hydrogen and Orchestrator in Google Antigravity](2026-antigravity-hydrogen-orchestrator.md) — Official product article. Browser text checked.
- [A Reddit user’s Swarm development trial](2026-antigravity-swarm-reddit-report.md) — Community account. Official workflow cross-checked.

## Added and rechecked 2026-11-12

- [GitHub’s Git infrastructure for agent-scale development](2026-github-git-infrastructure-agent-scale.md) — Engineering article. Architecture and internal benchmark scope checked.
- [The Agentic Scientist and evidence-based research orchestration](2026-sakana-agentic-scientist.md) — Preprint v1. Workflow and limitations checked.

## Added 2026-11-11

- [CWE-bench and evaluation of defensive repository repair](2026-cwe-bench-defensive-repair.md) — Benchmark preprint v2. Repair criteria and Table 3 checked.
- [AlphaProof Code and machine-checked guarantees for libsignal](2026-google-alphaproof-code.md) — Announcement and selected technical-report sections checked.
- [Evan X. Merz on AI-assisted codebase fragility](2026-merz-ai-codebase-fragility.md) — Practitioner essay, with no controlled measurement.

## Added 2026-11-10

- [AI discovery of formally verified quantum programs](2026-formally-verified-quantum-discovery.md) — Preprint. v3, DeepMind’s follow-up, and public Lean project rechecked 2026-11-24. No independent reproduction.
- [Organon: adapting the procedure of scientific search](2026-organon-scientific-discovery.md) — Primary source partially checked; not reproduced.

## Added 2026-11-09

- [How Effectively Do Security Skills Guide Coding Agents in Vulnerability Detection in Linux Kernel?](2026-security-skills-kernel-skill-sif.md) — Preprint v1; file-guided audits and skill refinement partially checked; absolute rates distinguished from multipliers; not reproduced.
- [Do AI Coding Agents Write Infrastructure as Code Like Humans? An Empirical Study of GitHub Pull Requests](2026-agent-iac-pull-request-study.md) — Observational preprint v1; attribution and within-repository comparisons checked; reporting differences recorded; no reanalysis.

## Added 2026-11-08

- [What Open-Source Projects Tell Their Coding Agents: A Census of AGENTS.md and CLAUDE.md](2026-agents-claude-instruction-file-census.md) — Observational preprint v2; root-file prevalence/content checked; distinguished from effectiveness and runtime use.

## Added 2026-11-07

- [Recursive Self-Improvement through Multi-Agent Self-Supervision](2026-mass-multi-agent-self-supervision.md) — Preprint v1; workflow search and SFT; output-token efficiency distinguished from total cost; not reproduced.

- [The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery](2024-sakana-ai-scientist.md) — Research article + paper v3; 2024 pipeline and limits partly checked; automated scores distinguished from actual acceptance; not reproduced.
- [Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents](2025-sakana-darwin-godel-machine.md) — Research article + paper v3; code self-improvement with frozen models; staged and full evaluations distinguished; not reproduced.

- [Beyond Accuracy: How Quantization Affects Coding Agents](2026-quantization-coding-agent-behavior.md) — Preprint; primary methods and main tables checked; non-significance distinguished from equivalence; not reproduced.

## Added October 28, 2026

- [Scion commentary: Git assumptions at agent scale](2026-scion-qiita-design-review.md) — Practitioner commentary on a primary engineering article. Body and publication metadata read through Qiita's API. Primary Scion article has an existing note; figures and additional Entire claims were not independently rechecked.
- [How harness distillation changes agent engineering](2026-harness-distillation-commentary.md) — Technical commentary, republished from Arize. Article body returned by search checked; primary Harness-Zero/RRSI papers and experiments not independently checked.
- [Modern AI: from language models to thinking systems](2026-thinking-systems.md) — IBIS tutorial presentation. Description and major transcript sections partially checked; diagrams and cited studies not independently validated.

- [Microsoft agentic code migration and specification-driven development](2026-microsoft-agentic-code-modernization.md) (2026-10-26): company engineering article; primary text checked; migration and proofs not independently verified or reproduced.

- [How the Claude Code team does code review](2026-claude-code-review.md) — Company engineering article; primary article checked, X/PDF content not independently verified; no reproduction.

- [Redesigning source control at Anthropic](2026-anthropic-scion-source-control.md) — Research report / technical article reading note. Partially reviewed; no reproduction.

- [When to fold subagents into the main loop](2026-fold-subagents-main-loop.md) (2026-10-22): technical article; body checked, migration kit not run. Counted separately from research papers.
- [Neuro-Formal Verification](2026-neuro-formal-verification.md) (v1, 2026-08-21): preprint; method, evaluation, and error analysis checked; partial reading, no reproduction.

- [LLM-assisted formal software verification](2026-anthropic-formal-verification.md) (2026-10-22): Anthropic research article; primary sources checked, no independent verification or reproduction. Counted separately from academic papers.

- [SlopCodeBench: code degradation under iterative agent development](2026-slopcodebench.md) (v2, 2026-05-07): 36 problems and 196 checkpoints measuring correctness, structural erosion, and verbosity. Primary PDF body, main tables, and execution conditions checked; no reproduction.
- [SWE-Journey](2026-swe-journey.md) (2026-10-08): long-horizon development with simulated user dialogue. Primary text checked; partially read.
- [FlowAgent](2026-flowagent.md) (2026-10-05): low-latency automatic repair of pre-submit test failures at Google. Primary HTML read in full; no reproduction.
- [From Human-Centric to Agentic Code Review](2026-agentic-code-review-eras.md) (v1, 2026-07-14): 1.02M reviewed PRs across human-centric, assistant-augmented, and agentic review eras. Primary PDF text checked.
- [Adoption and Impact of Command-Line AI Coding Agents](2026-cli-coding-agents-adoption-impact.md) (v1, 2026-07-01): telemetry and survey (n=3,812) on terminal coding agents at Microsoft. Primary PDF text checked.
- [Automating Low-Risk Code Review at Meta: RADAR](2026-radar-low-risk-code-review.md) (v2, 2026-06-12): risk-stratified automated review and landing across 535K+ diffs at Meta (DRS + LLM ACR). Primary PDF text checked.

[Survey index](../README.md) | [Repository README](../../README.md)

- [Minimal harness for autonomous ML engineering](2026-ml-engineering-minimal-harness.md) — primary HTML selected sections; benchmark-specific results, no reproduction.

- [Evolving Agent Teams](2026-evolving-agent-teams.md) — selected primary HTML sections checked; discrepancies recorded; not reproduced.

- [AutoHarness: synthesized action verification](2026-autoharness-code-synthesis.md) — primary HTML selected sections; finite game tests, not reproduced.


- [Structured output failures](2026-structured-output-failure.md) — selected primary text checked; no reproduction.
