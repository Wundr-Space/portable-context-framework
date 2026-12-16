---
model_id: vault-key-custody
type: platform-wide
status: design-stage
severity_if_failed: High
attck_techniques: [T1083, T1005, T1552.001, T1552.004, T1555.001, T1528, T1059, T1041, T1530]
related_adrs: [ADR-001, ADR-002, ADR-003, ADR-008, ADR-016]
related_issues: [15]
---

# Vault key custody thread model: people, risk and consequence

**Type:** platform-wide (design-stage) — models the vault/key trust boundary as designed, not a discovered vulnerability.
**Severity if the design fails:** High — vault key compromise exposes all stored personal context.
**Confidence:** design-stage; the "before" story is the naive baseline PCF is explicitly built to prevent, not a demonstrated exploit. Binding-level claims (SQLCipher encryption, fail-closed wrong key, keychain round-trip) are [verified] by disposable spike, 16 December 2026.
**Scope:** ADR-002 (encryption & key management) with ADR-001 (custody), ADR-003 (bootstrap/lock), ADR-016 (packaging/update integrity) as shaping decisions. Standing reference: ../../THREAT-MODEL.md.

## The risk in plain English

- Someone steals or finds your laptop and tries to read your private context files.
- Malware or another user account on your Mac goes hunting for the vault file or the key that opens it.
- A borrowed or stolen session credential is replayed to pull context without your knowledge.
- Your encrypted backup lands somewhere you didn't intend — does the thief get anything?
- You lose the device *and* the recovery passphrase — is anything recoverable, and who decides?
- An update or a compromised build quietly ships a binary that reads your keychain.

## Executive brief

- **Issue:** a personal context vault is only as strong as where its decryption key lives; keys stored beside data, in config files, or with a vendor make the encryption decorative.
- **Affected people:** the vault owner — whose context may include sensitive personal, health, financial and relationship material — and, indirectly, anyone that context mentions.
- **Consequence:** key or plaintext compromise converts "encrypted at rest" into bulk disclosure of the most sensitive data class the product will ever hold; lost keys convert the same data into permanent loss.
- **Fix (design):** key lives only in the OS keychain, never on disk; the vault is authenticated-encryption SQLCipher at rest including WAL/index; recovery is an owner-held age passphrase archive; wrong keys fail closed; lock tears down the session; no vendor escrow exists anywhere in the design.

## Interaction view

```mermaid
sequenceDiagram
  autonumber
  actor O as Owner
  participant KC as macOS Keychain
  participant S as PCF service
  participant DB as SQLCipher vault file
  participant B as MCP bridge
  actor A as AI client (agent)
  actor T as Thief / malware

  O->>S: Install + first launch
  S->>KC: generate + store vault key
  O->>S: Unlock
  S->>KC: read vault key (owner's login keychain)
  KC-->>S: raw 256-bit key (memory only)
  S->>DB: PRAGMA key (raw hex) + assert cipher_version
  DB-->>S: open OK
  A->>B: scoped request
  B->>S: via Context Firewall
  S-->>A: owner-approved minimal items

  Note over T: abuse paths — same machine or stolen files
  T->>DB: copy vault db/wal files
  DB-->>T: ciphertext only (no key on disk)
  T->>KC: dump keychain
  KC-->>T: denied — locked by OS login + ACL'd to owning app
  T->>B: replay stolen session credential
  B-->>T: denied after lock / fails closed on wrong key (SQLITE_NOTADB)
```

## Executive summary flowchart

```mermaid
flowchart TB
  classDef actor fill:#dceeff,stroke:#357
  classDef risk fill:#ffdcdc,stroke:#a33
  classDef safe fill:#dff5df,stroke:#383
  classDef neutral fill:#f0f0f0,stroke:#666

  O(["Owner"]):::actor -->|install, unlock, use| J["Legitimate journey:<br/>keychain → PRAGMA key →<br/>cipher_version assert → scoped reads"]:::safe
  TH(["Thief / malware / other OS user"]):::actor --> PATHS
  subgraph PATHS["Abuse paths — and the gate that stops each"]
    P1["Copy vault file"]:::risk -->|file is ciphertext| G1[["Stopped — no key on disk"]]:::safe
    P2["Hunt for key file/env/config"]:::risk -->|no key material exists outside keychain| G2[["Stopped — nothing to find"]]:::safe
    P3["Dump keychain"]:::risk -->|keychain locked by OS login;<br/>entry ACL'd to owning app| G3[["Stopped — OS-level gate"]]:::safe
    P4["Replay session credential"]:::risk -->|scoped grants + lock revocation| G4[["Contained — narrow scope, dies at lock"]]:::safe
    P5["Malicious process running<br/>as owner while unlocked"]:::risk -->|no in-process guard possible| G5[["Residual — accepted, disclosed"]]:::neutral
  end
```

## Before: the vulnerable story (naive baseline)

The hypothetical default this design rejects — key and data co-located, as in "plain SQLite + a key in a config file" or disk-encryption-only:

```mermaid
flowchart LR
  T["Attacker obtains files<br/>(theft, sync leak, malware)"] --> F["Finds vault.db +<br/>key in config/env/backup"]
  F --> R["Opens vault offline —<br/>full plaintext, no audit,<br/>no rate limit, undetectable"]
  R --> X["Bulk personal context disclosure"]
```

**Human consequences before the fix:**
- Everything the owner ever stored — including material they marked sensitive — is readable, silently and completely.
- No audit trail exists of the read; the owner cannot even learn that disclosure happened.
- A stolen backup archive is as good as the live vault.
- "Encrypted" marketing gave the owner false confidence to store more sensitive material than they otherwise would.

## After: the protected story

```mermaid
flowchart TB
  T["Attacker obtains vault files"] --> Q1{"Key material on disk,<br/>in config, in backups?"}
  Q1 -->|"no — key only in OS keychain"| STOP1["Cannot open DB:<br/>SQLCipher fails closed"]:::ok
  T2["Attacker tries keychain"] --> Q2{"Login keychain unlocked<br/>+ owning app?"}
  Q2 -->|"no"| STOP2["Denied by OS"]:::ok
  Q2 -.->|"yes — device unlocked,<br/>running as owner"| RES["Residual: read what an<br/>owner-context process can read"]:::res
  T3["Stolen session credential"] --> Q3{"Vault locked or<br/>grant expired?"}
  Q3 -->|"yes"| STOP3["Denied"]:::ok
  Q3 -.->|"no"| LIM["Scoped read only —<br/>firewall, budget, audit"]:::res
  classDef ok fill:#dff5df,stroke:#383
  classDef res fill:#fff3cd,stroke:#960
```

## Use-case view

```mermaid
flowchart LR
  subgraph Legit["Legitimate actors"]
    OW["Owner<br/>(unlock, scope, export, delete)"]
    CL["Owner-approved AI clients<br/>(scoped, audited reads)"]
  end
  subgraph Sys["System — owner device"]
    KC["OS keychain"]
    SVC["PCF service + Firewall"]
    DB[("SQLCipher vault")]
  end
  subgraph Abuse["Abuse actors"]
    THF["File thief<br/>(theft, cloud leak)"]
    MAL["Malware as owner<br/>while unlocked"]
    OUS["Other OS user<br/>(shared machine)"]
  end
  OW --> SVC
  CL --> SVC
  SVC --> KC
  SVC --> DB
  THF -.->|gets ciphertext only| DB
  THF -.->|blocked: locked + ACL| KC
  OUS -.->|blocked: OS account<br/>boundary + keychain ACL| KC
  MAL -.->|RESIDUAL: can read what<br/>unlocked process can| SVC
```

## What the design prevents

1. **File theft yielding plaintext** — vault, WAL, index and temp files are authenticated ciphertext (SQLCipher 4.14.0 verified via `cipher_version`); canary absent from all files [verified]. The DB checks *and fails closed* on a wrong key (`SQLITE_NOTADB`).
2. **Key discovery on the host** — no key material exists in files, env vars, command lines, source or logs (ADR-002 decision text). An attacker searching `~/.ssh`-style locations or config files finds nothing.
3. **Keychain exfiltration by a co-resident user** — the entry is ACL'd to the owning application and sits inside the owner's login keychain; another OS account can't reach it. Caveat: unsigned Node processes give weaker ACL binding than signed bundles — explicitly recorded as residual until ADR-016 packaging is decided.
4. **Replay of a stolen session credential** — credentials are scoped to owner-approved grants and die at lock; they authorise narrow reads, never vault-key or raw-DB access.
5. **Backup leakage** — exports/archives are age-encrypted to an owner-held passphrase; the vault file is never copied plaintext to backup locations.
6. **Vendor-side disclosure** — no escrow exists anywhere: there is no Wundr-held key to subpoena, breach or misuse.
7. **Silent wrong-key or tamper open** — `cipher_version` assert at startup; authenticated page encryption detects tampering rather than returning garbage.

## MITRE ATT&CK mapping

### Exploit chain mapping

| Stage | Tactic | Technique | Why it applies |
|---|---|---|---|
| Locate the vault | [Discovery](https://attack.mitre.org/tactics/TA0007/) | [T1083 File and Directory Discovery](https://attack.mitre.org/techniques/T1083/) | An attacker with host access must first locate the vault db/WAL — the easy step, and the last one that succeeds. |
| Collect the files | [Collection](https://attack.mitre.org/tactics/TA0009/) | [T1005 Data from Local System](https://attack.mitre.org/techniques/T1005/) | Copying the vault file yields only ciphertext; the collection step succeeds but is worthless without the key. |
| Hunt for the key | [Credential Access](https://attack.mitre.org/tactics/TA0006/) | [T1552.001 Credentials in Files](https://attack.mitre.org/techniques/T1552/001/) · [T1552.004 Private Keys](https://attack.mitre.org/techniques/T1552/004/) | The naive baseline fails here — a key in config/env/files is findable. In PCF there is deliberately no key material on the file system to find. |
| Raid the keychain | [Credential Access](https://attack.mitre.org/tactics/TA0006/) | [T1555.001 Keychain](https://attack.mitre.org/techniques/T1555/001/) | `security dump-keychain`-style theft requires the login keychain unlocked and an ACL bypass — a materially higher bar than file copying. |
| Replay a session | [Credential Access](https://attack.mitre.org/tactics/TA0006/) | [T1528 Steal Application Access Token](https://attack.mitre.org/techniques/T1528/) | A stolen bridge session credential grants only the stolen grant's scope and dies at lock — contained, not vault-wide. |
| Run as owner while unlocked | [Execution](https://attack.mitre.org/tactics/TA0002/) | [T1059 Command and Scripting Interpreter](https://attack.mitre.org/techniques/T1059/) | A malicious process in the owner's session can read what the unlocked process can read — the accepted trusted-host residual. |
| Exfiltrate plaintext | [Exfiltration](https://attack.mitre.org/tactics/TA0010/) | [T1041 Exfiltration Over C2 Channel](https://attack.mitre.org/techniques/T1041/) | Generic terminal stage — only reachable if memory-level compromise already succeeded; not a PCF-specific gap. |
| Future: raid sync objects | [Collection](https://attack.mitre.org/tactics/TA0009/) | [T1530 Data from Cloud Storage Object](https://attack.mitre.org/techniques/T1530/) | Anticipates ADR-010/012 encrypted sync — objects are ciphertext, but metadata exposure is flagged for that future review. |

Physical device theft itself does not cleanly map to ATT&CK (it models adversary behaviour, not acquisition mechanics); the closest fit is the T1083 → T1005 → T1555.001 chain above.

### Mitigation mapping

| Technique | Mitigation applied |
|---|---|
| T1552.001 / T1552.004 | Vault key exists only in the OS keychain (ADR-002); zero key material in files, env, command lines, source or logs — the hunting step has no target. |
| T1555.001 | Keychain entry ACL'd to the owning app inside the owner's login keychain; ADR-016 requires this to be re-verified under final packaging — unsigned-node ACL weakness recorded as residual. |
| T1083 / T1005 | SQLCipher authenticated page encryption over db + WAL + index + temp (4.14.0 via `cipher_version`, canary-absent [verified]); collected files are ciphertext. |
| T1528 | Scoped, owner-approved grants (ADR-008) and session teardown at lock (ADR-003); a stolen token is narrow and short-lived. |
| T1530 | Forward contract ADR-010/011/012: opaque ciphertext sync objects, no escrowed keys; metadata minimisation owed to that future review. |
| T1059 (trusted host) | **Residual — not mitigated.** Honestly disclosed in THREAT-MODEL T-05/T-06; mitigations are environmental (single-owner OS account, disk encryption, hygiene) and JS memory non-malleability is stated, not hidden. |

No new ATT&CK detections or tooling are introduced by this model — the mapping is for traceability and cross-referencing, not a claim of detective controls.

## Residual risk

- **Trusted-host compromise while unlocked** (T1059 row above): accepted and disclosed; no software fix exists at this layer.
- **Unsigned-process keychain ACL trust**: weaker binding than a signed app bundle until ADR-016 packaging lands — re-verification owed before Gate R.
- **JS memory non-malleability**: plaintext pages cannot be guaranteed-zeroed; lock relies on connection teardown — stated in ADR-002, not papered over.
- **Recovery-passphrase loss**: unrecoverable by design; the absence of escrow is the point, and the owner must be told so plainly at backup time.

## Related decisions and findings

- [ADR-001](../../adr/001-ownership-custody.md) — custody boundary this boundary lives inside
- [ADR-002](../../adr/002-encryption-key-management.md) — the decision this model narrates
- [ADR-003](../../adr/003-data-flows-boundaries.md) — bootstrap/session/lock semantics for T1528 containment
- [ADR-008](../../adr/008-agent-disclosure.md) — grant scoping for T1528 containment
- [ADR-016](../../adr/016-runtime-packaging-update.md) — supply-chain + packaging dependency for keychain ACL strength
- [THREAT-MODEL.md](../../THREAT-MODEL.md) — the standing threat register (T-05/T-06 host compromise)
- [Issue #15](https://github.com/Wundr-Space/portable-context-framework/issues/15) — Gate 0 tracking

## Human-centred interpretation

What this design protects is not a database — it's the owner's ability to be honest with their own system. People put material into a personal context vault they would never put in a notes app: health worries, money, relationships, things they're still deciding. The custody design means a lost laptop is an inconvenience, not an exposure; a stolen backup is a locked box, not a leak; and no company — including the one that wrote the software — can be compelled, breached or tempted into reading it. The residual risks are stated so the owner can consent to them with open eyes, which is itself part of the protection.

## Summary

**Before:** key beside data meant a stolen file was a stolen life — silent, complete, undetectable.
**After:** key in the OS keychain and authenticated ciphertext at rest means stolen files are dead weight, stolen sessions are narrow and mortal, and the only total-loss scenario is one the owner chose and was warned about.
**Why it matters:** this boundary is the single point where "your data, your keys" is either true or marketing — and it is the foundation every later trust boundary (sync, remote access, sovereign nodes) stands on.
