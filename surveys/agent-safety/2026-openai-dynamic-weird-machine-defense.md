**English** | [日本語](2026-openai-dynamic-weird-machine-defense.ja.md)

# OpenAI’s NGINX experiment and patch prioritization

## Overview

- In its December 15 report, OpenAI says its model-assisted approach reached code execution in all observed trials of one controlled NGINX HTTP/2 comparison where its fixed comparison script stopped. This is OpenAI’s account of CVE-2026-123007 under its test conditions.
- NGINX and F5 list fixes beginning with NGINX Open Source 1.30.7 on stable and 1.31.9 on mainline. Packages with vendor backports and NGINX Plus should be checked against their own advisories.

## Six practical points

- Inventory running NGINX builds, including ingress controllers, containers, and managed gateways.
- Identify exposed HTTP/2 listeners and their responsible teams.
- Use the package or service vendor’s advisory to identify a fixed build for each deployment.
- Prioritize updates by exposure, business impact, and credible evidence of exploitation.
- Verify the deployed image or package after rollout and confirm that requests reach only updated instances.
- Review unusual service failures alongside relevant logs and the existing incident response process.

## What remains unverified

- The public comparison does not disclose a trial count or provide independent replication of the result. It leaves the success rate across other deployments, time and cost, and general applicability to other vulnerabilities open.
- Singapore’s CSA separately reports active exploitation of the CVE. The advisory does not attribute that activity to OpenAI’s method.

## Sources and verification scope

- Checked OpenAI’s reported result and independently cross-checked the fixed releases and defensive implications on December 16, 2026 JST. No exploit was run. [OpenAI report](https://openai.com/index/dynamic-weird-machine-programming/) · [NGINX advisories](https://nginx.org/en/security_advisories.html) · [F5 advisory](https://my.f5.com/manage/s/article/K000163926) · [CSA alert](https://www.csa.gov.sg/alerts-and-advisories/alerts/al-2026-168/)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
