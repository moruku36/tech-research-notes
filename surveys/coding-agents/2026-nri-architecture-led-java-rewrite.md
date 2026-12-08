**English** | [日本語](2026-nri-architecture-led-java-rewrite.ja.md)

# NRI’s architecture-led Java rewrite and the evidence behind its claims

## Overview

- On December 8, 2026, Nomura Research Institute (NRI) announced an AI-assisted modernization service that keeps business behavior while redesigning legacy program and data structures for Java. The target avoids legacy-specific structures and conversion-tool runtimes, using standard Java constructs and common open-source libraries.
- NRI reports that rewritten code can be 30% to about 70% shorter than the original by line count. Its claim of up to 60% less maintenance development effort is a separate estimate that assumes application of NRI’s AI development model after the rewrite.
- The design is concrete and builds on earlier work. The public materials checked did not establish a customer production cutover using this exact method or a measured post-cutover saving of 60%.

## Six practical points

- Ask for a comparable cutover reference and distinguish a rewritten module, an integration pilot, and a workload running in production.
- Reconcile outputs from the old and new systems on the same representative data. Cover rounding, exception paths, balances, and reports.
- Benchmark critical batch windows and verify data migration, restart behavior, and rollback before giving the new system authority.
- For the line-count claim, fix the functional scope and counting rules, and disclose what moved into SQL, shared libraries, configuration, or generated code.
- Compare AI-assisted work with a non-AI baseline on the same target architecture, with review and rework included, to isolate the tool’s contribution.
- Measure comparable maintenance changes after cutover at the same quality bar. Keep those person-hours separate from one-time migration and total operating costs.

## What the announcement supports

| Claim | Evidence and limit |
| --- | --- |
| A commercially offered architecture-led rewrite | The announcement gives concrete examples such as redesigning IMS hierarchy and fixed-length records for relational and standard Java structures. Figures 1 and 2 distinguish the approach from direct conversion and show its scope across design, implementation, review, testing, and data migration. They are method diagrams, not outcomes. |
| 30% to about 70% fewer source lines than before the rewrite | Footnote 10 describes an NRI comparison of the original, an estimate for direct conversion, and a rewrite. Sample size, system scope, counting rules, and behavioral parity evidence are not disclosed. The comparison does not isolate generative AI from the redesign, nor does line count directly measure maintainability. |
| Up to 60% less maintenance development effort | The footnote describes a combined estimate for post-rewrite development effort with NRI’s AI development model. It does not disclose the calculation or report realized savings across customer migrations. It is not a claim about migration effort or the customer’s full cost of ownership. |

The useful bet is that redesign can remove structural constraints that direct translation preserves. The open question is whether equivalent behavior and operational reliability can be demonstrated at customer scale, then maintained with less work. Fewer lines alone answer neither question.

## Sources and review scope

- Reviewed the December 8 release in full, including both figures and footnote 10, on 2026-12-08 JST. Checked the relevant development-model sections of NRI’s April plan and October briefing. Those sections provide context, not the calculation behind the 60% estimate.
- No source code, logs, migration results, or labor records were available in the reviewed materials for independent verification. The absence of public results does not show that no such project exists.
- [NRI’s December 8 announcement](https://www.nri.com/jp/news/newsrelease/20261208_1.html) · [April medium-term plan, p. 29](https://ir.nri.com/jp/ir/library/businessplan/main/011111110/teaserItems2/02/linkList/0/link/20260424_mediumtermmanagementplan.pdf#page=29) · [October investor briefing, slide 10](https://ir.nri.com/jp/ir/library/financial/main/00/teaserItems1/01116/linkList/02/link/20261029_financialresultspresentaionwithnote.pdf#page=11)

## Related note

[Related evidence and a separate production migration](2026-nri-legacy-modernization-related-evidence.md) covers the earlier service announcements, the IR evidence and its limits, and what a distinct JR Central cutover disclosed.
