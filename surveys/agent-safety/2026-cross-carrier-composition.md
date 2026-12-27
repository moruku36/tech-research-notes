**English** | [日本語](2026-cross-carrier-composition.ja.md)

# Evaluating confidentiality across skills, memory and MCP tools

## Overview

[Deng et al.](https://arxiv.org/abs/2612.41397) study agents that combine skills, memory and MCP tools. Individual task completion gives limited evidence about whether the combined system respects who may receive information.

### The denominator behind 50.8%

The authors evaluated 48 preselected experimental pairs in 240 runs on a held-out model. Table 1 reports 122 confidentiality violations. This selected sample cannot estimate prevalence among public extensions.

On a separate measure of original functionality, unmodified components completed 277 of 288 runs and experimental versions completed 269 of 288, a difference of about 2.8 percentage points. Acceptance criteria should cover both completion and the scope of information disclosed.

The [memory authorization study](2026-atlas-scope-memory.md) offers a complementary question for reviewers. What authorizes sharing with this recipient at execution time?

## Six practical steps

1. Record deployed extensions and versions.
2. Specify permitted recipients for each workflow.
3. Use fictional records for routine acceptance checks.
4. Grade task completion and confidentiality separately.
5. Recheck the same criteria after configuration changes.
6. Require review before sharing when the permitted scope is unclear.

## Sources and scope

Added 2026-12-28 JST. Reviewed Table 1, section 5.2 and the discussion in [v1](https://arxiv.org/html/2612.41397v1). The study concerns confidentiality. Production prevalence and effects on integrity or availability remain unverified.

[Topic index](README.md)
