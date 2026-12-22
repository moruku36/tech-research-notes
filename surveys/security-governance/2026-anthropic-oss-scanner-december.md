**English** | [日本語](2026-anthropic-oss-scanner-december.ja.md)

# How maintainers responded to Anthropic OSS Scanner reports

## Overview

[Anthropic’s December 22 report](https://www.anthropic.com/research/oss-scanner-dec-2026) covers 594 opt-in projects. By December 15 maintainers had patched about 25% of 85,077 reported issues. Among 12,253 reports Anthropic rated high or critical, 4,378 (about 36%) had been patched. Unresolved reports can still be awaiting review, so the remainder cannot estimate false positives.

### How maintainers used proposed changes

Among merged fixes, 17% used the proposal unchanged, 49% made minor edits and 34% substantially rewrote it or supplied an independent fix. Easier cases may be overrepresented among unchanged proposals, limiting comparisons of rollback rates. Projects can also opt into individual private GitHub security advisories.

## Six practical steps

1. Record receipt dates.
2. Separate pending reviews from false positives.
3. Report patch rates by severity.
4. Distinguish direct adoption from independent fixes.
5. Track corrections over equal follow-up windows.
6. Record when users receive the release.

## Sources and scope

Added 2026-12-23 JST. Reviewed the vendor’s patch rates, patch quality, maintainer feedback and updates. Individual reports and fixes were not independently validated.

[Topic index](README.md)
