# ADR-002: Encryption and key management

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering and relevant security/privacy reviewers to be named.  
Gate 0 local baseline decision 2 of 13 (ADR-010–013 are future design contracts).

## Context
Local-first alone leaves stolen files, search indices, logs and backup leakage. Need a reviewable key lifecycle without provider escrow.

## Decision recommended
**Choose encrypted local database with an independently held vault key.** Prefer a maintained SQLCipher-backed SQLite binding, subject to build/maintenance/licensing and platform spike. Use its documented authenticated page encryption and key APIs, OS credential storage (macOS Keychain first, other OS support validated) with random 256-bit vault key. Protect WAL/temp/index and backups; disk encryption in addition, not substitution. OS unlock/explicit vault lock; close DB, clear in-process keys/caches as feasible, deny all access when locked. No key in command line, environment, source or logs. Separate encrypted recovery/export archive using established age passphrase format (review maintained implementation), recovery secret generated/held by owner. Explicit plaintext JSON opt-in only. No custom crypto.

## Alternatives considered
Plain SQLite with disk encryption alone is weaker for copied files. Application-field encryption adds complex searchable metadata/key rotation pitfalls. Remote KMS managed by Wundr undermines custody. Browser E2EE requires secure desktop bridge and operational complexity. SQLCipher feasibility not yet tested; if no vetted binding works, stop and revisit ADR rather than plaintext fallback.

## Consequences and residual risks
Unattended remote access unavailable in v0.1; see ADR-011/013 for later custody and availability contracts; lost key and recovery secret means data loss. Unlocked host compromise remains. Use strong recovery passphrase guidance, validate restore on new profile, document rotation/re-encryption and crash-safe backup. Check binding actually uses SQLCipher (cipher_version), not plain SQLite.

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
