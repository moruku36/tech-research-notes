**English** | [日本語](2026-krier-intelligence-as-a-resource.ja.md)

# Krier on intelligence as a resource for AI system design

## Overview

- This working paper revisits AI safety and governance through K. Eric Drexler’s Comprehensive AI Services (CAIS) and work with Mark S. Miller on agoric systems.
- Krier argues that intelligence is a capability to compose into bounded services. A deployed system’s authority and persistence depend in part on how it is built and operated, not just on its model weights.
- The paper offers a conceptual argument, not experimental evidence that modularity prevents failures or that concentration cannot occur.

## Six practical points

- Write down who defines the task, which services act on it, and which external systems they can change.
- Give each role only the permissions and state it needs, and check proposed actions at the tool boundary outside the model.
- Separate execution from verification. Check whether a shared model, data source, or orchestrator could make both roles fail together.
- Keep objective-setting, approval of consequential changes, and the ability to stop or roll back with accountable operators even when execution is automated.
- Test one permission boundary at a time with synthetic data. Check that an out-of-scope write is declined and that the decision can be audited.
- Treat model evaluation and architectural safeguards as distinct layers. Reassess both after changes to tools, models, or workflow scope.

## What the paper argues

Figure 1 maps oversight across five nested layers, from the base model and training pipeline through post-training, application scaffolds, multi-agent coordination, and human and institutional governance. The distinction is useful because a prompt can shape behavior, while the surrounding system determines which actions can actually execute.

- **Concentration (§3).** Concentration in frontier training can coexist with specialized downstream services. The possibility of modular deployment does not predict how markets will consolidate.
- **Instrumental convergence (§4).** Krier recasts some unwanted behavior as a problem of delegation under incomplete objectives. A bounded task can still elicit unwanted subgoals, but whether the system can act on them depends on what it is allowed to do.
- **Recursive self-improvement and oversight (§§5–7).** Automating R&D execution does not by itself remove human control over objectives, evaluation, or deployment. The author argues for testing and improving safeguards at the system level, alongside continued research on models.

## Limits and open questions

Neither the figure nor the organizational analogies establish how much a boundary reduces risk. A useful follow-up is to test whether monitors and executors have independent failure modes and whether an operator can still intervene as workload speed and autonomy rise. The paper does not estimate the speed of AI-driven R&D, and its argument does not rule out concentration or justify unconditional deployment.

## Sources and review scope

- Sébastien Krier, *Intelligence as a Resource*. The PDF cover is dated 2026-12-04. arXiv lists the v1 submission as 2026-12-02 UTC.
- Checked the argument in the author’s PDF and arXiv v1 and visually compared Figure 1 on 2026-12-07 JST. Both PDFs have 33 pages and present the same framing, but their wording and files differ. The versions are recorded as one work. Cited case studies were not independently verified, and the proposed checks were not run.
- [Author’s GitHub PDF at a fixed revision](https://github.com/sebkrier/intelligence-as-a-resource/blob/f2bb802c0ce4c3a813e6f4645cc96c1b99c7986f/Krier_2026_Intelligence_as_a_Resource.pdf) · [arXiv record](https://arxiv.org/abs/2612.04545) · [arXiv v1 PDF](https://arxiv.org/pdf/2612.04545v1)

## Related note

[AgentCap and runtime authorization at the tool boundary](2026-agentcap-runtime-authorization.md)
