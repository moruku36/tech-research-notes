**English** | [日本語](2026-anno-govbot-ai-procurement.ja.md)

# Govbot: what a chatbot prototype shows about public procurement

## Overview

- **The existing service.** Govbot is Japan’s public chatbot for questions about national and local administrative services. Takahiro Anno describes the service as selecting from prepared FAQs. He reports that his review identified errors in 140 FAQ entries by 2026-12-07, including outdated guidance. The article does not provide a sampling method or denominator for estimating the service-wide error rate. [Anno’s article](https://note.com/takahiroanno/n/nd1bc71d772b9) · [Govbot](https://www.govbot.go.jp/)
- **The prototype.** Anno reports 3,760 questions over about 75 minutes during a livestream, at about ¥10,000 in AI usage fees. The public prototype README describes searchable government and municipal domains and answers with source links. This is evidence of a working prototype as reported by its creators. Query volume and API spend do not measure answer accuracy, sustained reliability, or a public service’s total operating cost. [Anno’s article](https://note.com/takahiroanno/n/nd1bc71d772b9) · [Prototype repository](https://github.com/team-mirai/mirai-gbot)
- **Procurement status.** The Digital Agency published a request for comments on draft operations and maintenance procurement for FY2027–2030. In the 2026-12-08 committee exchange, the agency described a separate procurement and handover if a feature change became necessary. The minister said the government would examine answers generated from web information. The public material reviewed establishes the scope of the consultation and the direction of further study. [Digital Agency notice](https://www.digital.go.jp/news?category=151&page=4) · [House of Councillors session](https://www.webtv.sangiin.go.jp/webtv/detail.php?sid=9369) · [Team Mirai transcript](https://chosokuho.team-mir.ai/222/meetings/san-9369/)

## Six practical points

- Evaluate the FAQ system and a generative candidate on the same representative questions and dated source material.
- Track wrong answers, missing coverage, stale guidance, and helpful referrals separately.
- Verify that linked official sources support each answer and cover the relevant jurisdiction and date.
- Route uncertain or consequential queries to an official source or staffed contact.
- Compare the whole cost of operating each option, including content maintenance, evaluation, accessibility, and support.
- Define acceptance tests and handover obligations for feature changes when operations are procured separately.

## Limits of the evidence

The Ministry of Internal Affairs and Communications cited about 80% correct answers in a prior generative AI evaluation. The exchange did not give the question set, sample size, or scoring rubric. The ministry also said it had no quantified figure for FAQ maintenance effort. Production accuracy, cost per resolved inquiry, and timing of a move to generated answers remain unverified. [Team Mirai transcript](https://chosokuho.team-mir.ai/222/meetings/san-9369/) · [Digital Agency procurement and use guidelines, DS-920](https://www.digital.go.jp/resources/standard_guidelines#ds920)

## Sources and verification scope

- Takahiro Anno, [article on Govbot and software procurement](https://note.com/takahiroanno/n/nd1bc71d772b9), published 2026-12-12 JST. Read the Japanese article and checked the [public prototype README](https://github.com/team-mirai/mirai-gbot) and [official Govbot landing page](https://www.govbot.go.jp/). The individual FAQ findings and reported usage charges were not independently audited.
- Checked the [Digital Agency’s 2026-11-12 notice listing](https://www.digital.go.jp/news?category=151&page=4), the [official 2026-12-08 meeting page](https://www.webtv.sangiin.go.jp/webtv/detail.php?sid=9369), and Team Mirai’s [transcript of the relevant exchange](https://chosokuho.team-mir.ai/222/meetings/san-9369/). The National Diet Library search returned no official minutes for that meeting on 2026-12-14 JST. The spoken exchanges are attributed to the party transcript. The full tender specifications and any subsequent award were not verified.

## Related notes

- [Three pillars of agent oversight](2026-three-pillar-agent-oversight.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
