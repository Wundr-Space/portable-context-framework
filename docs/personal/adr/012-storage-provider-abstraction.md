# ADR-012: Storage provider abstraction

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering, security and privacy reviewers to be named.  
Gate 0 forward-design decision 12 of 13; approval does not authorise cloud/mobile implementation or live data processing.

## Context
Portability must include moving infrastructure, not just model switching. Managed synchronisation could simplify mobile onboarding, but provider lock-in or a key-bearing Wundr service would contradict the charter.

## Recommended decision
**Make sync storage replaceable and opaque, with optional managed service and bring-your-own-storage (BYOS).** Keep local-only operation the default. An optional managed sync store is a good first future implementation candidate for UX and reliable concurrency, subject to supplier, protocol and cost review. User-controlled/self-hosted object storage and adapters for personal cloud drives (e.g. OneDrive, Google Drive) are subsequent candidates, not guaranteed compatible. Users select and can disable or change destination. A paid sync subscription must never gate offline vault access, decrypt, export or recovery.

- Separate domain repository, synchronisation protocol and storage transport. Future transport interface should support bounded upload/download of immutable encrypted objects, conditional manifest/head update or equivalent safe concurrency contract, version/cursor discovery, idempotent retry, deletion/retention and capabilities reporting. Explicitly test provider semantics (conditional writes/consistency, object limits, pagination, quotas, version history, backup retention and delete/export behaviour); reject unsafe adapters or make them read-only backup only. No live SQLite database/WAL synced through a folder.
- No plaintext context, titles, sources, tags, policy contents, index, key material or recovery secrets at provider. Opaque identifiers and ciphertext plus minimum account/device authorisation, request logs, network origin, timestamps, volumes/sizes may be visible; not equivalent to anonymity or no retention. Minimise metadata exposure, constrain retention and access; document visibility and supplier limitations. A provider credential grants access to ciphertext only, separate from encryption authority. Least-privilege storage grants, scoped credentials, secure storage and rotation. Wundr cannot use data for training, advertising or support browsing.
- Define migration: pause writes/coordinate trusted devices, copy verified encrypted objects and authenticated checkpoints, compare completeness/integrity, resume safely with destination credentials and device membership intact, revoke old credentials and request deletion under provider retention terms. Verify separate open-format offline export independently; user can exit even without a provider or Wundr service. Never guarantee recall of provider copies, physical deletion or immediate purging of provider backups.
- Before provider selection, assess availability/denial-of-service, metadata, roles, contract/subprocessors, applicable transfers/residency, retention/versioning/deletion, incident response, data portability and costs. Encryption mitigates risks but is not automatic anonymisation: [ICO guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/security/encryption/encryption-and-data-protection). Review actual processing before use.

## MVP contract (after Gate 0)
Storage-independent domain repository and open export exist locally; no cloud SDK, credentials, provider adapter, account service or network requirement. Document a future opaque store capability contract and provider-independent namespace; no need to implement a generic transport today. Maintain tested offline exit.

## Alternatives / consequences
Reject server-side searchable context and mandatory storage vendor. Manual encrypted archives work now and aid recovery but are not live sync. BYOS may add setup/availability/support complexity; choose providers by measured capabilities, not brand.

## Evidence / future release blockers
Gate 0: boundary and provider capability checklist reviewed. Later: synthetic object-store contract suite, malicious provider/fault/metadata capture, migration between independent implementations without changing portable semantics, local-only exit drill, supplier assessment, revised DPIA and Gate C. See [ADR-010](010-encrypted-multi-device-sync.md).

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Implementation: deferred beyond local MVP; review again before sync/mobile/remote release.
