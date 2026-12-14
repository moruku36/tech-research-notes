**English** | [日本語](2026-microsoft-mcra-december.ja.md)

# Microsoft’s December MCRA update for AI and agent security

## Overview

- **What changed.** The December 2026 Microsoft Cybersecurity Reference Architectures update adds a ten-priority Security Rapid Modernization Plan and a human-agent operating model. It expands existing Zero Trust diagrams to cover AI resources, agent identities and their access paths. Microsoft says Agent 365 first appeared in MCRA in June and its coverage expands in December. [Microsoft Community Hub](https://techcommunity.microsoft.com/blog/microsoft-security-blog/microsoft-cybersecurity-reference-architectures-mcra/4581591) · [Microsoft Learn release summary](https://learn.microsoft.com/en-us/security/cybersecurity-reference-architecture/mcra)
- **Operations and product mappings.** The updated security operations design includes AI assets in the SOC and connects Defender, Sentinel, its data lake, and Fabric in an Integrated Security Operations Center design. The release adds Microsoft Perception and updates the role and technology mappings. The reference diagrams support target-state planning, with product mappings illustrating how Microsoft implements selected capabilities. [Microsoft Learn release summary](https://learn.microsoft.com/en-us/security/cybersecurity-reference-architecture/mcra)

## Six practical points

- Start with a security outcome and identify the capability and team accountable for it.
- Inventory agent identities, owners, data access and tool authorization paths.
- Define which actions require human judgment and who can stop or reverse an action.
- Map required controls to the deployed platforms and confirm licensing and availability.
- Test whether responders can trace an agent action from identity and authorization to outcome.
- Prioritize a small set of gaps and verify the controls against the organization’s own evidence.

## What remains unverified

MCRA is a reference for planning and discussing controls. The announcement and change summary do not publish a comparative evaluation of deployment effectiveness. Whether the design provides sufficient coverage for an organization depends on the actual integrations, permissions, and incident response process. [Microsoft Security Adoption Framework](https://learn.microsoft.com/security/adoption/adoption)

## Sources and verification scope

- Mark Simos, [December MCRA update](https://techcommunity.microsoft.com/blog/microsoft-security-blog/microsoft-cybersecurity-reference-architectures-mcra/4581591), 2026-12-14. Read the announcement and compared its highlights with the [Microsoft Learn change summary](https://learn.microsoft.com/en-us/security/cybersecurity-reference-architecture/mcra) and [SAF AI security guidance](https://learn.microsoft.com/en-us/security/saf/foundations/ai-security-governance) on 2026-12-15 JST. The full slide deck and product integrations were outside the review scope.

## Related note

- [Three pillars of agent oversight](2026-three-pillar-agent-oversight.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
