**English** | [日本語](2026-google-cloud-ciso-security-lessons.ja.md)

# Three lessons from Google Cloud’s 2026 CISO review

## Overview

[Google Cloud CISO Chris Betz’s December 22, 2026 review](https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-3-cloud-security-lessons-from-2026) sets out three priorities as attacks become more automated.

- **Maintain basic controls.** Reduce unnecessary public exposure, use phishing-resistant authentication for people and limit permissions and credential lifetimes for services and agents. Protect logs and backups and rehearse containment and recovery.
- **Address accumulated debt.** Review previously issued keys and excessive privileges. Prioritize widely shared dependencies and unsupported runtimes. Inventory algorithms, keys and certificates for migration planning.
- **Shorten response times.** Automate event correlation and initial triage. Keep people responsible for defining acceptable risk and containment rules. Release changes in small batches with rollback available.

### Interpreting the evidence

[Cloud Threat Horizons H1 2026, pages 9–10](https://services.google.com/fh/files/misc/cloud_threat_horizons_report_h12026.pdf#page=9) attributes initial access to identity issues in 83% of incidents involving major cloud and SaaS environments handled by Mandiant Incident Response and Threat Defense in **H2 2025**. This sample cannot establish a cloud-wide rate for calendar 2026.

[Google Cloud’s Organization Policy overview](https://docs.cloud.google.com/organization-policy/overview) says new policies generally apply prospectively and the constraint list flags exceptions. Track the date a key creation restriction took effect separately from the date existing keys were reviewed and unnecessary ones revoked.

## Six practical takeaways

1. Assign an owner and purpose to each public service and remove unnecessary exposure.
2. Review standing privileges and credential lifetimes for human, service and agent identities.
3. Check each constraint’s scope and verify dependencies and last use before retiring old keys.
4. Record support deadlines and prioritize upgrades by the business impact of an outage.
5. Separate reversible automated actions from those requiring approval and rehearse recovery.
6. Measure detection to containment separately from remediation to verification.

## Sources and scope

Added December 22, 2026 JST. Checked the three recommendations, report period and initial access categories, and policy exceptions. We did not independently verify underlying incident records or measure time saved through automation. See also [AWS Patchy approvals and post-patch verification](2026-aws-patchy-agentcore-systems-manager.md).

[Topic index](README.md)
