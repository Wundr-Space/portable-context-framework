# ADR-011: Device identity, key distribution and recovery

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering, security and privacy reviewers to be named.  
Gate 0 forward-design decision 11 of 15; approval does not authorise cloud/mobile implementation or live data processing.

## Context
Cloud account authentication answers who may contact a sync service; it must not confer the power to decrypt a person's context. A phone needs secure onboarding independent of cloud operator access, demonstrable loss/recovery handling and revocation.

## Recommended decision
**Separate identities, device keys, vault content keys and user-held recovery.** Distinct per-device authenticated public keys and device IDs; OS-protected private keys, hardware-backed/non-exportable when supported, with platform capabilities and lock semantics verified. Device-local database keys remain separate from synchronisation and export encryption keys. Each vault has a versioned cryptographic membership/key epoch. Do not reuse login tokens, passwords, signing and encryption keys, or backup passphrases as content keys. No Wundr-managed recovery escrow, support impersonation or key reset that bypasses ownership.

- Existing trusted device explicitly approves a new device after mutual key/fingerprint authentication (reviewed QR or short authentication-string ceremony, with protection against replay/substitution). The new device generates its own keys; reviewed authenticated key distribution wraps the relevant vault keys for the new device and transfers a trusted checkpoint/membership state. A server account login or push notification alone never enrols a device. Device additions, removals and recovery are auditable owner actions. Local lock/device passcode and optional biometric gate protect access; no assumption biometrics are a cryptographic secret or that all hardware supports the same keys.
- User-held independent recovery material permits recovery without a surviving device, in combination with encrypted vault/manifest and appropriate trusted recovery state. Prefer high-entropy generated recovery material; display and confirm securely, encourage independent offline custody. Prefer recovery material interoperable with the ADR-002 encrypted archive format where practical, to avoid multiplying distinct secrets the owner must safeguard. Document loss of all devices AND recovery means loss of decryption; loss of cloud access is different. Cloud login reset cannot decrypt. User-controlled encrypted offline archive remains independent of cloud recovery. Do not send recovery secret through support, logs, analytics, screenshots, automatic shared-folder backup or clipboard by default. Recovery plan must address stale checkpoints, not silently trust server-selected historical data; quarantine uncertain history and require explicit resolution before disclosure.
- Lost phone: revoke membership and sync/session credentials from trusted device or recovery, rotate content-key epoch, rewrap keys for remaining authorised devices and address retained ciphertext, re-encryption and old-key exposure. Ensure revoked device cannot acquire new keys or future updates once revocation is enforced, including rejected stale operations and compromise of cloud login. Revocation cannot erase already copied historical data or guarantee remote wipe, and cannot immediately affect disconnected devices. Explicit UX for local data wipe, screen lock, retention and limitations.
- Freeze crypto suite and wire details only after specialist review; evaluate established recipient key encapsulation libraries (e.g. HPKE, RFC 9180) as a component, not a complete device-membership or sync protocol. Test secure storage capabilities per platform ([Apple](https://developer.apple.com/documentation/security/protecting-keys-with-the-secure-enclave), [Android](https://developer.android.com/privacy-and-security/keystore)). No homemade crypto or silently downgraded key storage.

## MVP contract (after Gate 0)
Keep local vault encryption/key retrieval and archive recovery behind explicit separate interfaces; local identity and keys must not depend on provider account identifiers. Existing ADR-002 local keychain and encrypted archive drill remain mandatory. Do not generate remote keys, enrol devices, build authentication servers or implement shared recovery now.

## Alternatives / consequences
Provider-managed key escrow eases recovery but shifts custody; reject default. Shared static cross-device passphrase or copying a database key by email is rejected. Owner-managed recovery adds friction and genuine unrecoverable-loss risk; make that visible before use. Live unlocked or compromised devices remain able to read and export context.

## Evidence / future release blockers
Gate 0: key hierarchy, custody/separation and recovery UX sketch reviewed. Later: independent crypto review, enrolment impersonation, key substitution, lost/compromised device and token, rotation/crash/replay, no-device recovery on clean profile, corrupted/rollback restore, revoked-device future access denial, provider login reset cannot decrypt, inspected telemetry. Link [ADR-002](002-encryption-key-management.md), [ADR-010](010-encrypted-multi-device-sync.md) and Gate C.

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Implementation: deferred beyond local MVP; review again before sync/mobile/remote release.
