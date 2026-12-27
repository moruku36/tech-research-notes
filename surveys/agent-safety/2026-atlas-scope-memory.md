**English** | [日本語](2026-atlas-scope-memory.ja.md)

# How ATLAS-Scope checks permission to use remembered tool arguments

## Overview

[Liu et al.](https://arxiv.org/abs/2612.40629) distinguish recalling information from permission to act on it. For example, remembering where an invoice went does not establish permission to send a contract to the same address.

### Preserving limits through summaries

ATLAS-Scope turns verified delegations into receipts for sensitive arguments. Summaries and merges retain only authority jointly supported by their sources. Before dispatch, a monitor checks each receipt against current conditions and seeks authenticated clarification when authority is missing.

### Reading the evaluation

Across ten combinations of five models and two benchmarks, the authors report a mean unauthorized tool-call success rate of 0.84% and a mean benign task success rate of 95.56%. Eight combinations had zero unauthorized successes. The two metrics use different tests and are not complements. Simulated or protocol-supplied replies cannot measure the human burden of clarification.

The earlier [context authorization paper](2026-authorization-preserving-context.md) examines complete model requests. This study focuses on individual arguments to external actions.

## Six practical steps

1. Separate candidate values from evidence of permission.
2. Check the recipient and document purpose together.
3. Preserve links to delegation records through summaries.
4. Recheck expiry immediately before dispatch.
5. Hold delivery pending confirmation if authority is missing.
6. Report normal task success alongside time spent waiting for clarification.

## Sources and scope

Added 2026-12-28 JST. Reviewed the authorization design, aggregate results and limitations in [v1](https://arxiv.org/html/2612.40629v1). The address example is illustrative. I did not repeat the experiments or measure human response times.

[Topic index](README.md)
