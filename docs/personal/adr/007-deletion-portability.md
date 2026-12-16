# ADR-007: Data lifecycle, erasure and portability

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering and relevant security/privacy reviewers to be named.  
Gate 0 local baseline decision 7 of 15 (ADR-010–015 are future design contracts).

## Context
Context permanence and portability can conflict with deletion, especially copies, backup and indexes.

## Decision recommended
**Open versioned JSON for interoperable export plus encrypted archive default.** Export selected spaces/items and necessary provenance; explicit restricted local export and plaintext warning; no grants, tokens or audit in portable archive. Import previews, validates, dedupes and resolves conflicts, restores pending or private by default until owner reauthorises; no live agent grants. Delete removes current/revisions, derivatives and orphan sources, invalidate caches immediately. Managed backups max 30 days; record minimal deletion tombstones separate from snapshots and replay before restore is accessible, quarantine if ledger unavailable. **Tombstone record (specified):** `{record_id (UUID), deleted_at, origin (owner|retention|restore), vault_id}` — no plaintext, titles, excerpts or semantic metadata. **Managed-backup actor (specified):** in v0.1 managed backups are owner-triggered encrypted snapshots plus an optional snapshot at unlock (max once/day) written to an owner-chosen destination; automated creation stays disabled until deletion-replay is verified. After delete, verify residual pages/freelist remain ciphertext via canary inspection; document VACUUM/secure-delete policy (maintenance VACUUM on lock or scheduled while unlocked); no claim of physical SSD erasure or recall of external copies. User can wipe vault and key after explicit confirmation. Stage <=24h, pending 30d, review approved 90d/restricted 30d, audit 90d.

## Alternatives considered
Git-backed context retains history and secrets, reject. Retain all forever contradicts minimisation. Pure crypto-erasure of individual records in shared key DB is not assured; rely on logical removal and managed backup lifecycle, avoid exaggerated claims.

## Consequences and residual risks
User-managed exports cannot be revoked. Restore may lose grants/require review, by design. Need deletion ledger and reliable clock; backups disabled until restore suppression tested. Retention periods are proposed and DPIA-reviewed. Future replicated deletion, offline devices and tombstone compaction require ADR-010 and Gate C; no change to local deletion baseline.

## Verification and approval evidence
Round-trip using separate local profile with offline validation, malformed/version conflict tests, no secret grants, deletion of all derived data, expiry/disputed access tests and restore-old-snapshot suppression; document copy limits. ICO erasure guidance: https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/individual-rights/right-to-erasure/

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Supersedes: earlier MVP assumptions where conflicting, only upon acceptance; no implementation authorised until Gate 0 recorded.
