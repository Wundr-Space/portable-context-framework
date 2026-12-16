# Architectural risk register — PCF Personal Gate 0

**Status: independent register for human review, 16 December 2026.** Complements [THREAT-MODEL](../THREAT-MODEL.md) (which covers the local threat register well) by adding architecture-level and programme risks, mapped to ADRs. Scale: L/M/H. "Residual" assumes listed mitigations implemented and tested — none are today.

## A. Security and custody risks

| ID | Risk | ADR | Inherent | Mitigation | Residual |
|---|---|---|---|---|---|
| R1 | Compromised/untrusted endpoint reads plaintext and keys while unlocked | 001/002/004 | H | Trusted-host assumption, explicit lock, no pilot on untrusted devices | **H — irreducible for v0.1**; must be disclosed in UX and Gate R sign-off |
| R2 | Owner loses vault key AND recovery secret → permanent data loss | 002/011 | H | Recovery drill before real data, key-loss warning at setup, encrypted age archive verified (spike OK) | M; accepted residual, must be visibly stated |
| R3 | Same-user process steals MCP bridge token from config/keychain → scoped disclosure | 003/008 | M | OS-protected storage, hashed-at-rest, expiry ≤7d, per-call revocation check | M — keychain ACL trust for unsigned Node processes is weaker than for signed apps; verify under ADR-016 |
| R4 | Loopback service reached by other local OS users or malicious web origins | 003/004 | H | Exact Host/Origin, missing-Origin rejection, CSRF, session cookie, loopback bind, rate limits, DNS-rebinding tests | M; packaged shell (ADR-016) would reduce |
| R5 | Prompt injection / context poisoning via imported or agent-supplied text | 004/008 | H | Untrusted-data framing, no tool/URL execution from content, proposals pending-only, human review | M — recipient model may still follow injected text; inherent |
| R6 | Provider retains/re-purposes disclosed context | 008/013 | H | Minimised disclosure, recipient+retention disclosure receipt, restricted/private never released | M — **cannot be eliminated; honest statement required** |
| R7 | Owner mislabels special-category data as `normal` → shareable | 006 | M | Default-closed, conservative warnings, flag fields, review inbox | M — flag-reliance residual must be rated, not just caveated |
| R8 | Deleted data resurrected by restore/sync | 007/010 | M | Tombstone ledger separate from snapshots, quarantined restore, delete-beats-stale | L after tests; ledger unavailability → quarantine (correct) |
| R9 | Encrypted freelist/SSD remanence after delete | 002/007 | M | Whole-DB encryption means residuals are ciphertext; disclose no-physical-erasure guarantee | L |
| R10 | Audit subsystem failure → disclosure without record | 008 | M | Fail-closed on audit write failure | L; add owner-visible "policy unavailable" state |
| R11 | Vault-unlock brute force (if passphrase used) or keychain ACL bypass | 002/003 | M | OS-mediated unlock preferred; if passphrase used, rate-limit + KDF params (SQLCipher/age defaults are calibrated) | L-M; decision open — see ADR-003 amendment |

## B. Supply-chain and platform risks

| ID | Risk | ADR | Inherent | Mitigation | Residual |
|---|---|---|---|---|---|
| R12 | Malicious dependency/update ships exfiltrating code — the one channel that can defeat everything else | 001/004 | H | Lockfiles, npm audit/OSV scan, secret scan, SBOM, signed/notarised releases, minimal dep count | M; **no update channel is specified yet — ADR-016 required** |
| R13 | AGPL dependency introduced inadvertently (e.g., `@signalapp/sqlcipher`) | 002 | M | Licence gate in CI; recorded exclusion | L |
| R14 | Source-build-only SQLCipher binding breaks CI/reproducibility | 002 | M | Pin binding + SQLCipher version; CI macOS runner with toolchain; keep alternative binding validated | L-M |
| R15 | Node/SDK drift — stale floors (`>=18`, SDK `^1.0.4`) silently permit EOL/old deps | repo | M | Pin `>=24` and SDK `^1.32.x`; engines enforced in CI | L |
| R16 | macOS Keychain behaviour for unsigned processes (ACL, prompts, staleness quirks) | 002/003 | M | Verified round-trip works; quirk found (same-instance stale read after delete); re-verify under final packaging | M until packaging decided |

## C. Architecture/design risks

| ID | Risk | ADR | Inherent | Mitigation | Residual |
|---|---|---|---|---|---|
| R17 | Loopback+browser UI carries more attack surface than assumed; "secure one-time setup/owner authentication" unspecified | 003 | M | Decide form factor (proposed ADR-016); spec bootstrap | M until decided — **this is the largest open architectural decision** |
| R18 | Bridge credential authenticates a pipe, not an attested client app | 003/008 | M | Per-install provisioning, owner-labelled client name, expiry | M — record residual; attestation impossible for arbitrary local processes |
| R19 | Forward seams calcify into wrong abstractions before sync protocol exists | 010–013 | M | Seams limited to outcomes (IDs/revisions/tombstones/policy), no wire format | L — current contract is appropriately minimal |
| R20 | "Two independent local-capable clients" may not both exist with usable UX | 003/014 issue | M | Pre-gate compatibility spike naming real clients+versions; SDK reference client as agreed fallback | M until spike reports |
| R21 | Device-mediated remote delivery channel unspecified (push/poll/outbound socket) | 013 | M | Record as open question; not MVP scope | L for v0.1; must not be assumed solved |
| R22 | Future Holo/decentralised work pressures immutable-history boundary | 014/015 | M | Categorical prohibition already in ADR-015; synthetic-only discovery; separate approval | L — provided prohibition is enforced |
| R23 | Retention jobs (staging purge, proposal expiry, review-due, audit expiry, managed backup) need a reliable scheduler on a sometimes-off laptop | 007 | M | Run retention sweep at unlock + periodic while running; fake-clock tests | L-M; specify scheduler owner (in-app, on-startup catch-up) |

## D. Programme/governance risks

| ID | Risk | ADR | Inherent | Mitigation | Residual |
|---|---|---|---|---|---|
| R24 | **Seven-engineering-day estimate is not credible** for scope as written | 009 | H | Rebased plan (~15 eng-days nominal, descope track to ~10) — see IMPLEMENTATION-PLAN | M; pressure must route to scope cuts, never controls |
| R25 | Reviewer independence — small org may mean owner = security = privacy reviewer | 009 | M | Require ≥1 independent reviewer for Gate 0 and Gate R | M |
| R26 | Household-exemption assumption for founder pilot → undeclared controller duties | 005 | M | Gate R item: record role determination + lawful basis; privacy reviewer sign-off | M — genuinely unresolved until Gate R |
| R27 | Docs claim more than evidence supports | 009/004 | M | This review + spike evidence register; acceptance criteria keep "proposed" language until tests exist | L — current wording is already careful |
| R28 | Legacy dev-edition accidentally wired to Personal vault/tools | repo | M | Physical separation (own module tree), no shared tools, P01 isolation | L |
| R29 | Second-order risk: recovery archive stored next to vault defeats separation | 002/007 | M | UX guidance for separate location; restore drill to clean profile | L-M |

## E. Risks that would block Gate 0 approval

None identified as **fundamental**. R1 (endpoint compromise) is the largest accepted residual but is honestly disclosed and consistent with the charter (no E2EE-on-compromised-host claims). The conditional-Go items are amendable documentation/decision gaps, not architectural dead ends: R17 (packaging/bootstrap decision), R24 (estimate), R25 (reviewer naming), R16 (keychain-under-packaging verification).
