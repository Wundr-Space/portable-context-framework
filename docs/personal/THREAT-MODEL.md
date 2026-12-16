# Personal threat model (draft)
Date: 16 December 2026. Scope: single-owner local pilot, no public ingress, external model calls only through explicitly connected agents; no remote sync. Review with security engineer; all controls proposed. Classify likelihood/severity on L/M/H with residual risk after tested mitigation, not assumed.

## Assets and boundaries
Vault text, labels, sources, inferred claims, queries, index, revisions, grants, keys, backups, logs, exports and update/build chain. Owner interaction and local app cross a browser/OS boundary into a local service. Local agent process crosses a credential/Context Firewall boundary into that service. Approved disclosure crosses provider boundary and is no longer in PCF's control. Encrypted backup crosses physical storage boundary. Wundr source/releases are a software supply-chain trust, not a runtime custodian.

| Threat / impact | Initial | Controls / test | Target residual |
|---|---|---|---|
| Lost device, stolen database/WAL/search index | H | encrypted store and backup, OS disk encryption, keychain separation; inspect files using canaries; locked access denied | M (unlocked host) |
| Local malware/admin or malicious same-user agent reads keys/process memory | H | least privilege, process isolation where feasible, lock, no admin claims; verify OS permissions, document trusted host | H on compromised endpoint; stop/disallow use on untrusted devices, explicitly disclose trusted-host assumption |
| Cross-space, direct-ID, search/count or cache leakage | H | central fail-closed policy, scope before search, no raw source fields, tests across transports | L after verification |
| Stolen token, DNS rebinding/CSRF, local service exposure | H | loopback, strict Host/Origin incl. missing-origin handling, CSRF, scoped expiring tokens, no LAN binding; test cross-origin/unauthenticated connections | M |
| Prompt injection/memory poisoning | H | untrusted data semantics, no automatic tool/URL execution, human review, immutable provenance, restricted content exclusion | M (recipient may disregard guidance) |
| Malformed archive, traversal, resource exhaustion | H | JSON-only max 50MB, graph bounds, no file path from input, validated schema, rate/time limits | L |
| Backup/restore revives deleted records | H | managed backup expiry, deletion ledger replay or quarantine restore and explicit warning; test old snapshot | M |
| Provider retains or repurposes disclosed facts | H | actual recipient disclosure, minimise, forbid restricted, no default sharing; review terms/transfer role | M; not guaranteed |
| Support, telemetry, CI and Git leak | H | no context telemetry, synthetic-only, no real data in logs/tickets, scan repository, redact support | L |
| Malicious dependency/update | H | lockfiles, dependency and secret scan, SBOM, review release provenance, no auto-install arbitrary packages | M |
| Key loss, corrupted vault, data destruction | H | authenticated encryption, backup recovery drill, no escrow, integrity checks, error recovery | M |
| Profiling, incorrect or third-party inference | H | avoid sensitive inference, approval/review, provenance, minimisation, deletion | M |

## Abuse cases and conditions
Attempt to spoof another agent, inject commands into import, query denied item by ID and broad query, replay revoked grant, open app from malicious web origin, restore obsolete backup, inspect artefacts for canary. Validate both cold/locked and unlocked state. Do not treat risk ratings as completed testing. Real data gate requires actual evidence and residual assessment; compromised endpoints and malicious providers remain external risks; no pilot on untrusted device. If high residual risk to rights and freedoms remains, do not process until remediated and any required prior consultation completed.
