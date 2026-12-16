# ADR-001: Ownership and custody

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering and relevant security/privacy reviewers to be named.  
Gate 0 local baseline decision 1 of 15 (ADR-010–015 are future design contracts).

## Context
The original local JSON/Git implementation and proposed hosted database both present custody risks. Who can process context, leave the service and recover it?

## Decision recommended
**Choose a local-first autonomous single-owner installation.** The owner operates the runtime and vault; no required Wundr login, licence check, vendor API, telemetry, sync or network. Provide self-contained setup, open schema and export. Reject operator-managed plaintext hosting for Personal. Do not claim property rights over third-party data.

## Alternatives considered
A hosted PostgreSQL service is convenient but grants operator access and creates dependency. Self-hosted server has similar functionality but an administrator can read data; later separate mode. A browser-only vault may limit MCP and recovery; not preferred for initial install.

## Consequences and residual risks
User device availability and support burden increase. Unlocked owner OS and privileged administrators are trusted; Wundr code/update supply chain remains trusted. Optional opaque cloud backup, multi-device sync and replaceable storage are future separate approvals under ADR-010–012.

The custody map must also include: (a) the loopback service boundary is shared per-host — other local OS users can reach the port and are excluded by credential, not by OS isolation; v0.1 assumes a single-owner OS account on a personally controlled Mac and is not for use on multi-user machines; (b) the build/distribution/update supply chain is a trusted component governed by [ADR-016](016-runtime-packaging-update.md); (c) keychain trust granularity differs between signed application bundles and unsigned Node processes (see ADR-002/016).

## Verification and approval evidence
Offline create/search/export/restore with network blocked; show custody and key locations; inspect default outbound network traffic; no real context in repository. Custody map covers shared-host and supply-chain trust explicitly. Product owner and security reviewer approve boundaries.

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Supersedes: earlier MVP assumptions where conflicting, only upon acceptance; no implementation authorised until Gate 0 recorded.
