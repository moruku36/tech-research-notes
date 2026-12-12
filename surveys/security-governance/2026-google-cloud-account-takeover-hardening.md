**English** | [日本語](2026-google-cloud-account-takeover-hardening.ja.md)

# Google Cloud account takeover defenses and where the controls apply

## Overview

Google Cloud CISO Chris Betz organizes defenses against account takeover around third-party credentials, overprivileged keys, development environments, and access to secrets. The article includes cost containment, investigation, and recovery alongside preventive configuration.

## Six practical points

1. Replace static third-party credentials with narrowly scoped workload federation where supported. Check the provider and repository or workload conditions and revalidate access after migration.
2. Inventory existing service account keys and give each an owner. Key creation and lifetime constraints apply to new keys, so plan retirement or rotation of legacy keys and check dependent workloads.
3. Reduce standing permissions on default service accounts, CI, and agents. Use dedicated identities, short-lived credentials, and explicit approval for IAM, billing, and destructive operations.
4. Test phishing-resistant authentication and recovery at the upstream identity provider. Review browser and CLI sessions separately. Google says browser device binding does not cover gcloud refresh tokens or local Application Default Credentials files.
5. Test billing controls at the required scope. A spend-cap budget pauses new usage for an eligible service in its configured project after the gross estimated threshold is crossed. In-flight requests and ongoing fixed costs can still accrue.
6. Protect evidence and recovery. Include billing, identity, and high-value Data Access logs in segregated storage. Verify log access for incident responders and rehearse restoration.

## Evidence and applicability

The H1 2026 Cloud Threat Horizons report attributes initial access to identity issues in 83% of the H2 2025 incidents it analyzed across major cloud and SaaS environments. Separately, weak or absent credentials as an initial access vector in its Google Cloud series fell from 47.1% in H1 2025 to 27.2% in H2 2025. The figures have different populations. The time comparison does not isolate the effect of a specific control.

## Sources and verification scope

- [Google Cloud article](https://cloud.google.com/blog/products/identity-security/practical-steps-to-harden-your-cloud-against-machine-speed-account-takeover?hl=en), Chris Betz. The supplied page and its metadata displayed December 12, 2026. The indexed article displayed December 11.
- [Threat Horizons report](https://cloud.google.com/security/report/resources/cloud-threat-horizons-report-h1-2026), [IAM organization-policy reference](https://docs.cloud.google.com/organization-policy/restrict-service-accounts), and [spend cap documentation](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps). Checked on December 13, 2026 JST. Tenant configuration, actual spend enforcement, and incident outcomes remain unverified.

Related: [Anthropic's defensive operations guidance](2026-anthropic-ai-transition-defensive-operations.md).

[Theme index](README.md)
