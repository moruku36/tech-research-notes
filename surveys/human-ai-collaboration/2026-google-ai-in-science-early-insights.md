**English** | [日本語](2026-google-ai-in-science-early-insights.ja.md)

# Google’s AI in Science study and what the usage data shows

## Overview

- The December 15 Google article summarizes *AI in Science: Early Insights*, v2. The paper combines about one million science-related Gemini interactions, 186,525 Antigravity conversation trajectories, an inventory of 22,778 specialized tools and models, and a two-wave online survey of 1,647 scientists. The four sources have different units of observation.
- The authors detect usage from at least 10 users in one or more log sources in 203 of 217 OpenAlex subfields. The logs and tool inventory together cover 54% of the 3,742 detailed task categories, unweighted. Coverage means the category met a log threshold or had a tool targeting it. These percentages describe categories represented in the data.
- Surveyed AI users reported mean net savings of 7.8 hours per week. About 36% of all respondents reported that their main research bottleneck shifted downstream over two years. About half of valid responses to the verification question reported spending more than a quarter of their saved time checking outputs. The paper reports each measure with its own denominator.

## Six practical points

- Compare representative research tasks under the team’s existing workflow and with AI assistance, using the same acceptance criteria.
- Track hands-on time, review and reruns, and elapsed time to a verified result.
- In logs, record tool mentions, executions, and successful results separately. The blog’s roughly 12% for specialized tools in Antigravity counts mentions.
- Keep the model, code, inputs, and environment with each result so another researcher can inspect and rerun it.
- Track the backlog of untested ideas and the availability of people and equipment to validate them.
- Break out results by task and discipline before applying findings to a new group.

## What remains unverified

- The Antigravity sample covers human-initiated, multi-turn consumer Gemini conversations labeled as science between October 15 and November 5, 2026. Enterprise and Workspace accounts, telemetry opt-outs, and third-party models were excluded. The task and field assignments also depend on classifier accuracy.
- The survey results are unweighted and subject to selection and recall bias. Time savings and bottleneck shifts are self-reports. The study does not identify the causal effect of AI adoption on time, reproducibility, or discoveries.

## Sources and verification scope

- Checked the December 15 post and the linked paper on December 16, 2026 JST. Reviewed the paper’s data and sampling, task coverage, survey results and Figure 15 notes, and limitations. The underlying interaction logs and survey responses were unavailable for independent verification. [Google article](https://blog.google/innovation-and-ai/technology/ai/ai-science-research-december-2026/) · [AI in Science: Early Insights, v2](https://ai.google/static/documents/AIinScience2.0.pdf)
- The earlier edition is linked as background. This note uses the December study for sample sizes and estimates. [Earlier edition](https://ai.google/static/documents/AI-in-Science.pdf)

## Related note

- [Claude Science moves into Claude](2026-claude-science-migration-sharing.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
