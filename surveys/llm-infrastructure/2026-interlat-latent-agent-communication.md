**English** | [日本語](2026-interlat-latent-agent-communication.ja.md)

# Interlat: what latent agent communication speeds up

## Overview

- **Method.** Interlat lets two language-model agents exchange numerical representations from inside the models. The researchers designed the communication interface and evaluated it primarily on interactive planning in ALFWorld and symbolic reasoning in MATH. [ACL proceedings](https://aclanthology.org/2026.acl-long.1248/)
- **Latency.** In the Qwen2.5-7B ALFWorld comparison, Table 3 reports 9.19 s for full-length message generation and 0.39 s for the eight-step condition without compression training, a roughly 24× ratio. The trained eight-step variant with a lightweight bridge reports 0.20 s. All three times cover message generation. [§5.2 and Table 3](https://aclanthology.org/2026.acl-long.1248.pdf#page=7) · [Author’s explanation](https://xiaodu-flying.github.io/posts/interlat/)
- **Task success.** On seen and unseen ALFWorld tasks respectively, the authors report 70.48% and 65.42% for the full-length condition, 64.00% and 57.46% for eight steps without compression training, and 66.43% and 60.45% for the trained eight-step variant. The trained variant recovered part of the success-rate loss at that message length. [Table 3](https://aclanthology.org/2026.acl-long.1248.pdf#page=7)

## Six practical points

- Define the full-length message condition and keep task success as part of any latency comparison.
- Report message-generation time and full workflow duration separately.
- Measure transfer bytes and memory use before projecting cost savings from shorter messages.
- Keep seen and unseen task results separate when choosing a performance threshold.
- Check whether the target runtime exposes model representations before assuming the result transfers.
- Assess how operators could investigate failures and verify actions when messages are not directly readable.

## What remains open

The strongest evidence comes from controlled benchmarks with access to model internals. The paper includes limited experiments with other model pairings and agent topologies. Effects on production workflows with network transfers, tool execution, or long-running collaboration remain uncertain. The paper measures task performance and latency and identifies monitoring and debugging of latent messages as open problems. [ACL paper, §7](https://aclanthology.org/2026.acl-long.1248.pdf#page=10)

## Sources and verification scope

- Zhuoyun Du et al., [*Enabling Agents to Communicate Entirely in Latent Space*](https://aclanthology.org/2026.acl-long.1248/), ACL 2026, pp. 27106–27129. Checked the proceedings record, §5.2, Table 3 and §7 against the [arXiv full text](https://arxiv.org/html/2511.09149) and the [first author’s explanation](https://xiaodu-flying.github.io/posts/interlat/) on 2026-12-14 JST. Benchmarks were not reproduced.

## Related notes

- [Forbes JAPAN on neuralese and Microsoft’s AI oversight proposals](../agent-safety/2026-forbes-neuralese-agent-oversight.md)
- [Google Cloud’s agent topologies and what AX v0.4 demonstrates](2026-google-cloud-agent-topologies.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
