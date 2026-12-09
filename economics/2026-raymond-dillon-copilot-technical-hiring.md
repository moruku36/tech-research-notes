**English** | [日本語](2026-raymond-dillon-copilot-technical-hiring.ja.md)

# GitHub Copilot and technical hiring: what the 29% estimate means

## Overview

- Raymond and Dillon link GitHub licensing and contract records to Revelio Labs employment data for 5,414 multinational firms, all existing GitHub customers before launch. Adoption begins with the first recorded Copilot license, not with measured use by developers.
- The authors use the first scheduled GitHub contract review after enterprise Copilot’s launch, from schedules recorded before launch. Twelve months after review, adoption probability was 19.3 percentage points higher and monthly technical hiring was 7.6% lower relative to not-yet-reviewed firms. These are effects estimated for reaching review, not the effect of adoption itself.
- The fourth-quarter instrumental-variable estimate is **29% lower quarterly technical hiring** for firms whose adoption was brought forward by review. It is imprecise (95% firm-block bootstrap interval −0.948 to +0.088 log points, equivalent to roughly −61% to +9%). The decline is concentrated among junior hires in coding-heavy roles. No corresponding change in separations, technical headcount, or posting duration was statistically detectable over the studied horizon.

## Six practical points

- Track first licenses, actual use, and how tasks change separately. Enterprise adoption does not show how often staff use the tool.
- Keep hiring flows, separations, technical headcount, and vacancy duration separate. Fewer hires are not layoffs.
- Break down hiring by seniority and role. A shift away from coding-heavy junior roles can be hidden in the total.
- Compare like-for-like firms or teams around rollout, and record hiring freezes, procurement changes, and pre-existing trends.
- Report confidence intervals and the eligible comparison group. Do not use the 29% point estimate as a staffing forecast.
- Track how mentoring, review, and progression change for junior staff. The paper does not test those longer-run outcomes.

## Sources and verification scope

- Lindsey Raymond (MIT) and Eleanor Wiske Dillon (Microsoft Research), *AI-Assisted Programming and Labor Demand*, arXiv v1, submitted 2026-11-23. [arXiv record](https://arxiv.org/abs/2611.31083) and [versioned full text](https://arxiv.org/html/2611.31083v1).
- Reviewed on 2026-12-09 JST. Checked Sections 2–4 and 6, plus the appendix’s sample construction and key estimates. Checked the quoted interval and converted it from log points using `exp(x) − 1`. Did not independently access the underlying records or re-estimate the results.

## What the evidence supports

Earlier adoption is not an apples-to-apples comparison by itself. The review design is stronger, and the authors find no analogous hiring shift around pre-launch reviews and report robustness to size and sector controls. The adoption estimate still assumes that scheduled review affects hiring only through Copilot and other identification conditions hold. The study measures short-run changes within incumbent GitHub customers, not the net effect on jobs across employers, the experience of individual developers, or the impact of later coding agents.

## Related note

[How employment is changing at Anthropic](../surveys/articles/d2026-anthropic-employment-changes.md) is a separate, single-company descriptive report, not a replication of the Copilot estimate.
