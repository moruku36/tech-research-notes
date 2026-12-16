**English** | [日本語](2026-claude-code-team-artifacts.ja.md)

# How the Claude Code team maintains shared artifacts

## Overview

Kevin Martin’s December 16, 2026 article describes how Anthropic’s Claude Code team uses artifacts for both one-time work and ongoing coordination. A review brief serves a batch of changes, while a project tracker stays useful because the team links to it from weekly updates and records revisions. The team also reports using live connector data for dashboards and scheduled tasks for a reviewer’s queue. These are examples from Anthropic’s own teams. [Article](https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts)

## Six practical points

1. Set an end point for a one-time artifact. A review brief has served its purpose when the changes merge. Carry actual decisions into the PR and save a reusable prompt or layout if the format worked.
2. Assign someone to maintain a tracker that people rely on. Record the source, last successful refresh, and changes to milestones or ownership. For a KPI dashboard, show when each result was refreshed. [Artifacts guide](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)
3. Give readers one URL for current status, and keep a dated record of decisions that need to be cited later. Claude Code can republish to the same URL from another session. [Claude Code documentation](https://code.claude.com/docs/en/artifacts#update-an-artifact)
4. Check what a teammate sees. Connectors normally use the viewer’s access, so readers can see different results. Claude Data’s live sharing beta can show people in the organization results from the sharing editor’s connection. [Sharing guide](https://support.claude.com/en/articles/9547008-share-artifacts)
5. Choose personal or shared storage according to who should see the saved records. The default per-artifact data limit is 100 MB or 25,000 records, whichever comes first. [Storage documentation](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)
6. Point the cloud scheduled task at an existing artifact and check that it actually published a fresh version. Claude Code cloud scheduled tasks are in research preview. Republishing can require approval depending on permission mode, sharing, and capabilities such as connector calls. A successful session can still leave the page stale. [Scheduled task documentation](https://code.claude.com/docs/en/routines)

## Sources and verification scope

- Read the full [English article](https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts) on December 17, 2026 JST and checked the [Japanese locale URL](https://claude.com/ja/resources/articles/how-the-claude-code-team-uses-artifacts), which displayed the article body in English. The screenshots are illustrative.
- Cross-checked the documented behavior against the [Claude Code artifact guide](https://code.claude.com/docs/en/artifacts), [sharing guide](https://support.claude.com/en/articles/9547008-share-artifacts), [storage documentation](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them), and [scheduled task documentation](https://code.claude.com/docs/en/routines). The team’s internal run history, maintenance costs, and effect on review or coordination time remain unverified. This review covered public documentation and did not run a live artifact or scheduled task.

Related reading covers [verification practices for Claude Code](2026-claude-code-verification-practices.md) and [handoffs in long-running ChatGPT work](../human-ai-collaboration/2026-chatgpt-long-running-work.md).

[Theme index](README.md)
