**English** | [日本語](2026-github-may-security-incident.ja.md)

# GitHub’s May 2026 incident: what was exposed and what changed

## Overview

- GitHub says a compromised auto-update of the Nx Console VS Code extension (18.95.0) exposed a GitHub CLI OAuth token on an employee device on May 18. Its December 10 update raised the estimate of copied GitHub-owned internal repositories from roughly 3,800 to roughly 4,300 and reported unauthorized Actions runs in 11 internal repositories. GitHub considers the incident contained as of May 23. [December update](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#summary) · [May disclosure](https://blog.github.com/security/investigating-unauthorized-access-to-githubs-internal-repositories/) · [Nx advisory](https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w)
- GitHub reports finding no evidence of access to customer-hosted enterprises, organizations, repositories, or their data. A third-party review of the copied internal repositories found some customer-provided account setup, support, administration, and configuration information, in some cases including names or business contact details. GitHub notified affected enterprise customers on December 10. The report provides neither a customer count nor account-level findings. [Customer impact](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#impact-to-customers)
- One copied repository contained the private key for signing GitHub Enterprise Server (GHES) update packages. GitHub rotated the signing key out of band and says binaries it hosted were valid. GHES administrators were directed to replace the verification public key in their instances before installing releases signed with the new key. GitHub directs notified customers to their notices and says most other customers need no action. Anyone who installed Nx Console 18.95.0 should follow Nx’s incident guidance and rotate credentials that were reachable from the device. [Actions for customers](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#what-you-should-do) · [GHES key rotation](https://blog.github.com/security/investigating-unauthorized-access-to-githubs-internal-repositories/) · [Nx remediation](https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w)

## Six practical points

- Inventory editor extensions across managed developer devices by extension ID and installed version.
- Review extension auto-update settings alongside the allowlist, and verify the effective policy on managed endpoints.
- Give developer and automation identities only the repository and secret access their work requires.
- Keep audit evidence outside deletable workflow output and use it to identify which credentials were exposed.
- Rehearse revocation and rotation for both everyday credentials and release-signing keys, including how verifiers receive new public keys.
- Check internal repositories for customer-provided data in support excerpts, configuration, and diagnostic material.

## Sources and verification scope

- Checked on 2026-12-13 JST. Read Alexis Wales’s [December 10 incident update](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/) and compared it with the [May 20 disclosure and May 26 signing-key guidance](https://blog.github.com/security/investigating-unauthorized-access-to-githubs-internal-repositories/), the [Nx maintainer advisory](https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w), and Microsoft’s [extension allowlist](https://code.visualstudio.com/docs/enterprise/extensions#_configure-allowed-extensions) and [update policy](https://code.visualstudio.com/docs/enterprise/updates) documentation. The incident scope, containment date, and customer notification are GitHub’s reported findings. The underlying audit logs and third-party review were unavailable for independent inspection.

## What the report supports

GitHub says its audit records let it identify the credentials passed to affected workflow runs after their output logs had been deleted. It treated credentials exposed to those runs or present in copied repositories as compromised and rotated them by privilege. GitHub reports enforcing VS Code extension allowlist and update controls and says it has pinned third-party Actions to full commit SHAs in about 1,950 internal repositories. Automatic token revocation on anomalous activity and changes to preserve forensic records after run deletion were still described as work in progress. Microsoft documents allowlisting by extension version and managing updates as separate controls. An allowlist by itself does not limit the runtime permissions of an approved extension. [GitHub response and planned changes](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#how-we-responded) · [VS Code extension policy](https://code.visualstudio.com/docs/enterprise/extensions#_configure-allowed-extensions) · [VS Code update policy](https://code.visualstudio.com/docs/enterprise/updates)

## Related note

[Google Cloud account takeover defenses](2026-google-cloud-account-takeover-hardening.md) covers complementary identity, credential, and recovery controls in a different platform.
