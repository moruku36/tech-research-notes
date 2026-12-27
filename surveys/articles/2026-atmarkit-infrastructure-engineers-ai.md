**English** | [日本語](2026-atmarkit-infrastructure-engineers-ai.ja.md)

# Infrastructure engineering with AI from design review to incident response

## Overview

[＠IT’s roundup](https://atmarkit.itmedia.co.jp/ait/articles/2612/27/news004.html) revisits four articles on design, provisioning, governance and operations. Two decisions stand out. What requirements should engineers establish before requesting a design review? Who can investigate if the monitoring path itself fails?

### Why two routers became spares

In [Cisco’s DevNet Sandbox account](https://blogs.cisco.com/cisco-devnet/ai-network-design-devnet-sandbox-part-1), VLANs had to span leaf switches. The site needed no external BGP exchange and the switches could route between VLANs. After reviewing the design with Claude, the engineer chose a two-tier vPC topology and reserved two routers for spares or future WAN use. Check which functions other sites need before reusing that design.

### What the survey measured

[Page two](https://atmarkit.itmedia.co.jp/ait/articles/2612/27/news004_2.html) discusses a [Spacelift survey, page 8](https://learn.spacelift.io/hubfs/resources/2026%20State%20of%20Infrastructure%20Automation%20-%20The%20AI%20Readiness%20Gap.pdf#page=8). Asked about applying AI-generated HCL to production, 33% of teams said they would proceed without review and 43% with minimal review. The full survey had 406 respondents. These answers cannot establish the fraction of production changes actually deployed without review.

[Microsoft proposes](https://devblogs.microsoft.com/all-things-azure/platform-engineering-for-the-agentic-ai-era/) supplying approved patterns during generation, checking the plan before merge and using cloud policies to deny or audit deployments at runtime.

### When monitoring fails

In [an incident spanning a network of over 500 sites](https://atmarkit.itmedia.co.jp/ait/articles/2607/27/news009.html), congestion from a loop prevented diagnostic traffic from getting through. The carrier examined traffic within its network to identify the site responsible. A response plan should specify when to switch to this independent source of evidence.

## Six practical steps

1. Document required traffic flows and the role of each device.
2. Check AI suggestions against hardware specifications.
3. Supply approved examples and design decisions during generation.
4. Define plan checks and changes requiring human approval.
5. Record policy denials and audit results with each deployment.
6. Rehearse carrier escalation with the management network unavailable.

## Sources and scope

Added 2026-12-27 JST. Reviewed both pages of the roundup, Cisco and Microsoft posts, pages 8 and 15 of the Spacelift report and the operator’s account. I did not inspect deployment or incident logs.

[Topic index](README.md)
