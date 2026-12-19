# ADR-010: Encrypted multi-device synchronisation

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering, security and privacy reviewers to be named.  
Gate 0 forward-design decision 10 of 15; approval does not authorise cloud/mobile implementation or live data processing.

## Context
A single local Mac cannot provide continuity on a phone when the Mac is offline. Uploading an unlocked database to a managed service would undermine custody; copying a live SQLite database through drive-sync risks inconsistent files and stale data. The portable JSON archive is for deliberate exit/restore, not live replication.

## Recommended decision
**Local-first, not local-only: independently usable encrypted vaults on trusted devices with opt-in client-side encrypted synchronisation.** The cloud is an untrusted durability/transport layer, not a second context engine. A paired phone can read, search and edit its own copy without internet or the Mac; synchronisation happens when connectivity permits. Only encrypted envelopes, minimal opaque routing IDs and unavoidable transport/operational metadata leave a device. No server-side full-text/vector index, plaintext logs, keys, model extraction, or background disclosure. TLS remains required; provider encryption at rest is supplementary. The unlocked endpoint still sees plaintext.

- Keep SQLCipher as local persistence, never the replication format. Replicate versioned logical mutations/snapshots through a repository boundary, separating portable export schema, local schema and sync protocol versions. Stable record/vault IDs, revisions, conditional local mutations, explicit deletions, authenticated origin and atomic mutation/journal model. Do not use wall-clock timestamps as authority.
- A future reviewed protocol must authenticate encrypted envelopes, device membership, causal parents/checkpoints and key epoch, bind record/vault identity and version to authentication, reject replay and substitution, detect stale/forked history against trusted checkpoints, preserve idempotency and tolerate retries/crashes. Keep semantic metadata inside encryption; expose opaque addressing only as required. Evaluate established libraries/protocols; do not invent cryptographic primitives or ship an unreviewed custom composition. A malicious server can withhold data, and a fresh device without a trusted checkpoint cannot independently prove freshness/completeness; require authenticated bootstrap and flag unknown state.
- Merge concurrent independent changes only when invariants remain valid; otherwise preserve both candidate edits locally as disputed and deny agent sharing until owner resolution. No last-write-wins for substantive content, classification, verification, grants or deletion. Delete beats stale mutation; quarantine unexplained causal gaps. Tombstone compaction requires proven acknowledgement/checkpoint and explicit handling of retired/offline devices; never resurrect deleted context by restore or sync. Revocation, restrictions and key epoch changes are security events; enforce on every known device as soon as received. Do not sync active agent credentials or authorisations in first sync release; each device reauthorises its own agents. An offline device can remain stale; disable external agent release on sync-enabled devices until fresh authenticated authorisation state is verified, and fail closed on uncertain/conflicting state. This does not prevent local offline owner access.
- Use local transaction/outbox semantics and bounded pagination/retries, content-free status and quota handling; encrypted local index is rebuilt from verified records. Network unavailability must not block ordinary local-owner use. Show last successful sync, pending changes, conflicts, deletion and device status. No silent enablement.

## MVP contract (after Gate 0)
Define storage-independent typed domain repository and mutation outcome, stable IDs/revisions, schema version, explicit delete/tombstone and conflict outcomes. Ensure adapters cannot bypass Context Firewall; demonstrate with local/in-memory synthetic fixtures including stale revision and delete/restore. Document how a later atomic change journal could be attached, but do not build sync wire format, cloud API, device pairing or outbox transport in v0.1. Do not add synchronisation dependencies to offline run path. Schema v1 UUID + positive-integer revision fields are confirmed sufficient for these seams; record any shortfall rather than adding distributed metadata now. Record as a Gate C input: the per-field-class conflict/merge policy decision (content vs classification vs grants vs deletion) is intentionally unresolved and must be settled in the sync protocol review, not silently inherited.

## Alternatives
Reject server-readable context DB, live SQLite folder sync, implicit last-write-wins and a mandatory Wundr account. Encrypted periodic exports remain a good backup and manual transfer mechanism, not multi-device consistency.

## Evidence / future release blockers
Gate 0: review logical data boundary, explicit conflict/delete rules and local seam tests planned. Later: independent protocol/crypto review, synthetic two-device concurrent/offline/retry/corrupt/fork/replay/rollback/delete tests, captured traffic/server artefacts without content/key canaries, recovery and provider exit drill, updated DPIA, Gate C approval. Cross-reference [ADR-011](011-device-identity-key-recovery.md), [ADR-012](012-storage-provider-abstraction.md), [ADR-013](013-remote-mcp-selective-disclosure.md) and [roadmap](../CLOUD-MOBILE-ROADMAP.md).

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Implementation: deferred beyond local MVP; review again before sync/mobile/remote release.
