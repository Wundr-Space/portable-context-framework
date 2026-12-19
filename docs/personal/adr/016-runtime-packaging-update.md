# ADR-016: Local runtime packaging, distribution and update integrity

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering and relevant security/privacy reviewers to be named.  
Gate 0 local baseline decision 16 of 16 (ADR-010–015 are future design contracts). Added during independent Gate 0 review; see [review](../review/ADR-REVIEW.md).

## Context
The proposed architecture leaves the runtime form factor and the distribution/update path undocumented. These determine real security properties: a loopback-served browser UI carries a different attack surface to a packaged shell; an unsigned Node process has weaker OS keychain ACL trust than a signed application bundle; and the distribution/update channel is the one path that can defeat every other control (supply chain). Custody claims under ADR-001 and key custody under ADR-002 are incomplete without this decision.

## Decision recommended
**Ship v0.1 as a source-built Node LTS ≥24 local service with the loopback-served web UI hardened per ADR-003; no automatic update; signed, verifiable manual distribution for the pilot.**

- Packaging: install from a clean clone with a committed lockfile and pinned dependencies; documented offline-capable setup; no curl-pipe-shell installer; no Docker requirement for runtime (CI may use containers).
- Distribution: source checkout plus pinned build for the pilot; if any binary/release artefact is published, sign the tag, publish SBOM and checksums, and document verification steps. macOS Gatekeeper/notarised packaging is deferred — a packaged shell remains the evaluated alternative, not the baseline.
- Update: no automatic update channel in v0.1. Updates are explicit (pull, clean rebuild, lockfile and dependency/secret scan); document rollback. No code path may fetch and execute remote resources at runtime.
- Keychain interaction: disclose that unsigned Node processes have weaker keychain ACL trust than signed app bundles; re-verify credential storage under the final packaging before Gate R.
- Packaged-shell evaluation: timeboxed comparison of a Tauri/Electron-class shell against loopback+browser on (a) browser-to-loopback attack surface, (b) keychain/credential ACL trust, (c) update integrity, (d) build/signing cost — recorded before Gate R, deciding v0.2 form factor.

## Alternatives considered
Packaged desktop shell first (Tauri/Electron-class): reduces browser-to-loopback surface and enables signed-app keychain ACLs, but adds signing/notarisation/build complexity disproportionate to the pilot timebox. Automatic update channel: convenience vs uncontrolled supply-chain mutation — rejected for v0.1. `npx`-style remote execution or curl installers: rejected (unverifiable distribution). OS-level sandboxing of the service (e.g. seatbelt): optional future hardening, not required.

## Consequences and residual risks
Browser-to-loopback hardening tests become release-blocking (ADR-003 matrix). Unsigned-process keychain trust is an accepted pilot residual. Manual update friction is accepted; the supply-chain control (no auto-update) takes precedence. Adopting a packaged shell later reopens this ADR plus ADR-002/003 verification evidence.

## Verification and approval evidence
Clean-clone pinned install on supported Node LTS; offline launch and operation; SBOM, licence and secret scans; documented signed-tag/checksum verification; loopback hardening tests per ADR-003; absence of any auto-update or remote-fetch-and-execute code path; recorded packaged-shell comparison before Gate R.

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Supersedes: nothing; fills an undocumented decision identified by the independent Gate 0 review.
