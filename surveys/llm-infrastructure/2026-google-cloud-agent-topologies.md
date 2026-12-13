**English** | [日本語](2026-google-cloud-agent-topologies.ja.md)

# Google Cloud’s agent topologies and what AX v0.4 demonstrates

## Overview

- **Co-located.** The planner and tools share one sandbox. Google recommends this for existing CLI harnesses that do frequent local file operations. An external egress gateway can inject credentials into approved requests, keeping raw keys outside the sandbox filesystem and environment. Authorized requests can still consume the associated quota. [Design guide](https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents) · [AX walkthrough](https://developers.googleblog.com/en/run-ai-agents-on-kubernetes-with-ax/)
- **Decoupled.** The planner runs in a trusted environment and delegates execution to one or more sandboxes. Google describes either a planner-initiated connection inside a private network or a sandbox-initiated connection restricted to the planner when the planner is hosted externally. The placement and permitted connections determine which credentials and controls stay outside tool execution. [Design guide](https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents)
- **Multi-agent handoff.** The article proposes separate identities, permissions, budgets, and audit trails for roles such as coder and verifier. Work passes through a broker and a fixed workspace snapshot, or a disk handoff after the producer stops. The verifier can inspect the exact artifact with its own authorization and acceptance criteria. The article presents this as an architecture pattern. [Design guide](https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents)

## Six practical points

- Choose where to place the planner based on file access, tool risk, and required fan-out.
- Inventory the credentials and allowed destinations for each execution role.
- Test network policy on the target runtime and track quota use for permitted requests.
- Give the verifier independent permissions and identify the exact immutable artifact it evaluates.
- Exercise suspend and resume with a check for duplicate side effects on retry.
- Measure tool-call latency, resume time, and total cost on the workload you plan to deploy.

## What the release and demo establish

- Agent Substrate runs isolated actors and returns a worker to its pool after saving the suspended actor’s state. The GKE installation guide requires **GKE Standard 1.37 or later** on the control plane and node pools. The reference messaging agent keeps its channel gateway running while conversation actors suspend. Worker reuse and total idle cost are different measurements. [Substrate on GKE](https://docs.cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate) · [Installation limits](https://docs.cloud.google.com/kubernetes-engine/ai-ml/install-overview-substrate) · [Always-on reference](https://github.com/agent-substrate/always-on-agent)
- AX v0.4.0 is a developer preview. Google’s walkthrough runs a small Python repair on a local Kubernetes cluster and GKE 1.37.3 with two `c3-standard-4` sandbox nodes. `ax promote` copies the Task, Workspace, and Gateway definitions and runs the task afresh in the destination. The destination Secret must be configured separately. The example’s task script runs the tests and records their exit status. Platform-enforced budgets and first-class verification are described as roadmap work. [AX walkthrough](https://developers.googleblog.com/en/run-ai-agents-on-kubernetes-with-ax/) · [AX v0.4.0 release](https://github.com/google/ax/releases/tag/v0.4.0)

## Sources and verification scope

- Drake Williams and Maya Wang, [*How to choose the right architecture for your AI agents*](https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents), Google Cloud Blog, 2026-12-10. Checked on 2026-12-14 JST against the linked AX walkthrough, release, GKE documentation, and the reference README. The walkthrough is Google’s report for one task. Comparative performance, multitenant isolation, and an end-to-end coder-to-verifier deployment were not independently tested for this note.

## Related note

[Google Cloud’s multi-agent coding guardrails](../coding-agents/2026-google-cloud-multi-agent-coding-guardrails.md) covers experiments using independent tests as a distinct quality control.
