**English** | [日本語](2026-google-virustotal-wiz-skills-scan.ja.md)

# VirusTotal Skills Scan and Wiz findings for agent skill packages

## Overview

Google Cloud announced VirusTotal Skills Scan for agent skill files and packages. It combines threat intelligence, Gemini-based semantic analysis, and safety classifiers to flag potentially harmful instructions. VirusTotal reports verdicts in its interface and API. Google describes automatic, agentless enrichment of the Wiz Security Graph with those findings.

## Six practical points

1. Track the source, version, and hash of each skill package. Tie the verdict to the artifact you approve and install.
2. Use the Wiz graph to prioritize flagged skills by deployment, external exposure, identity permissions, and access to sensitive data.
3. Define how findings affect deployment. Assign a reviewer for ambiguous results and document the policy used by any deployment gate.
4. Verify the submission route for internal material. VirusTotal documents sharing in its standard service and a separate Private Scanning route. Skills Scan support on the private route remains unconfirmed.
5. Limit the deployed agent's tool permissions and network access. Record important actions to detect unexpected behavior at runtime.
6. Evaluate coverage against your inventory and approved samples. Track missing assets, review time, and errors. The launch gives no measured precision, recall, or coverage by deployment type.

## Sources and verification scope

- [Google Cloud launch](https://cloud.google.com/blog/products/identity-security/securing-the-ai-supply-chain-with-virustotal-and-wiz?hl=en), by Marc Manzano and Aviel Erdis. The supplied page and its metadata displayed December 11, 2026. The indexed English article displayed December 10.
- [VirusTotal standard submissions](https://docs.virustotal.com/docs/how-it-works) and [Private Scanning](https://docs.virustotal.com/docs/private-scanning). Checked public sources on December 12, 2026 JST. Tenant availability, private-route support for Skills Scan, and detection results remain unverified.

Related: [Google Workspace and Cloud controls for enterprise agents](2026-google-cloud-enterprise-agent-controls.md).

[Theme index](README.md)
