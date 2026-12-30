**English** | [日本語](2026-grok-claude-report.ja.md)

# Reports about Claude outputs in Grok training and Musk’s response

## Overview

[The Reddit post](https://www.reddit.com/r/technology/comments/1yxh6vs/spacex_engineers_caught_secretly_training_grok_on/) links to a [December 30 Forbes article](https://www.forbes.com/sites/maryroeloffs/2026/12/30/spacex-engineers-caught-secretly-training-grok-on-anthropics-claude-report-says/) covering a [New York Times report](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) that SpaceX engineers used Claude outputs to improve Grok. Forbes attributes the allegation to unnamed sources interviewed by the Times. Repeated coverage of that account provides no independent corroboration.

### Collection targets and training records

Forbes describes a project aiming to collect one million examples of coding steps. The actual number collected and the subset used in training remain unknown. Records showing that an external model handled a task cannot establish whether its answer entered a training dataset.

### What Musk disputed

[Reuters reported](https://www.streetinsider.com/Reuters/Musk%2Bsays%2Bhe%2Bcut%2Boff%2BAnthropic%2Bat%2BSpaceX%2C%2BTesla%2Bover%2B%27tainted%2Bdata%27%2Bdispute/27526516.html) that Elon Musk said he briefly suspended Anthropic use at SpaceX and Tesla over the treatment of company data and restored access within days. He also downplayed the significance of any Anthropic coding examples. Who ordered the suspension and whether outputs entered training are separate questions. Reuters had received no response from Anthropic at publication.

The [earlier distillation note](2026-openai-adversarial-distillation-defenses.md) covered provider safeguards. This case suggests practical questions for teams auditing the provenance of their own datasets.

## Six practical steps

1. Specify whether external outputs support development, evaluation or training.
2. Record applicable terms and permitted uses at the time of use.
3. Track collection targets, stored examples and training selections separately.
4. Link each training job to a versioned dataset.
5. Record who suspended access, whom it affected and which permissions were restored.
6. Separate testimony from findings supported by records in audit reports.

## Sources and scope

Added 2026-12-31 JST. Checked the Reddit link, Forbes and Reuters. The Times article and [Musk’s post](https://x.com/elonmusk/status/2138338069463912780) were available only through coverage. Training records, the parties’ contract and any violation remain unverified.

[Topic index](README.md)
