# ADR-002: Encryption and key management

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering and relevant security/privacy reviewers to be named.  
Gate 0 local baseline decision 2 of 15 (ADR-010–015 are future design contracts).

## Context
Local-first alone leaves stolen files, search indices, logs and backup leakage. Need a reviewable key lifecycle without provider escrow.

## Key and archive model
```mermaid
flowchart TB
  subgraph Device["Owner-controlled device"]
    KC["OS credential store<br/>(macOS Keychain via @napi-rs/keyring)"]
    VK["Random 256-bit vault key<br/>raw-hex form, memory only while unlocked"]
    DB[("SQLCipher vault<br/>db + WAL + index + temp")]
    KC --> VK --> DB
  end
  RP["Owner-held recovery passphrase<br/>generated, independent offline custody"] --> AR["age-encrypted archive<br/>(age-encryption / typage)"]
  DB -->|"explicit export"| AR
  RP -->|"restore to clean profile"| VK
  DB -.->|"never contains"| L["keys · plaintext exports · grants"]
```

## Decision recommended
**Choose encrypted local database with an independently held vault key.** Use a maintained SQLCipher-backed SQLite binding. Binding shortlist (verified by disposable synthetic spike on macOS/Node 22, 16 December 2026): `@journeyapps/sqlcipher` 6.0.0 (BSD-3-Clause; source-build only; macOS/Linux — Windows unsupported in v6) reports `cipher_version` = "4.14.0 community"; FTS5 and WAL-mode page encryption verified; plaintext canary absent from db/WAL files; wrong key fails closed (`SQLITE_NOTADB`). Alternative candidate: `better-sqlite3-multiple-ciphers` (MIT, synchronous API, SQLCipher-compatible mode). Excluded on licence: `@signalapp/sqlcipher` (AGPL-3.0-only). Keep the chosen binding and one alternative build-verified in CI.

Use documented authenticated page encryption and key APIs. Key material is passed as raw 256-bit hex (`PRAGMA key = "x'<64 hex>'"` or binding equivalent) — never as an interpolated passphrase string that could surface in logs or errors. Assert `cipher_version` at startup; refuse to open a plaintext database. OS credential storage via a maintained binding (`@napi-rs/keyring` on macOS/Node; keytar is archived — do not use; re-verify credential storage under final packaging per [ADR-016](016-runtime-packaging-update.md), noting that `Entry` handles may return stale values after delete — always confirm deletion with a fresh handle). Random 256-bit vault key. Protect WAL/temp/index and backups; disk encryption in addition, not substitution. OS unlock/explicit vault lock; close DB handles, clear in-process keys/caches as feasible, deny all access when locked. JavaScript cannot reliably zero memory — record as residual; lock semantics rely on connection teardown. No key in command line, environment, source or logs. Runtime floor: supported Node LTS ≥24.

Separate encrypted recovery/export archive using the established age passphrase format via `age-encryption` (typage, BSD-3-Clause — round-trip verified in spike; wrong passphrase denied), recovery secret generated/held by owner. Explicit plaintext JSON opt-in only. No custom crypto.

## Alternatives considered
Plain SQLite with disk encryption alone is weaker for copied files. Application-field encryption adds complex searchable metadata/key rotation pitfalls. Remote KMS managed by Wundr undermines custody. Browser E2EE requires secure desktop bridge and operational complexity. SQLCipher feasibility not yet tested; if no vetted binding works, stop and revisit ADR rather than plaintext fallback.

## Consequences and residual risks
Unattended remote access unavailable in v0.1; see ADR-011/013 for later custody and availability contracts; lost key and recovery secret means data loss. Unlocked host compromise remains. Use strong recovery passphrase guidance, validate restore on new profile, document rotation/re-encryption and crash-safe backup. Check binding actually uses SQLCipher (cipher_version), not plain SQLite. JourneyApps v6 lacks Windows support and prebuilds — accepted for Mac-first v0.1; record for future portability and CI toolchain requirements. Unsigned Node processes have weaker keychain ACL trust than signed app bundles — residual accepted for pilot, re-verified under ADR-016 packaging before Gate R.

## Verification and approval evidence
Synthetic canary absent from db/WAL/temp/backups/logs; wrong key and tamper fail; lock denies; key unavailable to unprivileged process; recovery/tamper/rotation tests; macOS install and packaging evidence. Review OWASP cryptographic storage guidance: https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Supersedes: earlier MVP assumptions where conflicting, only upon acceptance; no implementation authorised until Gate 0 recorded.

## Technical references
- [SQLCipher design](https://www.zetetic.net/sqlcipher/design/)
- [age documented passphrase-encrypted file format](https://github.com/FiloSottile/age/blob/main/doc/age.1.ronn)
