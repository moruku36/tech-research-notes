**English** | [日本語](2026-claude-science-migration-sharing.ja.md)

# Claude Science moves into Claude

## Overview

- Anthropic’s December 15 announcement describes the Claude Science beta moving into Claude on web and desktop. It lists December 16, 2026 as the final date for standalone access on Pro, Max, Ultra, and Team, and January 8, 2027 on Enterprise. Eligible Team and Enterprise organizations require an Owner to enable the feature and can share work with colleagues.
- The migration FAQ says selected projects, chats, saved files, and project memory are copied to the Claude account. Originals remain on the computer or server where they were stored. Remote compute and connector access require setup again. Some items, including old file versions and most manually typed Notebook code, do not transfer as project content.
- The announcement points to individual cases. The UV sky map uses predictions for roughly one-third of the sky without observations, and a scientist spotted a calibration artifact two agent reviews had missed. In analytical chemistry, Anthropic reports two parallel analyses of one routine sample took 23 and 19 minutes, with a purity estimate of 96.4% versus the lab’s 96.33%. The nine-loop physics case reports an expert check of the result.

## Six practical points

- Confirm organization eligibility, Owner activation, and permission to copy lab data into the Claude account.
- Inventory projects, chats, inputs, and files on each computer or server before switching, and preserve the originals.
- Use the migration report to account for skipped files and export required Notebook code and file versions separately.
- Let running jobs finish before switching. Reconnect the cluster and confirm permissions using a small test job.
- Verify who can open shared work and whether they can access its inputs and compute environment.
- Re-run a known result with recorded code, inputs, and dependencies. Check output against the accepted result before extending the workflow.

## What remains unverified

- Availability and migration rules were checked against Anthropic’s public documentation. No account migration, collaborator access, or remote job was tested.
- The case reports illustrate specific workflows and checks. Repeatability across labs and tasks, the effect on review effort, and reproduction of the reported results were not independently verified.

## Sources and verification scope

- Checked the December 15 announcement and changelog update on December 16, 2026 JST. The supplied Japanese-locale URL served an English article body when checked. [Announcement](https://claude.com/resources/articles/claude-science-easier-to-use-and-share) · [Supplied URL](https://claude.com/ja/resources/articles/claude-science-easier-to-use-and-share) · [Changelog](https://claude.com/changelog/claude-science-moving-into-claude)
- Reviewed the FAQ sections on local storage, what gets copied, and what must be reconnected. [Migration FAQ](https://claude.com/docs/claude-science/migration-faq)
- Checked the project accounts cited by the announcement, including the analytical chemistry section of Anthropic’s research article. [UV sky map](https://www.anthropic.com/research/the-missing-map-of-the-sky) · [Analytical chemistry case](https://www.anthropic.com/research/Claude-accelerates-protein-design) · [Nine-loop calculation](https://www.anthropic.com/research/yes-claude-can-do-nine-loops)

## Related note

- [Google’s AI in Science study and what the usage data shows](2026-google-ai-in-science-early-insights.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
