**English** | [日本語](2026-qiita-pqc-web-migration.md)

# Post-quantum migration for web developers and certificate deadlines

## Overview

[The Qiita article by MURAMASA2470](https://qiita.com/MURAMASA2470/items/d4bf577cf20674fa222f) proposes reviewing certificates, inbound and outbound TLS, SSH and the cryptographic inventory. It gives a practical example of the inventory work in the [Google Cloud CISO review](2026-google-cloud-ciso-security-lessons.md). Check certificate authentication and connection key agreement separately.

### Certificate deadlines and scope

- **February 23, 2027.** [Microsoft](https://raw.githubusercontent.com/TrustedRootProgram/Program-Requirements/main/Announcements.md) plans to remove Windows trust in ECDSA P-256 roots in the Microsoft Trusted Root Program.
- **March 15, 2027.** [Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/) and [Edge](https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/) plan to stop trusting chains with ECDSA P-256 CA keys, including intermediates and roots. Edge includes WebView2. Chrome scopes this change to chains leading to the Chrome Root Store and excludes locally trusted private PKIs. A P-256 leaf key alone does not trigger this rule. Both vendors also recommend migrating server keys.
- **Also March 15.** [Firefox](https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/Hz2eddjL68c) targets publicly trusted TLS chains. [Apple](https://github.com/apple/apple-root-program/commit/cd39a393402bfaab4c14a982fffab7a03e223b62) plans to block affected CA certificates in the Apple Root Program for all trust purposes.

In Mozilla’s public record, [Amazon](https://bugzilla.mozilla.org/show_bug.cgi?id=2104139) says ACM-managed public certificate requests for ECDSA P-256 will switch to P-384 starting January 6, 2027. Reissuance of existing P-256 certificates as P-384 is scheduled to start February 3.

### Negotiated key exchange

According to [AWS](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html), omitting the policy at ALB HTTPS listener creation selects `ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09` in the console and `ELBSecurityPolicy-2016-08` via the CLI, CloudFormation or CDK. Even the former uses classical exchange for TLS 1.2. Hybrid exchange requires TLS 1.3 and a compatible client. Connection log fields 5 and 13 report TLS version and key exchange respectively.

[OpenSSH](https://www.openssh.org/pq.html) has offered hybrid post-quantum key agreement by default since 9.0. It added `mlkem768x25519-sha256` in 9.9 and made it the preferred default in 10.0, the release recommended in the article.

## Six practical takeaways

1. Record the service, owner and key types of root and intermediate CAs.
2. Request replacement chains where needed and verify deployment on client platforms.
3. Check the current ALB policy and specify the intended policy in infrastructure code.
4. Review inbound connection logs and outbound API client negotiations separately.
5. Compare SSH capabilities and configuration at both ends with the negotiated result.
6. Track owners, deadlines, verification dates and plans for incompatible clients.

## Sources and scope

Added December 22, 2026 JST. Checked the December 21 article against the linked documentation and announcements. We did not replace certificates, change ALB settings or test live connections.

[Topic index](README.md)
