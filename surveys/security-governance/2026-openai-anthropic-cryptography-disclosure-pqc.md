**English** | [日本語](2026-openai-anthropic-cryptography-disclosure-pqc.ja.md)

# OpenAI and Anthropic on cryptographic findings and faster PQC migration

## Overview

- OpenAI and Anthropic say their researchers independently found mathematical weaknesses in some cryptography in use while testing unreleased models. They reported the findings to the U.S. government.
- The companies say the findings do not affect NIST’s post-quantum cryptography (PQC) standards and present no immediate threat to the public. The public statement leaves the affected algorithms and methods unspecified.
- Both companies moved their own PQC migration target to the first half of 2027, with critical systems scheduled to finish sooner.

## Six practical points

- Inventory public-key dependencies in communications, certificates, code signing, and firmware.
- Rank systems by service criticality, confidentiality lifetime, and the cost of replacing dependencies.
- Plan key establishment and digital signatures separately against the relevant standards and vendor support.
- Pilot changes on representative clients and record negotiation, interoperability, and rollback results.
- Assign owners and dates for critical systems and confirm the scope of supplier commitments.
- Track the reported findings, agency threat assessments, and tested implementation status as separate evidence.

## Source and review scope

- OpenAI and Anthropic, joint statement, 2026-12-05. Compared both copies and reviewed the U.S. government statements and the NIST project page on 2026-12-06 JST. The findings and migration completion were not independently verified.
- [Joint statement published by OpenAI](https://openai.com/index/joint-statement-recent-advances-cryptography/)
- [Joint statement published by Anthropic](https://www.anthropic.com/news/joint-statement-cryptography)
- [December 2 NSA announcement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- [U.S. ONCD, NSA, and CISA statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/)
- [NIST Post-Quantum Cryptography project](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography)

## Reading the statements

The December 5 disclosure covers findings from unreleased-model testing. The companies also reported restricting access to the findings and strengthening model safeguards. The December 2 industry statement supports a faster transition to NIST standards. The December 2 NSA advisory addresses owners, operators, and vendors of U.S. National Security Systems. Use those scopes when comparing deadlines with the two companies’ plans.

The companies explicitly separate these findings from Anthropic’s public lattice-cryptography papers. The public information is insufficient to identify affected algorithms or estimate practical exploitability. The companies’ timeline is a stated target for their own systems.

## Related notes

- [The December 2 industry statement on post-quantum migration](2026-industry-joint-statement-pqc-migration.md)
- [NSA guidance for U.S. National Security Systems](2026-nsa-nss-cnsa2-immediate-pqc-transition.md)
