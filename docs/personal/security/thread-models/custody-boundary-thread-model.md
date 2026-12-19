---
model_id: custody-boundary
type: platform-wide
status: design-stage
severity_if_failed: Critical
attck_techniques: [T1199, T1530, T1078, T1195.002]
related_adrs: [ADR-001, ADR-003, ADR-010, ADR-011, ADR-013, ADR-016]
related_issues: [15]
---

# Custody boundary thread model: people, risk and consequence

**Type:** platform-wide (design-stage) — models the custody/trust boundary as designed, not a discovered vulnerability.
**Severity if the design fails:** Critical — loss of the custody boundary converts PCF into a custodian, which breaks the charter itself, not just a control.
**Confidence:** design-stage; the "before" story is the rejected hosted/self-hosted custody model, narrated from the alternatives ADR-001 considered — not a demonstrated exploit.
**Scope:** ADR-001 (ownership & custody) with ADR-003 (host boundary), ADR-010/011/013 (future custody contracts) and ADR-016 (supply chain) as shaping decisions. Standing reference: ../../THREAT-MODEL.md. Sibling model: [vault-key-custody-thread-model.md](vault-key-custody-thread-model.md) — that model covers *the key*; this one covers *who can reach the data at all*.

## The risk in plain English

- The company that makes the software holds your data — then gets breached, subpoenaed, acquired, or changes its terms.
- An employee at the hosting company can open customer databases; yours is one of thousands, all exposed at once.
- Your account is suspended, the company folds, or pricing changes — and your context is trapped or deleted with it.
- Someone else who uses your Mac — family, a flatmate, a work profile — can open the vault app.
- The app auto-updates one day to a version that quietly phones your context home.
- An AI provider you connect doesn't just use what you share — it keeps it, trains on it, or leaks it.

## Executive brief

- **Issue:** personal context is only "yours" if nobody else can reach it without you. The default industry architecture — vendor-hosted database — makes the vendor a custodian: readable by operators, exposed to legal compulsion, and a single breach away from bulk disclosure of every user at once.
- **Affected people:** the vault owner; anyone their context mentions; and every other user, since a custodial breach is a platform event, not a personal one.
- **Consequence:** custody failure is categorical — one subpoena, insider or breach exposes the entire user base's most sensitive data, and the owner may never learn it happened. Vendor failure or policy change can also destroy or strand the data entirely.
- **Fix (design):** the vault lives only on the owner's device, under the owner's OS account, with owner-held keys. Wundr is software author, not custodian — it holds no runtime access, no keys, no escrow, no telemetry. Disclosure leaves only through owner-approved, minimal, audited egress. Supply-chain trust is reduced to source-built code with no auto-update in v0.1 (ADR-016).

## Interaction view

```mermaid
sequenceDiagram
  autonumber
  actor O as Owner
  participant D as Owner's device<br/>(vault + keys + Firewall)
  actor C as AI client (owner-chosen)
  actor P as AI provider
  actor W as Wundr Space
  actor L as Legal compulsion
  actor I as Malicious insider<br/>@ any provider
  actor U as Other OS user<br/>(shared machine)

  O->>D: own, unlock, use
  C->>D: scoped request via bridge
  D-->>C: owner-approved minimal items
  C->>P: disclosed text only (owner grant)
  W--xD: no runtime path —<br/>authors source, never executes<br/>against owner data

  Note over L,I: compelled / insider paths — same test
  L->>W: subpoena: produce user context
  W-->>L: nothing exists to produce —<br/>no data, no keys, no escrow
  I->>W: read customer databases
  W-->>I: no customer database exists
  U->>D: open vault app / keychain
  D-->>U: denied — owner OS account,<br/>keychain ACL, lock
  Note over P: disclosed text is P's to keep —<br/>outside the boundary, disclosed as such
```

## Executive summary flowchart

```mermaid
flowchart TB
  classDef actor fill:#dceeff,stroke:#357
  classDef risk fill:#ffdcdc,stroke:#a33
  classDef safe fill:#dff5df,stroke:#383
  classDef neutral fill:#fff3cd,stroke:#960

  O(["Owner"]):::actor -->|"sole operator + keyholder"| J["Local custody:<br/>data, keys, grants, audit<br/>all on owner device"]:::safe
  subgraph PATHS["Custody attacks — and the boundary's answer"]
    B1["Breach the vendor"]:::risk -->|"no user data held"| G1[["Stopped — breach<br/>yields nothing"]]:::safe
    B2["Subpoena / compel the vendor"]:::risk -->|"nothing to compel —<br/>no custody"| G2[["Stopped — compulsion<br/>redirects to owner"]]:::safe
    B3["Insider reads customer DBs"]:::risk -->|"no customer DB exists"| G3[["Stopped — nothing<br/>to be insider to"]]:::safe
    B4["Lock out / terminate account"]:::risk -->|"no account exists;<br/>open export anyway"| G4[["Stopped — exit is<br/>always possible"]]:::safe
    B5["Other OS user on shared Mac"]:::risk -->|"OS account boundary +<br/>keychain ACL + lock"| G5[["Stopped — shared host<br/>is outside custody"]]:::safe
    B6["Push trojanised update"]:::risk -->|"source-built v0.1,<br/>no auto-update, signed<br/>manual distribution"| G6[["Contained — but not<br/>eliminated: residual"]]:::neutral
    B7["Provider keeps disclosed text"]:::risk -->|"minimised, audited,<br/>owner-approved only"| G7[["Accepted residual —<br/>honestly disclosed"]]:::neutral
  end
```

## Before: the vulnerable story (rejected custody model)

The architecture ADR-001 rejected — Wundr-hosted (or self-hosted) custodial storage:

```mermaid
flowchart LR
  U["Thousands of owners'<br/>context"] --> DB[("Vendor-hosted database<br/>operator-readable")]
  DB --> R1["Breach → every user's<br/>context at once"]
  DB --> R2["Subpoena → vendor<br/>compelled to produce"]
  DB --> R3["Insider → silent browsing<br/>of customer lives"]
  DB --> R4["Shutdown / suspension /<br/>price change → hostage or loss"]
```

**Human consequences before the fix:**
- A single point of failure holds the most sensitive data of every user simultaneously.
- The owner cannot consent to each disclosure — access happens under the platform's authority, not theirs.
- Exit is conditional on the vendor's goodwill and continued operation.
- Legal compulsion lands on a party who will comply rather than on the only party who can refuse — the owner.

## After: the protected story

```mermaid
flowchart TB
  A["Adversary of any kind wants<br/>owner's context"] --> Q1{"Is there anyone<br/>to go to except<br/>the owner?"}
  Q1 -->|"vendor: holds nothing"| N1["No — Wundr breach/subpoena/<br/>insider yields nothing"]:::ok
  Q1 -->|"provider: holds only<br/>disclosed text"| N2["Partially — minimised<br/>disclosure only"]:::res
  Q1 -->|"device: ciphertext +<br/>keychain + OS account"| N3["Must defeat device layer —<br/>see key-custody model"]:::ok
  Q1 -->|"update channel"| N4["Source-built, no auto-update —<br/>residual: build integrity"]:::res
  classDef ok fill:#dff5df,stroke:#383
  classDef res fill:#fff3cd,stroke:#960
```

## Use-case view

```mermaid
flowchart LR
  subgraph Legit["Legitimate actors"]
    OW["Owner<br/>(sole authority)"]
    CL["Owner-approved agents"]
  end
  subgraph Sys["Custody zone — owner device"]
    V[("Vault + keys + Firewall")]
  end
  subgraph Outside["Outside custody — disclosed only"]
    PV["AI providers<br/>(disclosed text)"]
  end
  subgraph Abuse["Custody attackers"]
    WU["Vendor as attack path<br/>(breach/subpoena/insider)"]
    SH["Shared-host users"]
    SC["Supply-chain attacker"]
  end
  OW --> V
  CL --> V
  V -->|"minimal approved text"| PV
  WU -.->|"blocked: no custodial<br/>leg exists"| V
  SH -.->|"blocked: OS account +<br/>keychain + lock"| V
  SC -.->|"contained: source-built,<br/>no auto-update"| V
```

## What the design prevents

1. **Custodial breach** — there is no aggregation to breach. A Wundr compromise exposes code and maybe metadata about releases; it exposes zero user context because none was ever held.
2. **Custodial compulsion** — legal process served on Wundr returns "no data exists"; compulsion must address the owner directly, where refusal, jurisdiction and notice actually mean something.
3. **Insider browsing** — no operator console, admin account or support tool can open a vault; there is nothing to be an insider *to*.
4. **Hostage/stranding risk** — no account to suspend, no service whose shutdown strands data; open-format export means exit never needs vendor cooperation.
5. **Shared-host access** — single-owner OS account plus keychain ACL plus lock keeps co-resident users out (recorded residual: shared-host discipline is environmental, verified at Gate R).
6. **Silent egress** — telemetry is prohibited; the only outbound path is owner-approved disclosure, minimised and audited.
7. **Update-channel capture (partially)** — source-built v0.1 with no auto-update removes the silent-payload channel; manual distribution is signed, and full packaging integrity is owed to ADR-016 pre-Gate R.

## MITRE ATT&CK mapping

Custody risk is partly non-adversarial — legal compulsion, vendor insolvency and insider curiosity aren't ATT&CK techniques, and the table below says so rather than forcing a mapping. Where adversary behaviour is involved, the chain maps cleanly.

### Exploit chain mapping

| Stage | Tactic | Technique | Why it applies |
|---|---|---|---|
| Abuse the trust relationship | [Initial Access](https://attack.mitre.org/tactics/TA0001/) | [T1199 Trusted Relationship](https://attack.mitre.org/techniques/T1199/) | In the rejected model, the vendor relationship is itself the access path — operators, support tooling and integrations all ride legitimate trust. |
| Collect hosted data | [Collection](https://attack.mitre.org/tactics/TA0009/) | [T1530 Data from Cloud Storage Object](https://attack.mitre.org/techniques/T1530/) | A hosted vault is a cloud object an attacker, insider or compellable party can collect; PCF removes the object — and keeps future sync objects opaque ciphertext. |
| Use legitimate access | [Initial Access](https://attack.mitre.org/tactics/TA0001/) | [T1078 Valid Accounts](https://attack.mitre.org/techniques/T1078/) | Covers both insider/operator abuse of the hosted model and a co-resident user on a shared Mac — both are "valid" access being misused; the design removes the first and walls off the second. |
| Trojanise the supply chain | [Initial Access](https://attack.mitre.org/tactics/TA0001/) | [T1195.002 Compromise Software Supply Chain](https://attack.mitre.org/techniques/T1195/002/) | The one residual adversarial path that survives custody: a malicious build/update reaches the device even though no network custody does. ADR-016 exists because of exactly this. |

### Mitigation mapping

| Technique | Mitigation applied |
|---|---|
| T1199 | The relationship carries no data leg: Wundr has no runtime access, keys, escrow or telemetry (ADR-001). Trust is limited to source authorship, narrowed further by source-built v0.1 (ADR-016). |
| T1530 | No cloud object exists in v0.1; future sync objects are opaque ciphertext under owner-held keys (ADR-010–012) with a separate gate before any such capability ships. |
| T1078 | No operator/support/admin account can reach vault contents — there is no valid account with that power. Shared-host users are excluded by the OS account boundary + keychain ACL + lock (ADR-003). |
| T1195.002 | Source-built loopback, no auto-update, signed manual distribution, lockfiles/SBOM/dependency scanning (ADR-016; threat register row "Malicious dependency/update"). Residual: reproducible builds not yet required — recorded. |

No new ATT&CK detections or tooling are introduced by this model — it is for traceability and cross-referencing, not a claim of detective controls.

## Residual risk

- **Supply-chain trust in Wundr-published source** — reduced (source-built, no auto-update, signed distribution) but not eliminated; reproducible-build verification is deferred to packaged-shell evaluation before Gate R (ADR-016).
- **Provider-side custody of disclosed text** — disclosure is minimised, granted and audited, but retention is the recipient's; the boundary can only control what crosses it.
- **Shared-host discipline** — the single-owner-account boundary is environmental; it depends on the owner actually using a dedicated account.
- **Owner as single point of failure** — custody concentrates loss risk too: device + passphrase loss is unrecoverable by design (see key-custody model). The same design that prevents compulsion prevents rescue.

## Related decisions and findings

- [ADR-001](../../adr/001-ownership-custody.md) — the decision this model narrates (includes the rejected-mode diagram)
- [ADR-003](../../adr/003-data-flows-boundaries.md) — shared-host and session boundaries
- [ADR-010/011](../../adr/010-sync-interoperability.md), [013](../../adr/013-remote-disclosure.md) — the future states this boundary must survive
- [ADR-016](../../adr/016-runtime-packaging-update.md) — the supply-chain leg of custody
- [vault-key-custody-thread-model.md](vault-key-custody-thread-model.md) — sibling model: *the key* vs *who can reach the data*
- [THREAT-MODEL.md](../../THREAT-MODEL.md) — standing register
- [Issue #15](https://github.com/Wundr-Space/portable-context-framework/issues/15) — Gate 0 tracking

## Human-centred interpretation

Custody decides who can say yes when someone powerful asks. In the hosted model, the honest answer to "who could hand over my data?" is: the vendor, their hosting provider, anyone who breaches them, and anyone who can compel them — none of whom will ever tell you it happened. In this design the answer is: you, or someone who physically defeats your laptop and your OS login and your keychain. That is a threat model a person can actually reason about — and it means a breach of the *company* is a headline about code, not a violation of ten thousand private lives at once.

## Summary

**Before:** a custodial vault makes the vendor the real owner — readable, compellable, breachable, and capable of taking everyone's data down with it.
**After:** custody means there is no "everyone" — only individual owners, each holding their own keys behind their own OS login, with the vendor holding nothing worth stealing or seizing.
**Why it matters:** every other control in this architecture — encryption, firewall, audit — only protects data from the people it was designed to exclude; custody is what decides who *isn't* excluded by default.
