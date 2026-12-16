# Data sovereignty and custody

Proposed baseline; see [ADR-001](adr/001-ownership-custody.md), [ADR-002](adr/002-encryption-key-management.md), [ADR-007](adr/007-deletion-portability.md).

## Recommended deployment modes
| Mode | Custodian of plaintext/keys | MVP |
|---|---|---|
| Local-first, owner-controlled device | Owner's OS account and unlocked PCF process | Required |
| Owner self-hosts on private infrastructure | Owner/operator and host administrators | Later, separate threat/availability review |
| Wundr-hosted server with operator-managed keys | Wundr and hosting operator | Reject for Personal baseline |
| Optional remote opaque encrypted backup/sync | Owner keys; storage provider sees ciphertext plus metadata | Future; only after independent review |

PCF does not require a Wundr account, cloud, provider API or network to manage the vault. Local application, encrypted store and policy engine run outside the Git checkout under a private OS user directory. Local-first is not equivalent to protection from a compromised endpoint, privileged administrator or recipient model. The running unlocked engine can decrypt; it cannot truthfully claim that nobody can read plaintext. Wundr has no ordinary runtime access to local context, search terms, audit or keys, no recovery escrow and no content telemetry. Voluntary support bundles default to metadata preview and redaction. Any future hosted service must publish exact visibility, processing roles and key recovery model; ciphertext metadata still matters.

## Key ownership and exit
Recommended encrypted local database, random vault key, platform credential store and independently protected, user-held encrypted backup. User must be able to transfer via documented versioned PCF JSON plus encryption wrapper; no Wundr account or proprietary key server to restore. Explicit plaintext JSON export is allowed only with an on-device warning and destination confirmation, not automatically placed in shared folders. Backup recovery secret is separate from OS credential storage. Show recovery status and test restore before actual data. If both key and recovery secret are lost, PCF cannot recover the vault; explain this before import. Never log, transmit or embed keys in code/config. Do not make untested claims of secure erasure from SSDs or recipient providers.

## Visibility receipt
Before sharing show recipient/client identity, purpose, exact space/item selection, fields and sensitivity, policy expiry and downstream caveat. Audit successful/denied operation and minimal references locally, not conversation text. Revocation stops future calls, not reuse of previously disclosed data.

## Exit test
With network disabled, create synthetic records, export encrypted archive, restore to a separate clean profile using recovery secret, validate stable IDs, provenance and revisions; test clean failure with wrong key and tampered archive. Test open plaintext JSON independently on opt-in. No grants or active tokens restored. Delete source vault and ensure live data is inaccessible and managed backups handled under retention policy.

## Local-first, not local-only
Proposed ADR-010–015 extend custody without changing the MVP. In optional future sync, each trusted paired device holds a locally decryptable encrypted vault and keys; provider stores opaque ciphertext, account/transport metadata and object sizes/timing only. No remote search/index or vendor key escrow. Login does not equal decryption. Provider choice, authenticated device enrolment, independent recovery, offline exit and verified migration preserve agency. Missing recovery material can mean permanent loss; a lost/offline device may retain decrypted or decryptable historical copies and cannot be instantly wiped. Remote AI access is a distinct explicit disclosure through an owner-controlled Firewall; a locked/unavailable node means no remote general search. See [roadmap](CLOUD-MOBILE-ROADMAP.md) and separate Gate C.

## Optional owner-operated infrastructure
ADR-014/015 propose PCF personal nodes on owner-controlled hardware, including a possible HoloPort, with independent exit/recovery. A decrypting node extends the trusted endpoint/administrator boundary; powered-on does not mean unlocked or authorised. A third-party host/relay remains ciphertext-only by default. Hardware, hosting and networking frameworks are independent choices. Neither personal context (including ciphertext) nor personal hashes/identifiers belongs in immutable shared history. No requirement for Holo, marketplace, token or wallet. Any future deployment must pass Gate C; [feasibility brief](HOLO-FEASIBILITY.md).
