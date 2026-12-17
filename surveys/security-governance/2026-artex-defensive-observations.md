**English** | [日本語](2026-artex-defensive-observations.ja.md)

# ARTEX in reported incidents and what defenders can verify

## Overview

ARTEX is a framework that uses external language models to automate parts of penetration testing. CERT-EU and Mandiant report observing its use in real intrusions. Their reports establish observed use in specific campaigns. The Drive manual’s cover identifies a December 2026 document release. It does not establish the software version involved in any incident. [CERT-EU advisory](https://www.cert.europa.eu/blog/from-penetration-testing-to-cyber-threat-beware-of-artex) · [GTIG and Mandiant report](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks?hl=en)

## Six practical points

1. Keep an inventory of internet-facing partner portals, employee app backends and legacy services. Assign an owner and a patch deadline to each exposed asset. Isolate administrative interfaces on trusted access paths. [CERT-EU advisory](https://www.cert.europa.eu/blog/from-penetration-testing-to-cyber-threat-beware-of-artex)
2. Review third-party application permissions and service-principal activity, including credential additions and changes to grants. In the ConnectWise case, Microsoft counted attempted sign-ins across more than 2,250 tenants. Keep attempted access and confirmed compromise as separate fields in an incident report. [Microsoft’s October investigation](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/) · [FBI December alert](https://www.ic3.gov/PSA/2026/PSA261205)
3. Correlate sign-in, API, data-access and network logs. Set baselines per identity and workload so unusual access volume and unfamiliar egress destinations can be reviewed together. [Mandiant defense guidance](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks?hl=en)
4. Validate historical indicators against current telemetry before blocking. The FBI notes that cloud IP addresses can be reassigned. Record which activity, time window and other evidence support each response decision. [FBI December alert](https://www.ic3.gov/PSA/2026/PSA261205)
5. Rehearse credential revocation and workload isolation. Use short-lived, task-scoped credentials where possible. Preserve identity and application evidence while containing urgent activity. [FBI December alert](https://www.ic3.gov/PSA/2026/PSA261205)
6. Verify that agent boundaries are enforced by the runtime and network. CERT-EU describes scope controls in the ARTEX versions it assessed as depending on rules and model behavior. Verify that your own agent workloads lack access to restricted destinations and resources using a benign policy check. [CERT-EU advisory](https://www.cert.europa.eu/blog/from-penetration-testing-to-cyber-threat-beware-of-artex)

## Sources and verification scope

- On December 17, 2026 JST, checked the cover of the supplied 77-page ARTEX manual, labeled version 2.2 and December 2026. The public incident and defense material was reviewed separately from the manual’s cover.
- Cross-checked [the FBI’s November 13 alert](https://www.ic3.gov/CSA/2026/261113.pdf) and [December 5 update](https://www.ic3.gov/PSA/2026/PSA261205) with the CERT-EU, Microsoft and Mandiant accounts above. The November alert cites some of the same investigations, so count it as a synthesis when assessing corroboration for each incident.
- The public sources leave the supplied manual’s correspondence to particular forks, typical success rates and the amount of human intervention unverified. No ARTEX instance was run or campaign reproduced.

Related notes cover [cloud account takeover defenses](2026-google-cloud-account-takeover-hardening.md) and [security architecture and controls for AI agents](2026-microsoft-mcra-december.md).

[Theme index](README.md)
