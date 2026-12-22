**English** | [日本語](2026-owasp-aivss-v1.ja.md)

# Reporting vulnerability severity for AI agents with OWASP AIVSS v1.0

## Overview

[OWASP released AIVSS v1.0 on December 22, 2026](https://aivss.owasp.org/). The [OWASP Agentic Top 10](2025-owasp-agentic-top10.md) classifies risks. AIVSS assigns severity to a finding along one coherent path toward a single goal. Its scope does not extend to rating the overall safety of an agent.

### What to report alongside CVSS

[Figure 1 and section 3](https://aivss.owasp.org/assets/OWASP-AIVSS-v1.0.pdf?v=20261221f#page=17) specify four outputs. Retain the official CVSS v4.0 score and publish the Effect Class, informational ordinal U and final AIVSS value alongside it. Version 1.0 replaces the arithmetic approach of v0.8 with ordered rules and lookups.

- Language-mediated control (LC), context persistence (CP), agentic control propagation (AP) and reward hacking (RH) determine the first matching class in order A2 (substantial), A1 (present), AX (insufficient evidence), A0 (absent).
- Extension binding surface (ES) enters [Table 11 for U](https://aivss.owasp.org/assets/OWASP-AIVSS-v1.0.pdf?v=20261221f#page=38). Changing ES alone leaves the class and final score unchanged. U ranks categories on a 0–10 scale. Never add it to CVSS or prioritize solely by U.
- For A1 and A2, use the higher of the original score and the [Table 12 baseline](https://aivss.owasp.org/assets/OWASP-AIVSS-v1.0.pdf?v=20261221f#page=40) for that CVSS band and class. At CVSS 8.9, the A1 cell is 8.7, so AIVSS stays at 8.9. With A2 it reaches 9.5. CVSS remains 8.9 in both cases. These cells express policy choices and do not measure incident probabilities.

### Evidence and release decisions

[Section 6.9](https://aivss.owasp.org/assets/OWASP-AIVSS-v1.0.pdf?v=20261221f#page=42) assigns X to unknown metrics. A class is provisional when its lower and upper bounds differ. Incomplete evidence can still yield a firm class. For a provisional class, triage using the maximum and never approve release on the minimum alone.

[Section 9.2](https://aivss.owasp.org/assets/OWASP-AIVSS-v1.0.pdf?v=20261221f#page=55) calls for human review before release when maximum AIVSS reaches 9.0 or when the maximum class is A2 and CVSS is High or Critical. It discourages automatically revoking credentials or deleting data on the score alone.

## Six practical steps

1. Record the assessed configuration and path.
2. Store CVSS and AIVSS vectors separately.
3. Document evidence for each metric and avoid double counting.
4. Track unknowns, ranges and reassessment deadlines.
5. Have a human confirm model-assigned values before publication.
6. Separate release holds from approval of production changes.

## Sources and scope

Added 2026-12-23 JST. Checked [the specification](https://aivss.owasp.org/assets/OWASP-AIVSS-v1.0.pdf?v=20261221f), especially Figure 1, sections 6.5–6.9, Tables 11–12 and sections 9.1–9.2, against the OWASP site. The 8.9 example illustrates the baseline lookup. We did not test the reference calculator or validate real-world accuracy.

[Topic index](README.md)
