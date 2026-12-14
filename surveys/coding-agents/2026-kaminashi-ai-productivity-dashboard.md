**English** | [日本語](2026-kaminashi-ai-productivity-dashboard.ja.md)

# Kaminashi’s AI productivity dashboard and what its PR metrics measure

## Overview

- **What the sample measures.** The dashboard groups GitHub pull requests by merge month over a rolling 365-day window. It shows change volume, time from PR creation to merge, recorded human review activity, titles that suggest reversions or fixes, and test-file and AI involvement indicators. The screenshots use dummy data. The article presents a measurement design for iteration and leaves the effect on Kaminashi’s productivity unmeasured. [Kaminashi engineering blog](https://kaminashi-developer.hatenablog.jp/entry/ai-productivity-dashboard)
- **Effort Point (EP).** The prompt assigns a score to each PR based on added plus deleted lines after specified exclusions. For example, a PR with 100 included changed lines earns 2 points, and one with 101 earns 3. A change in PR size or in how work is split can move total EP without showing any change in time spent or value delivered. Even comments per EP can fall solely because the denominator rises. [Kaminashi engineering blog, aggregation specification](https://kaminashi-developer.hatenablog.jp/entry/ai-productivity-dashboard)
- **What inspired the guardrails.** The article borrows from the Claude Code team’s account of reviewing changes early and assigning human approval by risk. Anthropic described automatic tightening of approvals when reverts or incidents rise as a proposal in its October article. Kaminashi’s sample charts the signals, and the sample prompt specifies no such enforcement mechanism. [Claude Code team’s October report](https://claude.dev/blog/solving-code-review-at-anthropic/) · [Kaminashi engineering blog](https://kaminashi-developer.hatenablog.jp/entry/ai-productivity-dashboard)

## Six practical points

- Compare EP and PR size within a repository and work type, with stable boundaries for included files.
- Pair first-review latency with the number and age of open PRs awaiting review.
- Check representative PRs to see whether review counts miss author review, pre-PR feedback, or external review.
- Link revert and fix PRs to the original change and to deployment or incident records where available.
- Check actual test outcomes and sample the AI attribution rules against known assisted changes.
- Review the metrics at team level alongside product outcomes before changing approval policy.

## Where the proxies can mislead

- **Review coverage.** The sample measures first human review only for merged PRs with a qualifying human review. Open PRs and PRs merged without such a review do not contribute to the wait calculation. It also excludes the PR author from human review counts. The collection prompt caps files, reviews, and conversation comments per PR. Incomplete pages can affect the metrics, so retain a completeness flag or fetch the missing pages. [Kaminashi engineering blog](https://kaminashi-developer.hatenablog.jp/entry/ai-productivity-dashboard) · [GitHub GraphQL pagination](https://docs.github.com/en/graphql/guides/using-pagination-in-the-graphql-api)
- **Quality after merge.** The sample counts PRs whose titles look like reversions and uses titles or branch names to flag fixes. These PRs enter the month in which they merge. The measure can miss fixes under different names and does not identify which original changes failed. DORA’s change fail rate has deployments as its denominator and uses the need for intervention after deployment. A test path touched in a PR also gives no evidence that the tests ran or covered the changed behavior. [Kaminashi engineering blog](https://kaminashi-developer.hatenablog.jp/entry/ai-productivity-dashboard) · [DORA metrics guide](https://dora.dev/guides/dora-metrics/)
- **AI involvement.** The sample looks for Claude-specific signals in the merge message, PR body, or branch name. Other tools and assistance without those traces can go uncounted. The retrospective view can help locate a bottleneck, while a causal claim about AI’s effect would need a comparison that accounts for changes in work mix, staffing, and process. [Kaminashi engineering blog](https://kaminashi-developer.hatenablog.jp/entry/ai-productivity-dashboard)

## Sources and verification scope

- daipresents, [Kaminashi engineering blog article](https://kaminashi-developer.hatenablog.jp/entry/ai-productivity-dashboard), published 2026-12-14 JST. Read the full public article, its sample-data captions, and the embedded collection and aggregation prompt. Checked the stated metric definitions against the sources above on 2026-12-14 JST.
- Related primary sources. [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/), [DORA’s software delivery performance metrics](https://dora.dev/guides/dora-metrics/), and [GitHub’s pagination guide](https://docs.github.com/en/graphql/guides/using-pagination-in-the-graphql-api). The dashboard was not rerun and internal Kaminashi data were not available for verification.

## Related notes

- [How the Claude Code team does code review](2026-claude-code-review.md)
- [Claude Ship: pull request review, remediation, and approval](2026-anthropic-claude-ship-review-approval.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
