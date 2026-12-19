# Acceptance and release checklist
Design Gate 0 ([#15](https://github.com/Wundr-Space/portable-context-framework/issues/15)) is not evidence of implementation. Link tests and results per principle ID in every PR; use synthetic data only.
| ID | Required test/evidence |
|---|---|
| O1 | Offline install/run (dependencies provisioned), no runtime egress or account, local create/search/lock/export; custody and key location visible. |
| O2 | Encrypted export restore on new offline profile; tamper/wrong key fail; opt-in JSON passes independent schema validator; stable IDs/provenance/revision history metadata; restore private/pending, no grants/tokens; malformed/version conflict handled. |
| O3 | Owner can CRUD/approve/restrict/revoke/lock/delete; stale revision 409; key recovery/drill and key-loss warning; no silent reauthorisation. |
| D1 | Synthetic ChatGPT branches, null/malformed/cyclic/oversized input and duplicate import; active path only, preview/selection, no external calls or automatic approval; no raw source disclosure. |
| D2 | Declared/observed/inferred and verification distinct; review, conflicting/stale/disputed, private/restricted and sensitive flags cannot leak; agent B proposes correction, owner approves, A sees approved update. |
| D3 | Fake-clock stage/proposal/audit expiry, review-due and item expiry; delete current/revisions/index/cache/orphan excerpts; restore stale backup suppressed/quarantined, managed retention documented. |
| D4 | Reviewed actual DPIA/roles/rights/retention and provider assessment; no personal data in test/log/issue; explicit Gate R sign-off. |
| S1 | Cipher version verification, canary absent from vault/WAL/temp/index/backup/log, key separation/lock, wrong-key/tamper/recovery/rotation tests, private path/permissions. |
| S2 | Two disjoint agent grants; direct ID/search/count, wrong vault, expiry/revoke/lock, malformed inputs, restricted/expired/disputed/pending/flagged items, wrong operation, rate/response cap, audit failure: deny without leak plus owner-visible "policy unavailable" state. |
| S3 | Clean clone pinned dependencies; lint/typecheck/unit/integration/e2e; dependency/secret scan, SBOM, licence gate (no strong copyleft, e.g. AGPL), no tracked generated dependencies; legacy traversal/symlink and limit tests with isolated fixtures; local Host/Origin/CSRF, binding, prompt injection, no arbitrary URL/tool use, no auto-update/remote-fetch-execute path. |
| S4 | UI shows recipient/purpose/scope, privacy and downstream limits; audit metadata only; logs/support bundles absence of synthetic content; browser e2e and keyboard/mobile accessibility. |
## Gate R — real-data release (OPEN / not approved)
- [ ] Gate 0 accepted with recorded ADRs.
- [ ] All mandatory tests above passed and independently reviewed; no unresolved critical/high security findings or high residual privacy risks. Review risk actions and actual incident process.
- [ ] Actual DPIA updated, roles/lawful basis and special-category/third-party handling assessed, household-exemption vs controller-role determination recorded with rationale, privacy notice and provider disclosures reviewed; consult ICO before relevant processing if required.
- [ ] Owner recovery, deletion/restore and exit drill tested; device trusted, encrypted disk and user held recovery confirmed.
- [ ] Two independent compatible AI clients synthetic demo, including approval, revoked access and blocked canaries; record versions, actual recipients, limitations; 20 labelled queries target 80% top-5 recall.
- [ ] Named product owner, security reviewer, privacy reviewer date and sign off actual processing; otherwise synthetic-only. No public/hosted deployment without separate review.

## MVP forward-compatibility checks (not evidence of cloud security)
- [ ] O1/O2/S1: domain storage contract, versioned stable identifiers and revision/delete/conflict outcomes exercised against local or in-memory synthetic repository; local DB key, export recovery and owner identity independent of any future provider. Offline run and export/restore unchanged.
- [ ] D2/D3: stale update/restore cannot silently overwrite or revive deleted records; disputed state cannot be shared. Document future atomic mutation journal and tombstone handling; no distributed sync claims.
- [ ] S2/S4: common typed policy and authenticated principal independent of local transport; no separate unauthorised data path. Document client and remote availability/retention limits.
- [ ] D4/S3: no cloud SDK, account, pairing, sync transport, remote access or telemetry introduced by these seams. Future cloud/mobile/remote evidence belongs to [Gate C](CLOUD-MOBILE-ROADMAP.md), not local Gate R.

## Sovereign infrastructure and networking guardrails (ADR-014/015)
No extra implementation in v0.1. Confirm no Holo SDK/runtime/network access, provider lock-in, hardware/node requirement or immutable personal data journal added to the MVP; preserve local offline/key/export/policy contracts. Gate 0 checks only proposed trust/deletion boundary and synthetic future test plan. Future node/transport choices require separate approved [Holo discovery](HOLO-FEASIBILITY.md), actual evidence and Gate C, not local Gate R.
