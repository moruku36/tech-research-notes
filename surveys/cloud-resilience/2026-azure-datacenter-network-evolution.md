**English** | [日本語](2026-azure-datacenter-network-evolution.ja.md)

# Azure datacenter networking and failure boundaries

## Overview

- Junya Yamaguchi’s personal explainer uses Azure to trace how cloud networking evolved, from customer ingress and the WAN to rack, host, and storage networks.
- The cited sources show different changes at different layers. OneWAN consolidated backbone traffic, Dual-ToR added rack-level redundancy, and host and switch offloads shifted different kinds of packet processing.
- These are published designs and deployment reports, not a current inventory of every Azure region or a guarantee of application availability.

## Six practical points

- Draw the customer connection, backbone, zone, rack, host, and storage paths separately when investigating performance or failure.
- Check zone support for the exact region, service, and SKU. Verify how the application handles traffic, replication, and failover during a zone outage.
- Distinguish redundant paths from independent fault domains. Test how much capacity and which dependencies remain after a path is lost.
- Separate new connections per second and first-packet latency from steady-state throughput when evaluating host offload.
- For RoCEv2 deployments, monitor congestion and pause behavior as well as latency and throughput.
- Treat a paper’s fleet and measurements as scoped evidence. Check the service documentation and measure your own workload before assuming the same behavior.

## What the primary sources support

| Layer | What was checked |
| --- | --- |
| Ingress, WAN, and zones | ExpressRoute is a private connectivity option. The OneWAN paper describes unifying Internet-facing CORE and inter-datacenter SWAN under software-defined control. Microsoft Learn lists three availability zones in each of Japan East and Japan West, but regional support does not tell you how many zones an individual service or deployment uses. |
| Rack connectivity and load balancing | Microsoft’s Dual-ToR account shows how a smart cable can provide redundant top-of-rack paths without adding server NICs. Ananta is a separate design for scale-out L4 load balancing, including a distributed data plane and direct server return. |
| Host networking | VFP evaluates VM networking policy. AccelNet accelerates traffic on established flows by using cached policy results. The ROE paper shows how FPGA-based policy evaluation handles most exception packets, including new connections, while VFP still handles rare exceptions. ROE complements the established-flow path rather than replacing it. |
| Switch offload and storage | The SONiC DASH SmartSwitch paper combines an NPU and DPUs in one T1 switch for stateful network services. Separately, Microsoft’s RoCEv2 reports describe DCQCN congestion control and the need to detect and manage priority-flow-control failures. |

## Sources and review scope

- Checked the Zenn article, chapter list, and video metadata on 2026-12-07 JST. The article was published on 2026-12-05 and expresses the author’s own views. Caption text and the video’s narration and visuals were not verified.
- Used the relevant Microsoft Learn sections, the publication summaries and selected primary text, including the ROE paper’s introduction and Figure 1 description. This note did not verify Azure’s current site-by-site rollout, exact traffic paths, or performance in a live deployment.
- [Zenn article](https://zenn.dev/openjny/articles/157831dd3e5733) · [Companion video](https://www.youtube.com/watch?v=tk2e0NxDriU)
- [Global network](https://learn.microsoft.com/ja-jp/azure/networking/microsoft-global-network) · [ExpressRoute](https://learn.microsoft.com/ja-jp/azure/expressroute/expressroute-introduction) · [Availability zones](https://learn.microsoft.com/ja-jp/azure/reliability/availability-zones-overview) · [OneWAN, NSDI 2023](https://www.usenix.org/conference/nsdi23/presentation/krishnaswamy)
- [Dual-ToR](https://azure.microsoft.com/en-us/blog/sonic-opens-more-opportunities-for-network-innovation/) · [Ananta, SIGCOMM 2013](https://conferences.sigcomm.org/sigcomm/2013/papers/sigcomm/p207.pdf) · [VFP, NSDI 2017](https://www.microsoft.com/en-us/research/publication/vfp-virtual-switch-platform-host-sdn-public-cloud/) · [AccelNet, NSDI 2018](https://www.microsoft.com/en-us/research/publication/azure-accelerated-networking-smartnics-public-cloud/)
- [ROE, SIGCOMM 2026](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/07/Rules_Offload_Engine_SIGCOMM_2026.pdf) · [SONiC DASH SmartSwitch, NSDI 2026](https://www.usenix.org/conference/nsdi26/presentation/wu-shaofeng) · [DCQCN](https://www.microsoft.com/en-us/research/publication/congestion-control-for-large-scale-rdma-deployments/) · [RoCEv2 deployment experience](https://www.microsoft.com/en-us/research/publication/rdma-commodity-ethernet-scale/)

## Related note

[Practicing failover during ordinary deployments](2026-cane-failover-in-regular-operations.md)
