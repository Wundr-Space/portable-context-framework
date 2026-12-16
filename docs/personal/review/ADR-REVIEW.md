# Independent ADR review — PCF Personal Gate 0

**Status: independent review for human decision, 16 December 2026.** Reviewer: Principal Architect / Technical Assurance review (automated assistant acting under instruction). This document makes **recommendations only**. It does not accept, reject or formally record any ADR; per ADR-009, acceptance requires named product owner and reviewer sign-off recorded in each ADR's decision record. No implementation is authorised by this review.

Evidence basis: full read of `pcf-personal/mvp` HEAD (`eba329b`), all 15 ADRs, charter, design principles, supporting specs and issues #6–#17; disposable local feasibility spikes on macOS (Node v22.23.4) with synthetic data only; upstream documentation and registry data checked 16 December 2026. Items labelled **[verified]** were observed or checked against upstream sources; items labelled **[assumption]** are reasoned but untested.

## Verdict summary

| ADR | Recommendation | Key condition |
|---|---|---|
| 001 Ownership & custody | **Accept** | Document multi-user host boundary and supply-chain trust in custody map |
| 002 Encryption & keys | **Accept with Conditions** | Binding selection, key form, memory limits, AGPL exclusion |
| 003 Data flows & boundaries | **Accept with Conditions** | Decide packaged shell vs loopback+browser; disclose same-host boundary; spec bootstrap |
| 004 Threat model | **Accept** | Extend register for update channel and same-host actors |
| 005 DPIA & governance | **Accept** | Name privacy reviewer before gate closes |
| 006 Classification & provenance | **Accept with Conditions** | Name sensitivity-flag fields; record flag-reliance residual |
| 007 Deletion & portability | **Accept with Conditions** | Tombstone contents, backup scheduler owner, SQLCipher deletion semantics |
| 008 Agent disclosure / Firewall | **Accept** | Record credential-identifies-pipe-not-app residual |
| 009 Residual risk & change control | **Accept** | — |
| 010 Encrypted multi-device sync | **Accept with Conditions** | Pin seam-test scope; record conflict-policy decision point |
| 011 Device identity & recovery | **Accept** | HPKE noted as component only — correct |
| 012 Storage provider abstraction | **Accept** | — |
| 013 Remote MCP & disclosure | **Accept with Conditions** | Record device-mediated delivery mechanism as open question; pin spec revision |
| 014 Sovereign infrastructure / nodes | **Accept** | — |
| 015 Decentralised networking / Holochain | **Accept with Conditions** | CAL licence legal review; pin discovery versions |

Overall: no ADR recommended for rejection. The set is unusually disciplined about its own limits; the main gaps are one missing architectural decision (runtime packaging/update — proposed ADR-016 below), unspecified owner-authentication bootstrap, and stale dependency floors in the legacy package.

## Verified technology findings (spike evidence)

Disposable spike in `/tmp`, synthetic canaries only, macOS host, Node v22.23.4 — nothing persisted into the repository:

| Claim tested | Result |
|---|---|
| SQLCipher usable from Node on macOS | **[verified]** `@journeyapps/sqlcipher` 6.0.0 installed via source build (~2 min, node-gyp toolchain required, no prebuilds). `PRAGMA cipher_version` → `4.14.0 community` — real SQLCipher, not plain SQLite |
| FTS5 inside encrypted DB | **[verified]** `CREATE VIRTUAL TABLE … USING fts5` and `MATCH` queries work under SQLCipher 4.14.0; validates "FTS if supported inside encrypted DB" |
| WAL/temp confidentiality | **[verified]** plaintext canary absent from `.db` and `-wal` files after WAL-mode writes; wrong-key open fails `SQLITE_NOTADB` (fail-closed) |
| macOS Keychain from Node | **[verified]** `@napi-rs/keyring` 2.1.x: set/get/delete round-trip works. Quirk: same `Entry` instance returned a stale value immediately after `deletePassword()`; a fresh handle confirmed deletion. Use fresh handles / re-verify in implementation |
| age passphrase archive | **[verified]** `age-encryption` (typage) 0.3.1: passphrase round-trip OK, ciphertext contains no canary, wrong passphrase denied. BSD-3-Clause, noble-only deps, SLSA provenance, ~150k+/wk downloads |
| Maintained keychain successor | **[verified]** `keytar` is archived; `@napi-rs/keyring` (keyring-rs via N-API, MIT, 12 prebuild targets) is the maintained successor |
| Licensing landmine | **[verified]** `@signalapp/sqlcipher` 4.2.0 is **AGPL-3.0-only** — do not adopt for an Apache-2.0 product. `better-sqlite3-multiple-ciphers` 13.2.0 is MIT and offers a synchronous API with a SQLCipher-compatible mode |
| MCP spec currency | **[verified]** `2026-07-28` is the current MCP specification; stdio transport SHOULD NOT use the HTTP authorisation spec (credentials come from environment). TS SDK latest 1.32.2; repo declares `^1.0.4`, has 1.24.3 installed |
| Node LTS | **[verified]** Node 22 = Maintenance LTS (EOL 2027-04); Node 24 = Maintenance LTS (EOL 2028-04); Node 26 = Active LTS. `engines: ">=18"` in legacy package is stale — Node 18 is EOL |
| Holochain | **[verified]** 0.7.2 is latest stable (released 2026-12-03), 0.8.0-dev in flight; crates.io licence CAL-1.0 — ADR-015's citations and caution are accurate |
| Platform limits | **[verified]** `@journeyapps/sqlcipher` v6 dropped Windows and prebuild publishing — macOS/Linux source-build only. Fine for a Mac-first v0.1; affects future portability and CI (needs native toolchain) |

---

## ADR-001 — Ownership and custody

**Recommended decision: Accept.**

- **Rationale.** Local-first single-owner installation with no vendor account, licence check or telemetry is the only proposed mode consistent with charter commitment 1 (meaningful custody) and the explicit rejection of Wundr as custodian. The alternatives analysis (hosted Postgres, self-hosted admin-readable server, browser-only) is honest about trade-offs.
- **Alignment.** Directly implements O1–O3. No conflict found.
- **Feasibility.** [verified] Entirely achievable with current tools — verified encrypted store, keychain and archive components all run locally under Node on macOS.
- **Alternatives.** The rejected hosted modes were correctly rejected for the Personal baseline. A packaged desktop shell rather than a browser UI is an implementation-mode question, not a custody change — see ADR-003/016.
- **Dependencies / implications.** Everything else in the design inherits the trusted-host assumption. The custody map must therefore include the **build/update supply chain** (whoever ships the binary can ship plaintext-exfiltrating code) and **other OS users on a shared machine** (loopback is shared per-host, not per-user).
- **Security/data-protection risks.** Trusted-host residual is already disclosed; add explicit treatment of multi-user machines and update trust.
- **Complexity.** Low operational complexity for the pilot (single Mac); support burden real but acceptable.
- **Residual risks / unresolved.** Compromised endpoint (accepted, disclosed); unsigned-process keychain trust granularity on macOS [assumption: needs a short verification task].
- **Amendments.** Add to custody map: (a) loopback service reachable by other local OS users unless further isolated; (b) Wundr build/update channel is a trusted component — record update mechanism and signature verification (links to proposed ADR-016); (c) state that "owner-controlled device" for v0.1 assumes a single-owner OS account on a personally controlled Mac.

## ADR-002 — Encryption and key management

**Recommended decision: Accept with Conditions.**

- **Rationale.** Encrypted whole-database plus OS-held random key and a separately protected recovery archive is the proportionate control set for the stated threats (lost device, copied files, index/backup leakage). "No custom crypto" and "no plaintext fallback; reopen the ADR" are exactly right.
- **Alignment.** Implements S1 and supports O1 (no escrow). Correctly refuses crypto-erasure guarantees.
- **Feasibility.** [verified] by spike: `@journeyapps/sqlcipher` 6.0.0 (BSD-3) works on the target platform with FTS5 inside the encrypted store; WAL is encrypted; wrong key fails closed. `age-encryption` 0.3.1 (BSD-3) provides the documented age passphrase format. `@napi-rs/keyring` (MIT) provides macOS Keychain access — keytar is archived and should not be used.
- **Alternatives.** `better-sqlite3-multiple-ciphers` (MIT, synchronous API, SQLCipher-compatible mode) is a legitimate alternative — arguably better ergonomics than the node-sqlite3-style async API; `@signalapp/sqlcipher` must be excluded on licence grounds (AGPL-3.0-only). Fallback if all SQLCipher bindings fail: reopen ADR, do not fall back to plaintext or file-level encryption.
- **Dependencies.** Binding choice affects CI (source-build toolchain on macOS runners) and packaging; keychain access semantics interact with packaging/signing identity (ADR-016).
- **Security/data-protection risks.** (a) `PRAGMA key` must use raw-hex form (`x'…'`), never passphrase string interpolation — spike used passphrase form for convenience; production must not put key material in SQL text where it can appear in logs/error messages. (b) JavaScript cannot reliably zero memory — "clear in-process keys/caches as feasible" is correctly hedged; record as residual. (c) Keychain items written by unsigned Node processes have weaker ACL trust than signed-app items [assumption — verify in packaging spike]. (d) iCloud Keychain sync is not enabled for generic-password items by default [verified via keyring-rs behaviour]; re-check if implementation changes store types.
- **Complexity.** Moderate; the spike retired the biggest unknown (does a viable binding exist at all).
- **Residual risks / unresolved.** Unlocked-host compromise; memory remanence; lost key + recovery secret = permanent loss (accepted, must be surfaced in setup UX); Windows unsupported by journeyapps v6 (acceptable for Mac-first; record for portability).
- **Amendments.** (1) Record the spike result and the binding shortlist (`@journeyapps/sqlcipher` verified; `better-sqlite3-multiple-ciphers` as alternative candidate; `@signalapp/sqlcipher` excluded — AGPL). (2) Mandate raw-hex key form and `cipher_version` assertion at startup (matches acceptance criterion S1). (3) Pin Node to a supported LTS (`>=24`); the legacy `>=18` floor is stale. (4) Name `@napi-rs/keyring` (or platform-native equivalent under ADR-016) as the credential-store mechanism; document the stale-read-after-delete quirk. (5) State explicitly that JS memory cannot be securely zeroed.

## ADR-003 — Data flows and runtime trust boundaries

**Recommended decision: Accept with Conditions.**

- **Rationale.** Local service + loopback UI + stdio MCP bridge with per-installation scoped credentials is a conventional, defensible shape. Rejecting remote Streamable HTTP/OAuth, direct file access and token passthrough for v0.1 is correct. The required hardening list (strict Host/Origin, missing-Origin handling, CSRF, no wildcard CORS, loopback bind, no privileged unauthenticated endpoints) covers the known loopback attack classes including DNS rebinding.
- **Alignment.** Implements S1/S2 boundaries; keeps disclosure owner-mediated (D1).
- **Feasibility.** [verified] stdio transport is the right choice — the current MCP spec (2026-07-28) says stdio servers take credentials from environment/config, matching this design. Local MCP clients with stdio support exist (Claude Desktop, Windsurf/Devin-class clients, Cursor, SDK reference clients). "Two independent compatible clients" is plausible but unproven — the pre-gate spike must name actual clients and versions.
- **Alternatives.** A packaged shell (Tauri/Electron webview or menubar app) would eliminate the browser-to-loopback attack surface (malicious origins, rebinding, other-user access) at the cost of packaging/signing/notarisation work — this is the single largest open architectural choice and is currently implicit, not decided. A CLI-only UI is possible but hurts usability goals. Neither changes the trust model; both are compatible with the ADR if conditions are met.
- **Dependencies.** Packaging decision (ADR-016); MCP bridge credential storage (ADR-002 keychain); the "secure one-time setup/owner authentication using established OS/session mechanism" is referenced but **not specified anywhere** — this must be designed (e.g., one-time setup credential in the private directory exchanged for an HttpOnly SameSite session; or packaged-app OS-mediated unlock).
- **Security/data-protection risks.** (a) Loopback is shared by all local OS users — on a multi-user machine a different local user or any same-user process can reach the port; session credential mitigates, but the boundary is coarser than "owner only". (b) Malicious web origins can POST to localhost — mitigations specified are adequate if implemented and tested (exact Origin allowlist, reject missing Origin on state-changing requests, CSRF token, `Host` header exact match). (c) The bridge credential authenticates a pipe, not an attested client application — any local process holding it can impersonate the bridge.
- **Complexity.** Moderate; the browser-loopback combination carries more test burden than it appears to at first read.
- **Residual risks / unresolved.** Same-user malware can circumvent local controls (disclosed); bootstrap mechanism unspecified; two-client compatibility unverified.
- **Amendments.** (1) Explicitly record the UI form-factor decision or defer it to proposed ADR-016 — do not leave "local browser UI" as an undocumented choice. (2) Disclose the multi-user-host boundary in threat model and UX. (3) Specify the one-time bootstrap and session issuance (v1 can be: random setup secret in private dir → session cookie; no passphrase requirement for v0.1 provided OS account is the trust anchor — decide explicitly). (4) Name the two target clients after the compatibility spike; a minimal SDK reference client may count as one of two only if the product owner accepts it as "independent". (5) Define unlock/lock semantics: what "locked" means for in-flight sessions and bridge calls.

## ADR-004 — Threat model and secure-by-design testing

**Recommended decision: Accept.**

- **Rationale.** STRIDE-plus-harms register with abuse cases mapped to test IDs and a fail-closed policy is the right engineering gate. Treating model output and imported text as untrusted data is correct.
- **Alignment.** Implements the S-series approach; D4's "no personal data in engineering artefacts" is embedded.
- **Feasibility.** Standard practice; no unusual dependencies.
- **Alternatives.** Checklist-only or post-hoc pen test were correctly rejected. LINDDUN-style privacy threat modelling could complement STRIDE for the DPIA at Gate R — optional, not required.
- **Dependencies.** All implementation issues feed evidence back to this register.
- **Risks.** Register is strong for the v0.1 boundary; gaps: (a) update/distribution channel trust (listed generically under "malicious dependency/update" but no update mechanism exists yet — ADR-016); (b) same-host non-owner OS users (see ADR-003); (c) screen/shoulder/OS-screenshot leakage — out of scope but should be a named exclusion.
- **Complexity.** Continuous cost; the acceptance-matrix tests are the largest recurring burden.
- **Residual risks.** Endpoint compromise and malicious recipient remain external — correctly acknowledged as non-eliminable.
- **Amendments.** Add the three gap rows above; keep L/M/H ratings until tested.

## ADR-005 — DPIA and privacy governance

**Recommended decision: Accept.**

- **Rationale.** DPIA as design-stage governance (not a compliance badge) is the correct posture. The caution on household-exemption applicability for a founder's work context is exactly right — that exemption likely does not cover business use, so role/lawful-basis analysis at Gate R is genuinely required, not paperwork.
- **Alignment.** Implements D4 directly.
- **Feasibility.** Documentary; needs a named privacy reviewer — currently "to be named", which is a gate-exit blocker, not a design flaw.
- **Alternatives.** Screening-only was correctly rejected given anticipated sensitivity.
- **Dependencies.** Gate R evidence; provider/recipient terms review at first real disclosure.
- **Risks.** Third-party and child data appearing incidentally in imports — handled by minimisation/redaction defaults; "product consent is not a GDPR lawful basis" is stated correctly.
- **Complexity.** Proportionate.
- **Residual risks.** If the pilot's work context triggers full UK GDPR duties (controller obligations, notices to third parties mentioned in context), effort and possibly legal review increase — record as an open Gate R item.
- **Amendments.** Name the privacy reviewer; add a Gate R checklist item: "household-vs-controller determination recorded with rationale".

## ADR-006 — Classification, provenance and verification

**Recommended decision: Accept with Conditions.**

- **Rationale.** Separating assertion origin, verification, lifecycle and sensitivity — with default-closed import/proposal states — is the strongest single design choice in the set for epistemic integrity (D2). Refusing automatic inference/approval and provider-side classifiers is correct.
- **Alignment.** Directly implements D2; supports S2 eligibility rules.
- **Feasibility.** Schema is implementable now. One spec gap: CONTEXT-SCHEMA says "explicit flags for special-category, third-party confidential, child-sensitive or secret data" but **does not name the fields** — flag names/types must be pinned before P02.
- **Alternatives.** A single truth field and ML classifiers were correctly rejected.
- **Dependencies.** UX review inbox; Firewall eligibility predicate; schema versioning policy (enum extension rules for future kinds/origins).
- **Risks.** The entire sensitive-data blocking guarantee rests on **owner-set flags** — a mislabelled special-category item marked `normal`/`approved`/`owner_confirmed` becomes shareable. The docs hedge ("conservative warnings, not promise perfect detection") but the residual should be stated as a rated risk, not just a caveat.
- **Complexity.** Moderate review friction — acceptable, it is the product's core interaction.
- **Residual risks.** Undetected sensitive content in imports; "confirmed inference is still inference" — well-handled by keeping origin separate from verification.
- **Amendments.** (1) Name the flag fields in CONTEXT-SCHEMA (e.g., `flags: string[]` with defined enum, or named booleans). (2) Rate owner-misclassification as a risk in the DPIA/risk register with owner-facing warnings as the mitigation. (3) Add schema enum-extension/versioning policy (how v1.1 adds kinds/origins without breaking validators).

## ADR-007 — Data lifecycle, erasure and portability

**Recommended decision: Accept with Conditions.**

- **Rationale.** Open versioned JSON for exit plus encrypted-archive default, previewed/validated imports, deletion of derivatives, tombstone ledger with quarantined restore, and disabled-managed-backups-until-verified — this is a genuinely careful lifecycle design. The honest limits (no SSD-erasure or recall claims) are charter-faithful.
- **Alignment.** Implements O2, D3.
- **Feasibility.** All implementable; two spec gaps below. The deletion-ledger-separate-from-snapshot design is the correct way to prevent resurrection and is compatible with the ADR-010 sync contract.
- **Alternatives.** Git-backed history correctly rejected (immutable history + secrets). Per-record crypto-erasure correctly analysed as unassured in a shared-key DB.
- **Dependencies.** ADR-002 (archive encryption — verified feasible); retention job mechanism.
- **Risks.** (a) Tombstone contents unspecified — must be minimal (opaque record ID or salted hash, no plaintext reference). (b) "Managed backups" has no owner — who schedules them? v0.1 should specify app-triggered snapshot on export/major events or an explicit owner action, since no daemon exists. (c) Post-delete space reclamation: `VACUUM`/`PRAGMA secure_delete` semantics under SQLCipher should be verified (ciphertext freelist is already encrypted, so the residual exposure is small — but deletion of index/derivative rows should be demonstrated, and file-shrink behaviour documented).
- **Complexity.** The deletion ledger + quarantine path is the most intricate piece in v0.1 — budget accordingly.
- **Residual risks.** Owner-managed copies irrevocable (disclosed); restored-pending defaults may annoy but are correct.
- **Amendments.** (1) Specify tombstone record fields and minimality. (2) Define what triggers a managed backup and that it stays local/owner-destined. (3) Add acceptance test: post-delete vault file + index inspection for canary, and document VACUUM policy. (4) Label retention periods as pilot-tunable proposals (they already are; keep them consistent across ADR-007, DPIA §5, schema — currently consistent).

## ADR-008 — Agent access and Context Firewall

**Recommended decision: Accept.**

- **Rationale.** One policy path for all transports, candidate-set computed before search/rank/count, response minimisation with byte budgets, expiring scoped credentials, fail-closed audit, proposals as untrusted pending input — this is a competent zero-trust-shaped local design.
- **Alignment.** Implements S2, D1, S4.
- **Feasibility.** Straightforward to implement; the acceptance matrix is comprehensive.
- **Alternatives.** Per-call interactive consent was rejected for friction — the chosen middle path (time-limited grants + preview + revocation) is reasonable for v0.1.
- **Dependencies.** ADR-003 transports; audit store (ADR-007 retention); agent identity custody (ADR-002).
- **Risks.** (a) As noted under ADR-003: the scoped credential identifies the bridge **installation**, not the actual client application — a local process with the token is indistinguishable from the intended client. Acceptable for v0.1 if disclosed as residual. (b) If audit writes fail under load, fail-closed produces denial storms — correct behaviour, but the UX must surface "policy unavailable" rather than appearing broken. (c) Timing/metadata side channels bounded by budgets — partially testable.
- **Complexity.** The Firewall itself is small; the negative-test matrix is the work.
- **Residual risks.** Recipient post-disclosure behaviour out of scope (disclosed); same-user token theft.
- **Amendments.** (1) Record the "credential ≠ attested app identity" residual in the ADR. (2) Specify the degraded-mode behaviour when the audit store is unavailable (deny + owner-visible status). (3) Confirm audit records retain item IDs after item deletion (90-day audit retention vs item deletion) — acceptable since IDs are opaque UUIDs, but state it.

## ADR-009 — Residual risk acceptance and change control

**Recommended decision: Accept.**

- **Rationale.** Two-stage gating (design vs real-data) with named signatories and reopen triggers is proportionate governance. The "P01 + disposable spikes may precede the gate" carve-out is correctly bounded — this review's own spikes conform to it.
- **Alignment.** Implements governance clause of the charter; prevents schedule-pressure erosion.
- **Feasibility.** Process-only.
- **Alternatives.** Single-stage or merge-implied approval correctly rejected.
- **Dependencies.** None beyond reviewer availability — which is itself the main risk (all reviewers currently "to be named").
- **Risks.** Reviewer independence: if product owner = security reviewer = privacy reviewer (plausible for a small org), the gate is weaker than it reads. Recommend at least one independent reviewer, even if external.
- **Complexity.** Low.
- **Residual risks.** Gate fatigue; checkbox-approval — mitigated by evidence-links requirement.
- **Amendments.** Require at least one reviewer independent of the delivery work; record reviewer names before Gate 0 can close (already implied — make it a check item in issue #15).

## ADR-010 — Encrypted multi-device synchronisation

**Recommended decision: Accept with Conditions.**

- **Rationale.** "Cloud as untrusted durability/transport, not a second engine" is the only sync model consistent with custody. The honesty about malicious-server limits (withholding, no freshness proof without trusted checkpoint) is excellent and matches the literature. Rejecting last-write-wins, delete-beats-stale-mutation, and no-synced-agent-credentials are all correct.
- **Alignment.** Extends O1–O3/S1–S3 coherently; explicitly preserves erasure semantics (D3).
- **Feasibility.** As a **forward contract**, sound — it deliberately freezes no wire protocol. The MVP seams (typed repository, stable IDs/revisions, explicit tombstones, in-memory conflict fixtures) are small and verifiable.
- **Alternatives.** File-sync of the SQLite file correctly rejected (corruption + key/ciphertext confusion). CRDT-based automatic merging is implicitly rejected in favour of dispute/quarantine for security-relevant fields — correct for this data, since classification/deletion must never silently merge.
- **Dependencies.** ADR-011 (device identity), ADR-012 (opaque transport), ADR-013 (remote disclosure). The ADR correctly says none of this ships in v0.1.
- **Risks.** The seam abstractions could calcify wrong — the revision/tombstone shape designed now will constrain the future protocol. Mitigate by keeping the seam minimal (outcomes, not wire format) — the ADR already does this.
- **Complexity.** Low for MVP seams; high eventual — correctly deferred.
- **Residual risks.** Offline device staleness is handled by fail-closed agent release while preserving owner offline access — coherent.
- **Amendments.** (1) Make explicit in the MVP contract that seam tests must not add sync code paths or dependencies to the offline run path (partially stated). (2) Name the future decision point: "conflict/merge policy per field class" as a known Gate C input. (3) Confirm schema v1's UUID+revision fields satisfy the seam requirements (they do; record it).

## ADR-011 — Device identity, key distribution and recovery

**Recommended decision: Accept.**

- **Rationale.** Separating device keys, vault content keys, sync keys and user-held recovery — with explicit enrolment ceremonies and no vendor escrow — is the correct custody-preserving identity model. Evaluating HPKE "as a component, not a complete protocol" is exactly the right posture.
- **Alignment.** O1/O3, S1; rejects provider-login-as-decryption explicitly.
- **Feasibility.** Forward contract only; platform keystore verification deferred — appropriate.
- **Alternatives.** Provider escrow and shared static passphrases correctly rejected.
- **Dependencies.** ADR-002 local key handling (verified feasible); future platform work.
- **Risks.** The hard problems (pairing ceremony UX, checkpoint trust, revocation propagation to offline devices) are honestly listed as limits — offline devices can't be instantly revoked, which must stay visible in UX.
- **Complexity.** MVP contract is interface separation only — cheap and right.
- **Residual risks.** Loss of all devices + recovery material = permanent loss (accepted, surfaced to user).
- **Amendments.** None blocking. Optionally note: recovery-material format should be compatible with the age recovery archive to avoid multiplying secrets [assumption — decide at implementation time].

## ADR-012 — Storage provider abstraction

**Recommended decision: Accept.**

- **Rationale.** Replaceable opaque transport with a provider-capability checklist (conditional writes, consistency, pagination, retention, exit) prevents both lock-in and the "provider key = decryption authority" confusion. Rejecting live-SQLite-folder-sync is correct.
- **Alignment.** O2 exit, S1 boundary.
- **Feasibility.** Interface definition only for v0.1 — trivially satisfied by the typed repository seam.
- **Alternatives.** Managed sync first, BYOS later — sensible sequencing.
- **Dependencies.** ADR-010 envelopes, ADR-011 credentials.
- **Risks.** Metadata exposure correctly acknowledged (not anonymity); supplier assessment list is comprehensive.
- **Complexity.** Deferred correctly.
- **Residual risks.** Provider egress from the v0.1 app must stay zero — enforce in CI (egress test exists in acceptance criteria O1).
- **Amendments.** None blocking.

## ADR-013 — Remote MCP and selective disclosure

**Recommended decision: Accept with Conditions.**

- **Rationale.** "Transport is not authority; the Firewall stays on an owner-controlled decrypting endpoint" is the correct unifying rule — it cleanly separates sync availability from disclosure. The mode table (mobile app, device-mediated, owner node, capsule, rejected cloud-readable engine) is well-judged.
- **Alignment.** S2 parity across transports; O1 custody preserved.
- **Feasibility.** Forward contract. [verified] The cited MCP authorisation spec revision (2026-07-28) is current and confirms the PKCE/audience/resource-binding requirements; note that DCR is being displaced by Client ID Metadata Documents — the ADR should pin spec revision rather than assume stability.
- **Alternatives.** Relay-with-plaintext correctly identified as a new trust boundary and rejected.
- **Dependencies.** ADR-008/010/011.
- **Risks.** **Unstated gap**: "device-mediated MCP" requires a delivery channel to the trusted device (outbound WebSocket/SSE from device to a rendezvous point, push notifications, or polling). None is specified — this is the actual hard part and should be recorded as an open design question so nobody believes the hard bit is OAuth.
- **Complexity.** Deferred; the MVP contract (transport-independent Firewall + two local clients demonstrating identical deny semantics) is cheap and valuable.
- **Residual risks.** Availability honest: locked/offline/uncertain → deny.
- **Amendments.** (1) Add the delivery-channel open question explicitly to the ADR's unresolved list. (2) Pin/record the evaluated spec revision and require re-check at implementation. (3) Note that "capsule" expiry governs PCF-mediated release only — already stated, keep.

## ADR-014 — Sovereign infrastructure and personal nodes

**Recommended decision: Accept.**

- **Rationale.** Correctly separates three things often conflated: owner-operated decrypting node (preferred optional future endpoint), opaque third-party sync/relay (different trust model), and hosted decrypting node (rejected by default). The enrolment/unlock/never-silent-keys rules are charter-consistent. Treating HoloPort as one candidate among owner-controlled hardware options — not a commitment — is the right frame.
- **Alignment.** O1 extended to infrastructure; S1 boundary preserved.
- **Feasibility.** Directional only; no claims to verify.
- **Alternatives.** The comparison table (laptop/mini-PC/managed ciphertext/hosted plaintext) is complete.
- **Dependencies.** ADR-010–013; deferred discovery (#17).
- **Risks.** Home-node availability, NAT, theft, headless key storage — all listed. The key sentence — "a node that decrypts is not equivalent to opaque sync" — deserves emphasis in Gate 0 discussion.
- **Complexity.** Deferred.
- **Residual risks.** None new beyond listed.
- **Amendments.** None blocking.

## ADR-015 — Decentralised networking and Holochain interoperability

**Recommended decision: Accept with Conditions.**

- **Rationale.** This is the most carefully-skeptical ADR in the set and correctly so: Holochain's data model (append-style source chains, delete-as-marker, DHT persistence of action metadata for "private" entries) is structurally incompatible with D3 erasure and charter "no immutable personal context history" for context storage — the ADR prohibits exactly the right things (including encrypted envelopes and personal hashes, since a hash of a guessable personal fact is still personal data).
- **Alignment.** D3/D4/S-series protected by explicit prohibition rather than hopeful engineering — the right approach.
- **Feasibility.** [verified] Holochain 0.7.2 is latest stable (3 Dec 2026) with 0.8.0-dev in flight — citation accurate; iOS fix note accurate. Licence is CAL-1.0 (Cryptographic Autonomy License) — correctly flagged, but **CAL is not a routine licence**: its user-data and network-interaction obligations require actual legal review before any code incorporation, including SDK use.
- **Alternatives.** Conventional opaque sync + owner node is preferred first — correct; Holochain must prove material advantage, and the burden of proof is placed on it. Good.
- **Dependencies.** Deferred discovery #17; ADR-012/014.
- **Risks.** Marketing-vs-reality is handled ("verify tested versions and actual integration/support"). Discovery-time risk: even experiment metadata on a live DHT could be linkable — the brief's synthetic-only, isolated-network framing mitigates.
- **Complexity.** Deferred; discovery timeboxed at ≤2 days — realistic for a capability scan, not a verdict.
- **Residual risks.** None for v0.1; the prohibition is categorical.
- **Amendments.** (1) Strengthen the licence clause: CAL-1.0 review required before *any* incorporation, not just prior to product use. (2) Pin discovery versions and record that 0.8 is a moving dev stream — signals API churn. (3) Require isolated-network operation in discovery (no default bootstrap to public Holochain network during experiments).

## Proposed additional ADR

### ADR-016 (proposed): Local runtime packaging, distribution and update integrity

Not covered anywhere in the current set, and it determines real security properties:

- **Decision needed.** Does v0.1 ship as (a) a Node CLI + loopback-served browser UI, (b) a packaged desktop shell (Tauri/Electron-class), or (c) both? This affects the loopback attack surface (ADR-003), Keychain ACL trust (unsigned Node processes vs signed app bundles), and macOS Gatekeeper/notarisation requirements for distribution.
- **Decision needed.** Update/distribution channel: none (rebuild from source), signed releases, brew, or auto-update — each carries different supply-chain trust that ADR-004 only lists generically.
- **Why now.** The custody map (ADR-001), keychain choice (ADR-002) and browser-vs-shell attack surface (ADR-003) cannot be fully verified until this is decided. Recommend a timeboxed spike comparing "strict loopback + browser" vs "packaged shell", then record the ADR.

Secondary candidates folded into amendments rather than new ADRs: owner-auth bootstrap (ADR-003), sensitivity-flag field names (ADR-006), tombstone fields (ADR-007), device-mediated delivery channel (ADR-013).

## Cross-ADR contradictions and omissions

1. **`engines: ">=18"`** in `mcp-server/package.json` vs "supported Node LTS" — Node 18 is EOL (Apr 2025). Fix floor to a supported LTS in P01.
2. **MCP SDK `^1.0.4` floor** vs installed 1.24.3 / latest 1.32.2 — raise the floor; the API has moved.
3. **No owner-authentication bootstrap spec** — referenced by ARCHITECTURE/ADR-003 but defined nowhere.
4. **Sensitivity-flag fields unnamed** in CONTEXT-SCHEMA (ADR-006 amendment).
5. **"Managed backups" actor undefined** — no scheduler exists in the architecture (ADR-007 amendment).
6. **Audit item-ID retention vs deletion** — confirm acceptable (opaque UUIDs; state it) (ADR-008).
7. **Tombstone contents unspecified** (ADR-007).
8. **Device-mediated delivery channel unspecified** (ADR-013).
9. **Recall metric** — "80% top-5 over 20 labelled queries" is cheap to game; require the labelled set to be created before implementation and reviewed, else it measures nothing (issue #14 amendment).
10. **No contradictions found** between ADR-010–015 forward contracts and the v0.1 seams — the documents are unusually self-consistent; the seam requirements (typed repository, stable IDs/revisions, tombstones, transport-independent Firewall) are genuinely minimal and correct.
