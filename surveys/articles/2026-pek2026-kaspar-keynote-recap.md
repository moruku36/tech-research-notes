**English** | [日本語](2026-pek2026-kaspar-keynote-recap.ja.md)

# PEK2026 keynote retrospective and agentic development platforms

## Overview

Platform Engineering Meetup streamed a retrospective on Kaspar von Grünberg’s PEK2026 session on December 18, 2026 JST. The 1-hour 35-minute archive is separate from his September 26 keynote in Tokyo. In the original keynote, von Grünberg proposes running coding agents on an internal developer platform (IDP) with separate layers for tooling, development paths, and agent infrastructure. The official slides give concrete starting workflows and cite self-reported survey results. [December retrospective](https://www.youtube.com/live/NytC9DAu5-c) · [September keynote archive](https://www.cnia.io/pek2026/archive/keynote/)

## Six practical points

1. Inventory existing CI, deployment, and observability tools before adding agent infrastructure. Describe which workflows use them and who owns their entry points and completion criteria. [Keynote archive, 20:19–33:51](https://www.youtube.com/watch?v=BppW2scoJkg&t=1219s)
2. Start PR review with read access to code and permission to post comments. Measure which findings reviewers accept and how much time review takes. The slides describe this as a starting point for testing context assembly, evaluation, and tracing. [Keynote slides, slide 16](https://docs.google.com/presentation/d/1mi5b58f3lLvSdLQvmM__FX-_TSD9yMBhpK8xWKtGIqY/htmlpresent)
3. In the change validation workflow, let CI report failures the agent can act on. Set a retry limit and have a person review the evidence before promotion. The slides use three retries as an example. [Keynote slides, slides 16–17](https://docs.google.com/presentation/d/1mi5b58f3lLvSdLQvmM__FX-_TSD9yMBhpK8xWKtGIqY/htmlpresent)
4. Give each agent a scoped identity and an isolated workspace. Log dispatch, failed checks, retries, and approvals so reviewers can reconstruct how the change passed. [Keynote slides, slide 18](https://docs.google.com/presentation/d/1mi5b58f3lLvSdLQvmM__FX-_TSD9yMBhpK8xWKtGIqY/htmlpresent)
5. Create a local throughput and cost baseline before adopting the proposed maturity model. The slides cite Weave Intelligence’s survey of 350 professionals overall. Among respondents at Levels 2 and 3, 36% and 60%, respectively, reported at least doubling engineering throughput. This comparison uses self-reports from different groups. The public material reviewed gives no denominators by level and establishes no causal effect from moving between levels. [Weave Intelligence’s survey-based report](https://weaveintelligence.io/research/navigating-ai-transformation-from-agent-sprawl-to-agentic-enterprise)
6. Use the organizers’ Platform City trial to study feedback design. They report 181 app deployments by 114 participants on the conference platform. Their design guide explains its standardized health checks and failure feedback. Long-term operation and production reliability need their own evidence. [Platform City design](https://www.cnia.io/pek2026/blog/platform-city-agentic-idp.md/) · [Organizer recap](https://platformengineering.org/blog/platform-engineering-kaigi-2026-recap-from-concept-to-practice-finding-ai-native-answers-together)

## Sources and verification scope

On December 19, 2026 JST, checked the retrospective’s public YouTube title, channel, and broadcast metadata. The public player exposed no caption track and the media requests returned HTTP 403 in this environment. The retrospective’s spoken discussion remains unverified. The technical summary uses the September keynote’s [official session description](https://www.cnia.io/pek2026/sessions/keynote/), [chapter index](https://www.cnia.io/pek2026/archive/keynote/), and [slides and speaker notes](https://docs.google.com/presentation/d/1mi5b58f3lLvSdLQvmM__FX-_TSD9yMBhpK8xWKtGIqY/htmlpresent). Also read the cited public survey summary and the organizers’ Platform City materials. The survey responses and experiment logs were not independently checked.

## Related notes

- [Agent harness design and evaluation](../coding-agents/2026-anthropic-unhobbling-agent-harnesses.md)
- [Google Cloud’s agent topology choices](../llm-infrastructure/2026-google-cloud-agent-topologies.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
