**English** | [日本語](2026-shared-decision-ontology.ja.md)

# Do agents agree when they share decision rules?

## Overview

[Huynh et al.](https://arxiv.org/abs/2612.48057) use a DMN diagram to assign each part of a decision to an agent, a rule or a person. Agents submit typed proposals through MCP. A deterministic core applies rules and records outcomes. This extends the question raised by the [Hitachi FDE example](../articles/2026-hitachi-fde-ontology.md) from modeling concepts to assigning decision authority.

### Agreement and correctness

A priority floor applied to 50 of 200 Apache Jira bugs. On those 50, all four agents agreed on 13 cases without the ontology and 44 with the core. Chance-adjusted agreement (Fleiss’ κ) rose from 0.27 to 0.82. The sample deliberately included all 50 applicable cases from a pool of 1,000. Floors can lead to excessive priority, and under-triage did not improve on the other 150 bugs.

### Evidence going into the rules

On 207 EntCollabBench approval decisions, the Scripted client still differed from the reference 59 times with the core. In 49 of those errors it got the facts right but misread evidence, often reporting an absent pre-approval as present. Replay can reproduce a decision even when its inputs are wrong.

## Six practical steps

1. Separate fact extraction, evidence checks and rule application.
2. Assign each step to a person, model or rule.
3. Link claims of prior approval to the original record.
4. Evaluate cases with and without triggered rules separately.
5. Report agreement alongside over-triage and under-triage.
6. When changing models, test replay and fresh extraction from original documents separately.

## Sources and scope

Added 2027-01-01 JST. [December 30, 2026 preprint](https://arxiv.org/html/2612.48057v1). Reviewed Tables 7 and 9, section 5.2 and validity threats. Approval cases came from a benchmark, not company audit records. Results were not independently reproduced.

[Topic index](README.md)
