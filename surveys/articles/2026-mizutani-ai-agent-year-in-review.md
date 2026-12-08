**English** | [日本語](2026-mizutani-ai-agent-year-in-review.ja.md)

# Ken Mizutani’s 2026 AI agent review and what its evidence measures

## Overview

- In a year-end interview, Parks and AIDB’s Ken Mizutani argues that AI use shifted from answering questions toward doing work through tools, with coding and computer use as examples. His account is a practitioner’s perspective, not a measure of how widely autonomous work succeeded.
- The useful distinction is between model capability and the behavior of the system that runs it. Tools, permissions, task context, and verification can change the outcome without changing the model.
- The interview connects this shift to job design, oversight, and forecasts such as proactive assistants. Benchmark results, evidence about hiring demand, and forecasts support different conclusions.

## Six practical points

- Evaluate a specific workflow, including its expected output, edge cases, failure recovery, and who accepts the result.
- Record the model version, effort, tools, harness, and permissions. To isolate a change, keep the rest of the setup fixed.
- Measure usable completions, reviewer time, and rework as well as runtime or task scores.
- Bound unattended runs and start with read-only access where feasible. Require approval for consequential writes or external actions, and provide monitoring and a stop control.
- Keep supervised work in the junior development path so newer engineers can still learn to test, review, and maintain changes.
- Record the denominator and evidence type before citing a trend. A benchmark score, a job ad, and a paper title match are different units.

## Selected claims checked against their sources

| Claim area | What the source supports and what it does not |
| --- | --- |
| Model benchmark | Anthropic reports 66.4% for Opus 5.5 at xhigh effort and 52.3% for Opus 5 in its Terminal-Bench 4.0 setup. These are vendor-reported benchmark results, not completion rates on a team’s production work. |
| Harness effects | On ProgramBench, Hu et al.’s preprint (Table 6) reports NanoHarness gains over mini-SWE-agent of 7.37 points for Qwen3.7-Max and 6.21 for DeepSeek-V4-Pro. These are changes in benchmark scores for two fixed models, not a general gain in real-world task completion. |
| Entry-level software work | IZA Discussion Paper 18723 reports an estimated 14–15% decline in U.S. junior developer vacancies relative to senior vacancies around ChatGPT’s public release, using Lightcast online postings. It does not count hires or layoffs, measure each employer’s adoption, or establish the same pattern in Japan. |
| Attention to agent security | AIDB’s title-and-abstract search of about 92,000 selected arXiv records reports that the share of matched candidates for research on attacks against agents rose from 1.81% in January to 3.43% in October 2026. These are keyword matches in AIDB’s collection, not manually classified research or incident counts. |

Mizutani’s expectation that proactive assistants will spread is a forecast. For a rollout, a better signal than hours of unattended operation would be accepted work that still saves time after review and recovery.

## Sources and review scope

- Read all five chapters and the editorial supplement in the interview by 佐野桃木 on 2026-12-09 JST. The interview took place on November 17, 2026, was supplemented as of December 1, and was published December 8.
- Checked the four claims above against the respective model release, harness study, working-paper abstract, and the indexed public text of AIDB’s analysis. Direct requests for the AIDB page returned HTTP 503. Did not rerun evaluations, recalculate corpus or labor data, or independently verify every product, incident, survey, and forecast mentioned.
- [Original interview](https://ceo-archives.jp/articles/0027-parks-mizutani/) · [Anthropic benchmark table](https://www.anthropic.com/claude-opus-5-5#performance-and-cost-effectiveness) · [Hu et al., arXiv v1](https://arxiv.org/html/2609.32459v1) · [IZA Discussion Paper 18723](https://docs.iza.org/dp18723.pdf) · [AIDB’s count and method](https://ai-data-base.com/archives/150964)

## Related notes

- [Freehand and model capability in agent harness comparisons](../coding-agents/2026-freehand-agent-harness-model-capability.md)
- [Anthropic’s playbook for taking agents into production](../coding-agents/2026-anthropic-fde-agent-production-playbook.md)
