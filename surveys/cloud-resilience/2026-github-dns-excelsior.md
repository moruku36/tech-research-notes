[日本語](2026-github-dns-excelsior.ja.md) | **English**

# How GitHub separates zone replication from query forwarding in internal DNS

## Overview

[GitHub’s engineering report](https://blog.github.com/engineering/architecture-optimization/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/) by Fabian Aguilar Gomez, December 28, 2026, describes how Unbound handled recursion and caching, NSD served authoritative answers and a hidden PowerDNS primary held the source data. Failures across these layers and their synchronization paths looked similar to clients. Excelsior puts PowerDNS Recursor and Authoritative Server on each host so internal zones can be served locally. The report covers internal DNS and does not describe replacing Route 53 and NS1 for public DNS.

### Making a new zone reachable

1. **Replicate data.** Lightning Stream distributes changes to local authoritative LMDB databases through Azure Blob Storage. Hosts merge snapshots at different times. During a temporary storage outage they can still serve existing local records, although new changes may be delayed.
2. **Route queries.** Zone Updater polls the authoritative API and compares the zone list with the recursor configuration. Additions and removals trigger a rewrite and reload of `forward-zones`. If a zone exists locally but clients cannot resolve it, check whether that routing change has taken effect.

### Validation before cutover

GitHub used dnstap to duplicate live queries to the new stack. Only the old stack answered clients while engineers compared answers, latency and resource use. Measuring existing record availability and new zone propagation separately can reveal stale data even while lookups succeed.

## Six practical steps

1. Map dependencies for query serving and updates separately.
2. Mirror requests while only the original stack serves clients.
3. Record answer differences, latency and resource use.
4. Timestamp each authoritative server’s discovery of a new zone.
5. Compare that with the first successful lookup through the same host’s recursor.
6. Pause replication in a test environment and verify local answers and subsequent catch-up.

## Sources and scope

Added 2026-12-30 JST. Consulted [Lightning Stream](https://github.com/PowerDNS/lightningstream), [Azure support in Simpleblob](https://github.com/PowerDNS/simpleblob/pull/114) and [Recursor forwarding settings](https://doc.powerdns.com/recursor/settings.html#forward-zones). GitHub’s upper bound on propagation time and cutover thresholds remain unconfirmed. No independent outage tests were run.

[Topic index](README.md)
