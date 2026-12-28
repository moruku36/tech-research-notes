**English** | [日本語](2026-trend-micro-sakana-supply-chain.ja.md)

# Sharing defensive guidance and approving changes across a supply chain

## Overview

[Nao Terashima’s ZDNET Japan report](https://japan.zdnet.com/article/35257018/) covers Eva Chen and David Ha at the 2026 supply chain security forum. Chen called for understanding assets and supplier relationships before an incident. Ha proposed coordinating defensive agents so that a remedy developed at one company can quickly benefit others.

### Who decides when to apply a change?

The discussion envisioned automation extending from sharing remedies to applying them. The [December 11 Hitachi alliance announcement](https://sakana.ai/hitachi-sakanaai/) gives specialists the final decision on remediation after assessing business and equipment impacts. The partners plan to combine Sakana Fugu Cyber with Hitachi’s operational technology expertise. Two plants using the same component may have different maintenance windows. Recording receipt and local approval separately helps teams locate delays.

The [Security Research Group announcement](https://sakana.ai/security-research-group/) describes publishing research and reproducible evaluations while withholding details that directly enable misuse. This distinction can guide decisions about what suppliers share.

### Continuity if a model provider changes terms

Ha raised the risk that a provider’s new terms could interrupt dependent products. Read the [domestic model roadmap](../articles/2026-sakana-sawara-rsi-interview.md) and [research group note](2026-sakana-ai-security-research-group.md) alongside an inventory of work that can continue without external services.

## Six practical steps

1. Identify the owner and supplier contact for each asset.
2. Separate shareable guidance from internal records.
3. Log receipt, impact assessment, approval and deployment times.
4. Assign responsibility for downtime decisions and recovery.
5. Set separate read and change permissions for defensive agents.
6. Exercise fallback procedures without the external model.

## Sources and scope

Added 2026-12-28 JST. Reviewed the December 28 report and two Sakana AI announcements. The original records and timing baseline for the 21-minute IIS anecdote remain unverified. It cannot establish a general response deadline. Cross-company automated deployment and operation in isolated environments were not independently verified.

[Topic index](README.md)
