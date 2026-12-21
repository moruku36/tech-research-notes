**English** | [日本語](2026-openai-voyager-gpt-ada.ja.md)

# Evaluating parallel development with OpenAI Voyager and GPT-Ada

## Overview

[OpenAI describes Voyager](https://openai.com/index/voyager/) as a program for selected companies and research institutions. Partners may run models directly or have OpenAI researchers run experiments for them. OpenAI lists Codex, its API and partner platforms as channels for GPT-Ada, the first model offered. The [system card addendum](https://deploymentsafety.openai.com/gpt-ada) specifies an invitation-only enterprise preview with eligibility checks, geographic requirements and additional terms.

For the [jillclimb JavaScript engine](https://github.com/openai/jillclimb), an engineer set the initial design, chose the tests and required safe Rust without the standard library or external dependencies. OpenAI reports about 70 concurrent GPT-Ada agents, over 3,000 agent-hours and over 12,000 vCPU-hours in two days. The engine passed nearly all the selected tests. The chart credits several models with the final result.

## Six practical points

1. Define the problem, data transfer limits and who can run experiments before requesting access.
2. Preserve the human design decisions, dependency restrictions and acceptance criteria for repeat evaluations.
3. Use elapsed time for delivery planning and cumulative agent time, CPU and memory usage for budgeting.
4. Vary concurrency and measure both time saved and additional integration work.
5. Report excluded features and remaining failures alongside the pass rate on selected tests.
6. Record code revisions and model assignments at each checkpoint so the final score retains its multi-model attribution.

## Sources and verification scope

- Added on 2026-12-22 JST. Checked availability, the engineering example and chart notes in the [English announcement](https://openai.com/index/voyager/) and [Japanese edition](https://openai.com/ja-JP/index/voyager/) against the addendum overview and public repository description.
- OpenAI supplied the resource figures. We did not build the engine, rerun the tests or measure costs. General availability and customer pricing remain unverified.

[Theme index](README.md)
