**English** | [日本語](2026-google-cloud-japan-fde.ja.md)

# How Google Cloud Japan FDEs hand over evaluations and contribute product fixes

## Overview

[Issei Nakamura’s December 23 account](https://zenn.dev/google_cloud_jp/articles/ddee2b440b5eff) covers his first six months as a Forward Deployed Engineer (FDE) at Google Cloud Japan. FDEs study existing workflows and systems, then spend weeks to months building production applications with customer engineers. Evaluation datasets, automated checks and operating knowledge let customers or partners assess quality after a model or tool change.

### Where to fix a problem

A workaround can unblock a deployment while engineers collaborate with product teams on a reusable fix. Nakamura cites spreadsheet support for artifacts and the addition of `pass@k` and `pass^k` to Agent Development Kit evaluations. These measures distinguish success at least once in repeated attempts from success on every attempt.

### What an HTTP success can hide

In [Kentaro Takiguchi’s companion article](https://zenn.dev/google_cloud_jp/articles/7e29a9acf06557), a gateway moved status messages appended to a conversation into the leading system instruction, changing the input prefix each turn. The experiment used `gemini-4-hydrogen` to read one source file per turn for four turns. With a fixed system instruction, the fourth turn reused 16,016 of 22,536 input tokens (71.1%). With each update folded into the prefix, reuse was zero on all four turns. The result measures cache reuse for this particular input and conversion path. It gives no project-wide savings estimate.

## Six practical steps

1. Agree on production acceptance criteria with the customer.
2. Save multi-turn examples from real workflows.
3. Compare the same inputs directly and through the gateway.
4. Record reused tokens, latency and outcomes by turn.
5. Pair each workaround with a product proposal and removal criteria.
6. Have the customer rerun evaluations and explain changes.

## Sources and scope

Added 2026-12-24 JST. Read the field account and November 25 experiment. See also [Anthropic’s deployment playbook](../coding-agents/2026-anthropic-fde-agent-production-playbook.md) and [AWS partner criteria at launch](2026-aws-forward-deployed-engineering-competency.md). Release versions and customer outcomes remain unverified. No replication.

[Topic index](README.md)
