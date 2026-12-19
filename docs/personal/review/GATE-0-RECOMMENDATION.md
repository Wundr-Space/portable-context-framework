# Gate 0 recommendation — PCF Personal

**Status: independent recommendation for the product owner, 16 December 2026.** This document does not close Gate 0, approve any ADR, or authorise implementation. It is the assurance input the owner asked for; the decision and sign-off remain human.

## Overall recommendation: **Conditional Go**

The proposed architecture is fundamentally sound, charter-faithful and — unusually — honest about its own limits. The crypto primitives are verified feasible on the target platform by disposable spike. Nothing found is an architectural dead end. The conditions are documentation gaps, one missing architectural decision, and a scheduling fiction — all resolvable inside days, not weeks.

## ADR dispositions

**Recommended for acceptance as-is (8):** ADR-001, ADR-004, ADR-005, ADR-008, ADR-009, ADR-011, ADR-012, ADR-014.

**Accept with Conditions (7):**

| ADR | Conditions to record before/at acceptance |
|---|---|
| 002 | Binding shortlist recorded (journeyapps verified / better-sqlite3-multiple-ciphers alternative / signalapp excluded — AGPL); raw-hex `PRAGMA key`; Node ≥24; `@napi-rs/keyring` named; JS memory-zeroing limit stated |
| 003 | Form-factor decision (loopback+browser vs packaged shell) resolved or delegated to ADR-016; multi-user-host boundary disclosed; bootstrap/session mechanism specified; two demo clients named post-spike |
| 006 | Sensitivity-flag fields named in schema; owner-misclassification rated as a risk; enum versioning policy |
| 007 | Tombstone field minimality; managed-backup actor defined; post-delete VACUUM/secure-delete verified |
| 010 | Seam-test scope pinned (no sync code in run path); conflict-policy decision point named for Gate C |
| 013 | Device-mediated delivery channel recorded as open question; evaluated spec revision pinned (2026-07-28; watch DCR→CIMD) |
| 015 | CAL-1.0 legal review before any incorporation; version pinning in discovery; isolated-network requirement |

**Reject (0):** none.

## Outstanding decisions (before implementation)

1. **ADR-016 (proposed new):** runtime packaging, distribution and update integrity — the custody map's missing trust component. Resolve via the permitted packaging spike.
2. **Owner-authentication bootstrap:** "established OS/session mechanism" is referenced but unspecified — spec it (ADR-003 amendment).
3. **Named reviewers:** engineering, security and privacy reviewers must be recorded on issue #15; at least one independent of the delivery work (ADR-009).
4. **Timebox reality:** choose 15-day (Option A), 10-day descoped (B) or 7-day first-milestone (C) — see IMPLEMENTATION-PLAN §1. The current 7-day figure should not be communicated as a delivery date.
5. **Two demo clients:** name them after the compatibility spike; decide whether an SDK reference client counts as "independent".

## Implementation readiness

- **Ready:** crypto stack verified; schema nearly complete; Firewall spec implementable; governance structure coherent; legacy isolated and its faults mapped.
- **Not ready:** no test framework, tracked `node_modules`/`build`, stale engine/SDK floors, licence inconsistency (Apache-2.0 vs MIT — owner decision), no CI, packaging undecided.
- **P01 can proceed now** (permitted pre-gate) and clears most of the repo-level items.

## Security and data-protection assurance verdict

The threat model and DPIA are competently drafted and correctly cautious (household exemption not assumed; recipient-retention limits disclosed; high residual on compromised endpoint stated plainly). Largest accepted residual risks: trusted-host compromise (irreducible, disclosed), recipient post-disclosure behaviour (inherent, disclosed), owner-misclassification of sensitive data (needs rating), and the unspecified update channel (needs ADR-016). **No fundamental risk identified that should block Gate 0** — provided the conditions are recorded rather than silently waived.

## Backlog revision summary

- Amend #15 (add reviewer-names, ADR-016, spike-evidence and amendment-application checkboxes); #6, #7, #8, #10, #11, #12, #13, #14 per IMPLEMENTATION-PLAN §9.
- Add: ADR-016 packaging issue; keep #16/#17 deferred as written.
- No issue removals recommended; #9 retained with minor test-case additions.

## Recommended next actions

1. Apply the conditional amendments to the affected ADRs (they are small text edits; see ADR-REVIEW per-ADR "Amendments").
2. Run/record the WP-0c packaging spike → ADR-016 decision.
3. Name reviewers; record names on #15.
4. Choose timebox option A/B/C and amend #15/MVP-BRIEF wording accordingly.
5. Owner accepts/rejects each ADR individually with dated rationale; only then does the clock start on P02.

## Amendment status (applied in this review PR)

Conditions converted into document amendments (ready for owner acceptance wording):

- ADR-001: custody map extended — shared-host boundary, supply-chain trust, single-owner OS account assumption.
- ADR-002: binding shortlist + spike evidence recorded; raw-hex key form; `cipher_version` assertion; Node ≥24; `@napi-rs/keyring` named; AGPL exclusion (`@signalapp/sqlcipher`); JS memory limit stated.
- ADR-003: bootstrap/session mechanism specified; form-factor decision delegated to ADR-016; shared-host boundary disclosed; lock semantics defined; demo-client criteria named.
- ADR-004: threat register extended — update channel, shared-host users, misclassification, screen-capture exclusion (see THREAT-MODEL).
- ADR-005: named privacy reviewer required; household-vs-controller determination made a Gate R item.
- ADR-006: `flags` field pinned in CONTEXT-SCHEMA; misclassification risk rated; enum versioning policy added.
- ADR-007: tombstone fields specified; managed-backup actor defined; VACUUM/secure-delete verification required.
- ADR-008: credential≠app-identity residual, audit-failure degraded mode, audit ID retention recorded.
- ADR-009: independent-reviewer requirement added; gate now registers 16 ADRs.
- ADR-010: seam scope pinned; conflict-policy decision point named for Gate C; schema v1 sufficiency confirmed.
- ADR-011: recovery-material format compatibility note added.
- ADR-013: delivery-channel open question recorded; spec revision pinned (2026-07-28; watch DCR→CIMD).
- ADR-015: CAL review required before any incorporation; version pinning and isolated-network discovery required.
- ADR-016: created (source-built v0.1, no auto-update, signed manual distribution, packaged-shell evaluation before Gate R).
- Supporting: CONTEXT-SCHEMA (flags, tombstone, enum policy), THREAT-MODEL (4 rows), DPIA (risk row + determination item), ACCEPTANCE-CRITERIA (S2/S3 rows, Gate R item), ARCHITECTURE (verified stack + bootstrap), UX (single-owner setup note), MVP-BRIEF (timebox options), DEVIN-HANDOFF, adr/README, GATE-0 register.

## Closing statement

PCF Personal can be built in a way that remains faithful to its foundational commitments — the design reviewed here already encodes them as engineering controls rather than aspirations, and the riskiest technical assumption (SQLCipher under Node on macOS) has been demonstrated working. What it cannot do is be built well in seven days by one person. Approve the architecture conditionally, fix the estimate honestly, and hold the gates as designed.

*This review used synthetic data only; no infrastructure was provisioned, no ADR statuses were changed, and `main` was untouched.*
