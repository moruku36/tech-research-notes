**English** | [日本語](2026-xtm-agent-acceptance.ja.md)

# Independent acceptance checks for an in-house coding agent’s PR

## Overview

[laiso’s December 22 report](https://zenn.dev/xtm_blog/articles/inhouse-coding-agent-now) describes a pipeline under development by the team at Kyoto University of the Arts. The [September design](https://zenn.dev/xtm_blog/articles/689d035440c0ae) already produced a PR from requirements. The team is now testing a dialogue in which a product owner (PO) and an agent draft requirements and acceptance criteria together.

In a fictional faculty directory, a 1 KB request limit conflicted with an exhaustive list of rejection reasons. A separate design reviewer agent offered options. The acting PO chose to add oversized requests to the list, and the team updated the acceptance criteria to match. The agent needed no clarification about which clock to use because the requirements already specified server time.

### What the second check found

The team tracks execution in RunBoard and manually invokes the Claude Code skill `ac-verify` when needed. It launches the app from the PR branch and checks the UI and API without relying on pipeline verdicts.

On one directory PR that passed every pipeline check, the author reports 115 full matches, five partial matches and zero failures across 120 criteria. Both UI and API blocked edits to retired faculty records, but the explanation appeared before the name instead of after it. Five screens had Japanese body text yet retained the English template title in browser tabs. All five discrepancies fell outside existing checks. Ambiguous requirements may also explain a partial match.

### Measuring changes

Frontend, backend and end-to-end stages can run separately. Google Cloud Batch provisions a disposable VM per run. Building on the [design system](https://zenn.dev/xtm_blog/articles/design-system-as-design-harness), the team mapped UI uses to required components and forbidden alternatives in AGENTS.md. All three generations used prescribed components in all 12 categories. One instance sufficed per category, so the team also counts remaining raw HTML tags.

## Six practical steps

1. Version requirements and acceptance criteria together.
2. Return unresolved decisions to the PO with options.
3. Rerun the affected stage before testing the entire workflow.
4. Track PR creation and user-visible behavior separately.
5. Decide whether each partial match calls for changes to code, specifications or tests.
6. Track both category coverage and remaining UI replacements.

## Sources and scope

Added 2026-12-22 JST. Read the three linked articles. As in the [CFD port](2026-cfd-fortran-cpp-bitwise.md), independent checks went beyond tests selected during generation. This was a pre-production report. We did not run the skill, reproduce the PR or verify labor savings.

[Topic index](README.md)
