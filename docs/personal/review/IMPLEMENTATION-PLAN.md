# Implementation plan — PCF Personal v0.1

**Status: proposed for human approval, 16 December 2026.** Prepared as Gate 0 review evidence. Does not authorise implementation; P02+ start only after Gate 0 is explicitly accepted (issue #15) and any conditions are resolved. Synthetic data only until Gate R.

## 1. Estimate challenge — the honest position first

The seven-engineering-day timebox is **not credible** for the scope as written for a single engineer, and the documents already hedge ("timebox … not a commitment"). Rough bottom-up sizing:

| Area | Realistic effort (1 engineer) |
|---|---|
| Core domain + repository + schema + migrations | 2d |
| Encrypted persistence, keychain keys, lock (spike de-risked) | 1.5d |
| Owner bootstrap/session + Context Firewall + grants + audit | 2.5d |
| ChatGPT import + staging + review backend | 2d |
| Owner UI (setup/home/space/import/review/agents/audit/settings), accessibility | 3d |
| FTS5 search + queries | 0.5d |
| Export/restore + deletion ledger + retention jobs | 1.5d |
| MCP bridge + 4 tools + two-client validation | 1.5d |
| Security evidence, CI, SBOM, negative-test matrix | 1.5d |
| E2E synthetic demo + docs + recall harness | 1d |
| **Total** | **~18.5 engineering days** |

Confidence: moderate (±30%). The spike retired the two scariest unknowns (SQLCipher, keychain), but UI scope, the negative-test matrix, and two-client validation are where estimates slip.

**Recommended options — choose at Gate 0:**

- **Option A (recommended):** two-sprint plan, ~15 engineering days, all security controls intact. Descope: FTS5 only (no extra keyword engine), single-page-agentable UI rather than full dashboard polish, recall harness minimal.
- **Option B:** ~10 days, hard descope — plus: one real external client + one SDK reference client (owner must accept it as "independent"), reduced spaces defaults, no audit viewer (query API only), export without managed-backup subsystem (ledger deferred — **must not** reduce deletion controls, only the backup half).
- **Option C:** keep the 7-day clock but treat it as a first milestone (core vault + firewall + import + minimal UI) with a second 7-day block for MCP/export/demo. Same total; the 7-day figure survives only as marketing.

Never descope: encryption/key custody, Firewall default-deny, provenance/verification separation, deletion semantics, audit, Gate R evidence. If the clock is exhausted, cut UI breadth and client count — per the brief's own rule.

## 2. Implementation sequence and work packages

Critical path is roughly linear for a solo engineer; parallelisable pairs noted. WP-0 items are Gate 0 pre-work already permitted (spikes + P01 hardening).

| WP | Content | Deliverable | Effort | Confidence | Depends on |
|---|---|---|---|---|---|
| WP-0a Spikes (done) | SQLCipher/keychain/age verification | Evidence in ADR-REVIEW | — | — | — |
| WP-0b P01 legacy | Path-traversal fix, arg validation, real tests, untrack node_modules/build, `.gitignore`, engine/SDK floors, licence question to owner | Hardened legacy, clean repo | 1.5d | High | Can run now, parallel with Gate 0 |
| WP-0c Packaging spike | Loopback+browser vs packaged shell; bootstrap/auth decision (feeds ADR-016) | Decision record | 0.5–1d | Medium | Pre-gate allowed |
| WP-1 Foundations | Module layout, strict TS, zod schemas, context schema v1 + JSON Schema 2020-12 publication, migration runner | `packages/core` skeleton, schema validator | 1d | High | Gate 0 |
| WP-2 Domain core | Typed repository (spaces/items/revisions/sources/proposals/grants/audit/tombstones), mutation outcomes, revision preconditions, tombstone semantics | Domain lib + in-memory adapter + seam tests (stale revision, delete/restore, dispute) | 2d | High | WP-1 |
| WP-3 Encrypted persistence | SQLCipher adapter (raw-hex key, `cipher_version` assert, WAL/temp verify), keychain key ops, lock/unlock, private-dir permissions | Working encrypted vault + lock | 1.5d | High | WP-0b, WP-2 |
| WP-4 Auth + Firewall | Owner bootstrap/session (per WP-0c decision), CSRF/Host-Origin, per-agent scoped hashed credentials, grant store, policy engine + fail-closed audit | Policy service + denial matrix | 2.5d | Medium-High | WP-2/3 |
| WP-5 Import + review | ChatGPT `conversations.json` bounded parser (active branch, cycles, size/depth), staging purge ≤24h, preview/select/redact, proposals → owner approval | Import pipeline + review API | 2d | Medium-High | WP-2/3/4 |
| WP-6 Search | FTS5 index in encrypted DB, response budgets, labelled-query harness | Search + recall eval | 0.5–1d | High | WP-3 |
| WP-7 Owner UI | Setup/lock/home/spaces/import/review/agents/audit/settings/export screens; accessibility (WCAG 2.2 AA target); locked/empty/error/conflict states | Local web UI | 3d | Medium | WP-4/5/6 |
| WP-8 Export/restore + lifecycle | PCF JSON export (opt-in plaintext warning), age encrypted archive, restore-to-clean-profile (pending/private, no grants), deletion ledger + quarantined restore, retention sweep | Exit/restore verified | 1.5d | Medium | WP-2/3 |
| WP-9 MCP bridge | stdio bridge, scoped credential from keychain/config, `list_spaces/search_context/get_context/propose_context` via Firewall, untrusted-data framing | Bridge + two-client validation | 1.5d | Medium | WP-4 |
| WP-10 Security evidence + CI | Negative-test matrix end-to-end, canary inspections (db/WAL/temp/logs/backups), egress test, dep/secret scan, SBOM, licence gate, DPIA update | CI green + evidence pack | 1.5d | Medium | all |
| WP-11 Synthetic demo | Scripted two-client demo, 20 labelled queries → 80% top-5, export/restore drill, Gate R evidence pack | Demo + Gate R submission | 1d | Medium | WP-7/9/10 |

**Parallelisation:** WP-0b ∥ Gate 0 review ∥ WP-0c. Post-gate: (WP-5 ∥ WP-7 partially), (WP-8 ∥ WP-9), (WP-10 continuous ∥ everything). A second engineer could parallelise WP-7 against WP-5/8/9 and bring total calendar time to ~10–12d.

**Critical path:** WP-1 → WP-2 → WP-3 → WP-4 → {WP-7 or WP-9} → WP-10 → WP-11 → Gate R review.

## 3. Test strategy

- **Unit:** domain rules, classification/verification logic, grant evaluation, parser bounds, tombstone/ledger logic.
- **Integration:** repository over real SQLCipher (temp dirs); Firewall over both transports (owner HTTP + agent bridge) with identical deny semantics — the parity test is the acceptance criteria's core.
- **Negative/security matrix:** every CONTEXT-FIREWALL acceptance-matrix row must be an executable test (unknown token, wrong vault/operation/ID/space, expired/revoked grant, locked vault, unvalidated/private/restricted/sensitive item, cross-ID and count inference, malformed/oversized input, injected text, audit-failure → deny).
- **Lifecycle:** fake-clock expiry; delete → index/derivative/orphan-source inspection; stale-backup quarantine; restore in clean offline profile; wrong-key/tamper failures.
- **Egress:** run vault with network blocked; assert zero outbound in create/search/lock/export (O1).
- **Supply chain:** clean-clone install from lockfile; `npm audit`/OSV; gitleaks; licence allowlist gate; SBOM (CycloneDX).
- **E2E:** scripted demo; labelled recall set authored **before** implementation begins (guards R-metric gaming).
- **Spike discipline:** all spikes disposable in `/tmp` with synthetic data — as done here.

## 4. Security and data-protection acceptance criteria

Same as ACCEPTANCE-CRITERIA.md matrix — held as the contract — plus the amendments recommended in ADR-REVIEW (sensitivity-flag field names, tombstone minimality, audit-failure degraded mode, bootstrap spec). Nothing may be marked done without linked test evidence per principle ID (O1–O3/D1–D4/S1–S4).

## 5. CI/CD and development environment

- CI (GitHub Actions): lint/typecheck/unit/integration on macOS runner with Xcode CLT (source-build binding); negative-test job; SBOM + scans; licence gate; egress test (network-namespace or sandboxed run). No real data in CI artefacts/logs.
- Dev env: Node ≥24 LTS pinned (`.nvmrc`/`engines`), npm ≥10, lockfile committed; `node_modules`/`build`/context-data untracked; macOS 14+ target host; no Docker requirement for runtime (CI-only if useful).
- Version pinning policy: dep floor raise (SDK ^1.32.x, TS 5.x, React 19 if UI reuses landing stack); avoid versions <7 days old.

## 6. Documentation requirements

- Per-PR: linked ADRs + principle IDs, data-flow deltas, custody/key-exposure statement, test evidence, screenshots (synthetic only).
- Update: DPIA (actual flows at Gate R), threat model (new rows per ADR-REVIEW amendments), OPERATIONS doc (install/run/backup/restore/uninstall), SECURITY contact, schema v1 spec + examples.
- ADR-016 decision record once packaging is resolved; statuses updated only on owner approval.

## 7. Definition of done (per work package)

Code + tests merged to `pcf-personal/mvp` via PR; all acceptance-matrix rows mapped; no real data/secrets; negative tests demonstrably fail-closed; docs updated; reviewer sign-off where security/privacy-sensitive. Feature flags for anything partial — never a half-enforced control presented as done.

## 8. Gate R — real-data release requirements (restate + sharpen)

All ACCEPTANCE-CRITERIA Gate R items, plus: recorded household-vs-controller determination and lawful basis; named privacy+security reviewers (at least one independent of delivery); actual two-client demo evidence with versions; deletion/restore/backup drills; key-loss UX verified; incident triage process named; no open critical/high findings. **Then a human signs. Not before.**

## 9. Backlog revision proposals

| Issue | Proposal |
|---|---|
| #15 Gate 0 | Retain; add checkbox items: reviewer names recorded; ADR-016 packaging decision; spike evidence linked (this review); ADR amendments applied |
| #6 P01 | Retain; expand scope explicitly: untrack node_modules/build + `.gitignore`, fix F1/F2/F3, engine/SDK floors, licence question |
| #7 P02 | Amend: name validated binding (`@journeyapps/sqlcipher` verified; `better-sqlite3-multiple-ciphers` alternative; `@signalapp/sqlcipher` excluded — AGPL); raw-hex key form; Node ≥24 |
| #8 P03 | Amend: include owner bootstrap/session spec (from WP-0c/ADR-016); audit-failure degraded state; credential-vs-app-identity residual |
| #9 P04 | Retain; add cycle/depth test cases and redaction UX note (already covered — minor) |
| #10 P05 | Amend: descope option B — audit viewer optional; WCAG states list mandatory |
| #11 P06 | Amend: tombstone field spec; managed-backup actor defined; VACUUM/secure_delete verification |
| #12 P07 | Amend: name actual two clients after spike; define "independent" acceptance (SDK reference client needs owner sign-off) |
| #13 P08 | Amend: add SBOM + licence gate + egress test + labelled-query harness to CI list |
| #14 P09 | Amend: labelled set authored pre-implementation; record client versions/limitations |
| #16 Future epic | Retain unchanged |
| #17 Holo discovery | Retain; add: CAL legal review gate before any code incorporation; isolated-network requirement |
| **New** | "ADR-016: packaging, distribution and update integrity" — WP-0c spike + decision |
| **New** | "Schema v1 flag fields + validator" — trivial, folds into #7; list as task |

## 10. Immediate next actions (pre-implementation, all permitted now)

1. Owner reads this review; resolves ADR amendments; names reviewers; decides Option A/B/C timebox.
2. Complete WP-0c packaging spike → record ADR-016.
3. Merge P01 hardening PR (independent of Gate 0 acceptance).
4. Name the two demo clients; run the compatibility spike.
5. Then, and only then, accept Gate 0 and start the clock on the chosen timebox.
