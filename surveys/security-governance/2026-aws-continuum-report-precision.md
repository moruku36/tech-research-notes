**English** | [日本語](2026-aws-continuum-report-precision.ja.md)

# How AWS assessed the precision of Continuum reports

## Overview

In its [December 22 article](https://aws.amazon.com/jp/blogs/security/inside-the-new-architecture-behind-aws-continuum-for-penetration-testing/), AWS describes security engineers reviewing reports on internal applications. Where source code was provided, the proportion of reports they confirmed as actual issues rose from 70% at launch to 90%. This precision figure leaves the fraction of all existing issues identified unknown.

### Checking behavior against intent

AWS says the remaining reports described real behavior that was intended or already permitted for the user’s role. Product owners need a record of intended behavior to resolve such cases. A separate evaluation covered 122 known issues across 22 open-source applications. Those 122 issues do not supply the denominator for the 90% precision figure.

## Six practical steps

1. Record the product version.
2. Cite the expected behavior.
3. Check permissions assigned to each role.
4. Refer ambiguous requirements to the product owner.
5. Count confirmed, intended and pending cases separately.
6. State the population and denominator for every rate.

## Sources and scope

Added 2026-12-23 JST. Reviewed internal evaluation and precision reporting in the English AWS article. Individual decisions, external validity and review effort remain unverified.

[Topic index](README.md)
