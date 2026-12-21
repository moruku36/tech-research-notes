**English** | [日本語](2026-openshell-kubernetes-runtime-controls.ja.md)

# Checking isolation and network approvals in OpenShell on Kubernetes

## Overview

In a [December 18, 2026 walkthrough](https://developer.nvidia.com/ja-jp/blog/running-ai-agents-securely-with-openshell-on-kubernetes/), NVIDIA’s Masaomi Tokunaga, Junichiro Iwasawa, and Phan Linh ran OpenCode 2.3.2 with OpenShell 0.1.11 on kind 0.33.0. A connection to GitHub failed initially and succeeded on retry after an operator approved a proposed rule in the terminal interface. To interpret this result, identify which component initiates each connection and what the approval covers.

## Six practical points

1. Identify who creates each Pod. OpenShell Gateway creates a supervisor Pod and a Kubernetes Sandbox resource. The Agent Sandbox controller observes that resource and creates the workload Pod that runs the agent. When startup stalls, check resource creation and controller reconciliation separately. [Architecture](https://developer.nvidia.com/ja-jp/blog/running-ai-agents-securely-with-openshell-on-kubernetes/#kubernetes_の構成図) · [Agent Sandbox](https://agent-sandbox.sigs.k8s.io/docs/)
2. Check process and file controls on the worker node. The setup runs without root, drops all Linux capabilities, filters system calls with seccomp, and limits path access with Landlock. The article specifies Linux 6.2 or later with Landlock ABI 3 or higher enabled. Its test kernel was 6.8.0-138-generic. [Four boundaries](https://developer.nvidia.com/ja-jp/blog/running-ai-agents-securely-with-openshell-on-kubernetes/#4_つの境界) · [Driver documentation](https://github.com/ai-openshell/openshell/blob/v0.1.11/crates/openshell-driver-kubernetes/README.md#L73-L85)
3. Verify that the cluster network plugin (CNI) enforces NetworkPolicy for both ingress and egress in every sandbox namespace. Kubernetes accepts policies even without enforcement. Check all applicable rules together because permissions combine as a union for each direction. [OpenShell prerequisites](https://docs.nvidia.com/openshell/v0.1.11/kubernetes/setup) · [Kubernetes semantics](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
4. Separate the control connection from upstream traffic. For new runtimes in v0.1.11, the workload initiates the TCP connection to the supervisor. The supervisor authorizes and opens upstream connections. Legacy generations can use the opposite direction for control. [Connection modes](https://github.com/ai-openshell/openshell/blob/v0.1.11/crates/openshell-driver-kubernetes/README.md#L113-L150)
5. Review credential destinations. In the OpenAI example, the workload receives a placeholder in its environment. The supervisor supplies the actual key for eligible destinations. Check both the provider’s endpoints and the permissions the upstream service grants the key. [Walkthrough](https://developer.nvidia.com/ja-jp/blog/running-ai-agents-securely-with-openshell-on-kubernetes/#sandbox_の作成) · [Provider documentation](https://docs.nvidia.com/openshell/v0.1.11/how-it-works/providers/overview)
6. Read the executable, host, and port in the approval. The command was `wget`, while the proposed layer 4 rule allowed `busybox` to connect to `github.com:443`. A requirement to limit requests to a repository or read operations also calls for checking HTTP method and path inspection. [Approval example](https://developer.nvidia.com/ja-jp/blog/running-ai-agents-securely-with-openshell-on-kubernetes/#network_制御の確認) · [Two stages of enforcement](https://github.com/ai-openshell/openshell/blob/v0.1.11/docs/how-it-works/policies/network-rules.mdx#L57-L97)

## Reconciling the connection direction

The [v0.1.11 setup guide](https://docs.nvidia.com/openshell/v0.1.11/kubernetes/setup) describes the supervisor opening the connection. The same release’s [creation code](https://github.com/ai-openshell/openshell/blob/v0.1.11/crates/openshell-driver-kubernetes/src/driver.rs#L2719-L2727) records `RuntimeInitiated`. The [existing-generation check](https://github.com/ai-openshell/openshell/blob/v0.1.11/crates/openshell-driver-kubernetes/src/driver.rs#L361-L383) selects `SupervisorInitiated` in cases including a missing mode annotation. The article’s diagram matches the creation code. Check the Sandbox annotations against the active runtime generation in an existing deployment.

## Sources and verification scope

- On December 21, 2026 JST, we checked the NVIDIA walkthrough, [OpenShell v0.1.11](https://github.com/ai-openshell/openshell/blob/v0.1.11/README.md) documentation and Kubernetes driver, and official Kubernetes documentation.
- The denial and successful retry are the authors’ observations. We did not reproduce the deployment, verify a cluster’s effective policies, or assess isolation across other traffic paths.

Related note on [OpenShell’s CNCF acceptance and agent infrastructure](2026-nvidia-openshell-infrastructure.md).

[Theme index](README.md)
