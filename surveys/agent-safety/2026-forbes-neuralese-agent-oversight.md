**English** | [日本語](2026-forbes-neuralese-agent-oversight.ja.md)

# Forbes JAPAN on neuralese and Microsoft’s AI oversight proposals

## Overview

- **The article.** Lance Eliot discusses the risk of AI agents exchanging messages that humans cannot interpret. The Japanese edition’s editor points to Interlat, a researcher-designed experiment in latent communication. Eliot’s scenarios about agents spontaneously inventing a language and using it for misconduct are hypothetical. [Forbes JAPAN](https://forbesjapan.com/articles/detail/109618)
- **The policy proposal.** Brad Smith asks the US Congress to pass bipartisan AI safety legislation in the first half of 2027. Microsoft’s white paper proposes safeguards for advanced autonomous AI research and calls for independently observable evidence of behavior. Its September draft code of conduct describes intended behavior for Microsoft AI’s own MAI models. [Microsoft blog](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/) · [White paper, p. 21](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/AI-Safety-Cant-Wait.pdf#page=21) · [MAI draft](https://microsoft.ai/code-of-conduct/)
- **The evidence.** Interlat demonstrates that models can exchange useful numerical representations through an interface built by the researchers. Its roughly 24× result is a comparison of message-generation latency in ALFWorld. These experiments leave open how often unauthorized coordination occurs in deployed systems and what harm it causes. [Interlat, §5.2 and Table 3](https://aclanthology.org/2026.acl-long.1248.pdf#page=7)

## Six practical points

- Inventory the channels available to your agents and document which roles may communicate.
- Give each agent its own identity and limit tool and data access to its assigned task.
- Enforce approval for consequential actions in infrastructure outside the model.
- Record requests, authorization decisions, tool actions, and outcomes in an independently verifiable audit trail.
- Test whether an operator can pause an agent or revoke its access even when its reasoning is unavailable.
- Evaluate audit coverage separately from the speed or readability of messages.

## What remains open

Microsoft makes a concrete request for legislation and specifies how safeguards could work. The cited MAI code was still labeled a draft on the reading date, and its existence gives no measure of model compliance. The white paper itself explains why readable reasoning is insufficient evidence of actual behavior. The frequency, intent, and impact of spontaneous opaque coordination in production remain unverified. [White paper, p. 21](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/AI-Safety-Cant-Wait.pdf#page=21) · [White paper, p. 34](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/AI-Safety-Cant-Wait.pdf#page=34) · [MAI draft](https://microsoft.ai/code-of-conduct/)

## Sources and verification scope

- Lance Eliot, [Forbes JAPAN article](https://forbesjapan.com/articles/detail/109618), published 2026-12-14 JST. Read all five pages of the Japanese edition and its editorial note.
- Brad Smith, [*AI safety can’t wait*](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/), Microsoft, 2026-12-08. Checked the policy request and the operational safeguards in the blog, [white paper p. 21](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/AI-Safety-Cant-Wait.pdf#page=21) and [p. 34](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/AI-Safety-Cant-Wait.pdf#page=34), and the [2026-09-14 MAI draft](https://microsoft.ai/code-of-conduct/).
- Du et al., [ACL 2026 proceedings](https://aclanthology.org/2026.acl-long.1248/). Checked the abstract, §5.2, Table 3, and limitations. Sources checked on 2026-12-14 JST. The experiments and model compliance were not independently tested.

## Related notes

- [Interlat and the scope of its message-generation speedup](../llm-infrastructure/2026-interlat-latent-agent-communication.md)
- [Three pillars of agent oversight](../security-governance/2026-three-pillar-agent-oversight.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
