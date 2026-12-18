**English** | [日本語](2026-anthropic-seven-defensive-security-projects.ja.md)

# Anthropic’s seven longer-term projects for cyber defenders

## Overview

Anthropic’s December 18 article extends its earlier short-term defensive guidance. Michael Moore proposes seven investments: observability, current asset inventories, recoverable infrastructure, faster patching, security review with threat models, overlapping incident response, and migration to post-quantum cryptography. The piece offers operational starting points. It does not measure the combined effect of the seven projects. [Article](https://claude.com/resources/articles/seven-security-projects-defenders-start-now)

## Six practical points

1. Test observability by timing the questions responders need answered first. Record whether logs for each source are present, time-synchronized, and attributable to an identity. Give analysis agents scoped read access, treat logs as untrusted input, and record which sources the agent consulted. [Article](https://claude.com/resources/articles/seven-security-projects-defenders-start-now)
2. Maintain an asset inventory and prove you can recover. Sample recent alerts to verify ownership and dependencies, including equipment that is missed by endpoint telemetry. Restore one critical service from an independently controlled backup and record the available recovery path if production identity is down. [Article](https://claude.com/resources/articles/seven-security-projects-defenders-start-now)
3. Use verified production fixes as the end of the patch clock. On December 5, Anthropic reported 60,727 candidates, 5,279 reports to maintainers, and 1,424 upstream patches. The dashboard also reports 5,894 validated out of 6,265 externally reviewed cases, a selected subset. An upstream fix still needs deployment and verification in the affected environment. [Disclosure dashboard](https://red.anthropic.com/2026/cvd/)
4. Measure the quality of security review before making it a merge gate. Start with advisory reviews on prior changes with known findings and a sample of clean changes. Track missed issues and false alerts, update the threat model with changed trust boundaries, and log exceptions and who approved them. [Article](https://claude.com/resources/articles/seven-security-projects-defenders-start-now)
5. Exercise overlapping incidents with human approval for disruptive decisions. Prepare an offline incident plan, a fallback communications channel, and a logged decision process. Rehearse the loss of production identity or incident tools, and measure elapsed time to confirmed containment. [Article](https://claude.com/resources/articles/seven-security-projects-defenders-start-now) · [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
6. Inventory key exchange and signatures before scheduling a PQC migration. Include supplier-managed components, certificate and key ownership, and replacement dependencies. Track inventory coverage and test that old and new implementations interoperate where the migration requires a transition. [Article](https://claude.com/resources/articles/seven-security-projects-defenders-start-now)

## Sources and verification scope

Read the submitted [Japanese-locale page](https://claude.com/ja/resources/articles/seven-security-projects-defenders-start-now), the canonical article, the coordinated disclosure summary and methodology, and NIST’s public incident-response guidance on December 19, 2026 JST. The locale page carried English article text. The patching targets are Anthropic recommendations. Individual vulnerability claims, adopter outcomes and local control performance were not tested.

## Related notes

- [Anthropic’s earlier short-term defensive guidance](2026-anthropic-ai-transition-defensive-operations.md)
- [OpenAI and Anthropic’s cryptography statement](2026-openai-anthropic-cryptography-disclosure-pqc.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
