**English** | [日本語](2026-nri-legacy-modernization-related-evidence.ja.md)

# Related evidence on NRI’s legacy modernization and a separate production migration

## Overview

- NRI’s earlier publications trace work on semi-automated rewrites, documentation recovery, and AI-assisted development. They show incremental adoption, not a single validated end-to-end migration.
- The April plan presents future efficiency estimates. The October briefing distinguishes adoption of an earlier process from a trial of a more ambitious one.
- A separately published JR Central and TIS project illustrates what evidence for a production migration can look like. Its outcome is not evidence for NRI’s method or an AI productivity benchmark.

## Six practical points

- Label each source by the milestone it actually supports, such as a service launch, a field trial, a cutover, or a measured maintenance outcome.
- Trace recovered requirements back to code, data, or a business owner before using them to judge equivalence.
- Inventory dependencies and legacy data formats before choosing which workloads to translate, redesign, or leave in place.
- Ask for parallel-run coverage and exceptions, the cutover decision, and the post-cutover observation window.
- Read the denominator in IR figures and separate NRI employee hours, total project labor, later maintenance, and operating expenses.
- Use a named case from another vendor to frame acceptance questions, not as an expected savings rate for a new method.

## What each related source adds

| Source | What it reports and what it does not |
| --- | --- |
| [NRI’s modernization consulting launch, November 2024](https://www.nri.com/jp/news/newsrelease/20241114_1.html) | Describes semi-automated Java rewrites and documentation recovery as part of modernization support. Establishes that the approach had a public predecessor, not a completed cutover for the December 2026 method. |
| [NRI’s visibility and impact analysis launch, March 2025](https://www.nri.com/jp/news/newsrelease/20250311_1.html) · [NRI Journal, February 2026](https://www.nri.com/jp/media/journal/20260216.html) | The first covers documentation reconstruction and dependencies. The second says trials started on an actual project in July 2024 and describes use in a finance project at the current-state analysis stage. The customer, baseline hours, and eventual cutover are not disclosed in that account. |
| [April medium-term plan, p. 29](https://ir.nri.com/jp/ir/library/businessplan/main/011111110/teaserItems2/02/linkList/0/link/20260424_mediumtermmanagementplan.pdf#page=29) · [October investor briefing, slide 10](https://ir.nri.com/jp/ir/library/financial/main/00/teaserItems1/01116/linkList/02/link/20261029_financialresultspresentaionwithnote.pdf#page=11) · [October Q&A, pp. 6–7](https://ir.nri.com/jp/ir/library/financial/main/00/teaserItems1/01116/linkList/03/link/20261029_financialresultspresentaionqa.pdf#page=7) | The plan labels development-process maxima as estimates toward FY2030. In October, NRI reported about 25% adoption of STEP3-①, which automates stages from detailed design through unit testing within the existing process. For STEP3-② it reported 30% fewer NRI employee hours in one project trial and targeted production use the next fiscal year. The Q&A notes customer-specific preparation for SI deployments. Neither figure is an outcome of the December rewrite service. |
| [NRI’s review of rehost and rewrite risks, October 2024](https://www.nri.com/jp/knowledge/publication/kinyu_itf_202410/files/000040868.pdf) | Warns that architecture mismatches, downstream interfaces, data migration, and insufficient testing can erase savings. It recommends piloting the structural change and planning where to compare old and new results. This is practitioner guidance, not a test of the new offer. |
| [TIS case study with JR Central and JTIS](https://www.tisi.jp/casestudy/casestudy_167.html) | Reports about 2.5 million COBOL steps converted using TIS’s own tool, three months of parallel operation, and production cutover in November 2023. A customer representative reports about 40% lower operation and maintenance costs alongside a change to shared support. The case still carried over some legacy data structures. Its costs include operating changes and are not comparable to NRI’s estimated maintenance development hours. |

For December 9, 2026, NRI scheduled an explanation of the architecture-led rewrite with a case example. As of the review, only the event program and preview were checked. They do not say whether the case reached production. [Program](https://www.nri.com/jp/news/event/2026_dx_solution.html) · [Session preview](https://atlaxblogs.nri.co.jp/entry/20261116)

## Sources and review scope

- On 2026-12-08 JST, reviewed the HTML launch and journal texts, relevant IR pages and Q&A, the two-page risk article, and the development, results, and customer comments in the TIS case. The table cites the respective primary publications.
- NRI’s materials and TIS’s customer case are participant reports, not independent audits. No underlying project, test, or cost records were examined. The JR Central case is a different project and method.

## Related note

[Critical reading of NRI’s December 8 rewrite announcement](2026-nri-architecture-led-java-rewrite.md) separates its line-count comparison, maintenance-effort estimate, and unverified production outcomes.
