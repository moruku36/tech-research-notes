**English** | [日本語](2026-authorization-preserving-context.ja.md)

# Preserving source permissions across summaries and handoffs

## Overview

[Zhu and Wang](https://arxiv.org/abs/2612.40743) describe a checkpoint that contains a summary of material the agent could read yesterday. Today the grant has expired. Restoring the checkpoint could reuse that material without retrieving it again.

The proposed protocol stores provenance, purpose, expiry and obligations separately from prose. A summary can be used only in ways all its inputs permit and inherits their obligations. Before dispatch, a gate accounts for each part of the assembled model request and checks its lineage against current permissions.

### What the checker established

The authors report that their checker accepted three valid traces and rejected 78 altered traces from 39 variants. In a separate static audit, 963 transformations shortened material from public Skills and other sources while retaining six relations, including lineage and purpose. Removing one of five relations at a time led to 4,815 rejections. These checks cannot establish whether the prose accurately conveys the source.

## Six practical steps

1. Store source IDs and terms of use separately from summaries.
2. Keep links to the originals through repeated summarization.
3. Keep summarized tool output at its original authority level.
4. Revoke access during a pause and test the decision on resume.
5. Check the intended purpose and recipient together at handoff.
6. Log dispatch claims, network sends and external completion separately.

## Sources and scope

Added 2026-12-26 JST. Reviewed the examples, assumptions and evaluation in [v1](https://arxiv.org/html/2612.40743v1). The guarantees require mediation of every relevant operation. The frozen Codex CLI and Gemini CLI adapters cover logical requests. The authors did not observe live sends or external effects in these tests. I did not reproduce them.

[Topic index](README.md)
