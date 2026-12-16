# Proposed local-first architecture
Supersedes earlier server-centric PostgreSQL/OIDC/remote MCP proposal as the **recommended** implementation, subject to [Gate 0](GATE-0.md) and the corresponding ADR approvals. No implementation of persistent Personal engine until gate closes.
## Runtime and trust boundaries
```mermaid
flowchart TD
  owner[Owner] --> ui[Local browser UI]
  subgraph Device[Owner-controlled host / trusted OS account]
    ui -->|loopback authenticated session| api[Local Node API / service]
    bridge[Local MCP stdio bridge] -->|individual scoped credential| fw[Context Firewall]
    api --> fw
    fw --> store[(Encrypted SQLite including local index)]
    keys[OS credential store / owner-held recovery] --> store
    store --> export[Local encrypted export]
  end
  client[Independent local-capable AI client] -->|stdio| bridge
  bridge -->|only authorised response| client
  client -->|recipient may retain| model[External AI provider if client uses one]
  export --> backup[Owner-chosen encrypted backup destination]
```
The app/service can decrypt while unlocked; no remote vendor access. OS/admin/malware or compromised build may access plaintext; no promise of E2EE or protection on compromised device. Keys remain in owner custody; owner-chosen encrypted recovery is separate. No external extraction or telemetry. Provider disclosure only after owner grant and appropriate review. No raw conversation or unrestricted source access.

## Layered view — who is who
For readers newer to agent/LLM architectures: the **LLM provider** (e.g. Anthropic, OpenAI) is the model API; the **AI client/agent** (e.g. Claude Desktop, Windsurf, Cursor) is the application the owner chooses to run; the **transport adapter** is a replaceable pipe — it carries requests but grants nothing; the **Context Firewall** is the only authority on what may be disclosed; the **domain service, repository and encrypted vault** hold context under owner-held keys. Everything left of the Firewall is untrusted input.

```mermaid
flowchart LR
  subgraph EXT["Outside PCF — not controlled, not trusted"]
    LLM["LLM provider APIs<br/>(OpenAI · Anthropic · Google · …)<br/>sees only disclosed minimal text"]
    AG["AI clients / agent layer<br/>Claude Desktop · Windsurf · Cursor ·<br/>future remote clients<br/><i>owner-chosen apps; PCF grants access,<br/>does not own them or their model</i>"]
  end
  subgraph EDGE["PCF edge — transport adapters<br/>(replaceable pipes, never authority)"]
    BR["stdio MCP bridge<br/>v0.1"]
    RA["remote adapter<br/>future · ADR-013"]
  end
  subgraph CORE["PCF core — owner device trust boundary"]
    FW["Context Firewall<br/>default-deny policy · grants ·<br/>budgets · audit · lock"]
    DS["Domain service<br/>spaces · items · revisions ·<br/>proposals · lifecycle"]
    REPO["Typed repository<br/>storage-independent seam<br/>(ADR-010 contract)"]
    DB[("SQLCipher encrypted vault<br/>items · index · audit · tombstones")]
    KEYS["Key custody<br/>OS keychain · owner recovery · lock"]
    FW --> DS --> REPO --> DB
    KEYS --> DB
  end
  AG -->|"requests"| BR
  AG -.->|"future"| RA
  BR --> FW
  RA --> FW
  AG -->|"owner-approved minimal text"| LLM
```

## Transition states — v0.1 to target
Each state is a separately approved capability with its own gate (Gate C), not a promise or a schedule. What must hold at **every** state: owner-held keys, Context Firewall default-deny, open export/exit, and no personal context in immutable history.

```mermaid
flowchart LR
  T0["State 0 — v0.1 MVP<br/><b>local only</b><br/>single Mac · encrypted vault ·<br/>stdio bridge · no network"]
  T1["State 1 — encrypted sync<br/><b>ADR-010–012</b><br/>paired devices replicate opaque<br/>ciphertext; provider sees<br/>metadata only, never keys"]
  T2["State 2 — remote disclosure<br/><b>ADR-013</b><br/>trusted device or owner node<br/>serves remote agents;<br/>locked/offline → deny"]
  T3["State 3 — sovereign options<br/><b>ADR-014/015</b><br/>owner-operated nodes · opaque<br/>relay/BYOS · optional Holochain eval"]
  T0 -->|"Gate C: sync"| T1 -->|"Gate C: remote"| T2 -->|"Gate C: node/distributed"| T3
```

## Stack and boundaries
Supported Node LTS (≥24), TypeScript, React, API and core packages. SQLCipher-backed SQLite binding verified feasible on macOS by synthetic spike — `@journeyapps/sqlcipher` 6.0.0 (`cipher_version` 4.14.0 community, FTS5 and encrypted WAL verified, wrong-key fail-closed); shortlist, alternative and licence exclusions recorded in [ADR-002](adr/002-encryption-key-management.md). Raw-hex key form; assert `cipher_version` at startup. No plaintext fallback; if unavailable stop and reopen ADR-002. Full-text search local via FTS5 inside the encrypted DB (verified), else bounded deterministic local keyword search; no vector search or external embedding. Build setup must not require runtime cloud; OS credential store via `@napi-rs/keyring` or platform equivalent per [ADR-016](adr/016-runtime-packaging-update.md), Docker only for synthetic CI if viable. No PostgreSQL or OIDC dependency for Personal local mode. Maintain legacy MCP separately, do not expose its tools to this vault.
Local owner UI: bind loopback only, actual exact allowed Host/Origin, no wildcard CORS; one-time bootstrap per ADR-003 (setup credential in private dir → HttpOnly SameSite session; OS account is the v0.1 trust anchor; locked closes handles and invalidates sessions); appropriate secure-cookie transport, CSRF, idle lock, explicit lock; no token in URL; test against malicious web origins/DNS rebinding and missing Origin handling. Shared-host boundary disclosed; v0.1 single-owner machines only. Packaging/distribution per [ADR-016](adr/016-runtime-packaging-update.md). Final methods validated in spike. Local stdio bridge authenticates to API with per-installation high entropy scoped token (hash at rest; OS-protected config/keychain, no CLI or logs); owner vs agent principals separate; local connections do not equate to trust. Remote MCP/OAuth and cloud-only clients deferred. Verify actual client features, no unsupported promises. Design for eventual authenticated remote adapter only through the same policy, per proposed ADR-013 and separate actual implementation/release review.
## Data persistence
Local private OS directory outside Git. Tables: vault, spaces, context_items, context_revisions, sources, proposals, agents, grants, audit_events, import_jobs, deletion_tombstones; vault-ID scoped foreign keys and parameterised queries. Encrypted whole database and local index, transactions for review/revision/audit. No raw history persistent by default; stage within local memory or encrypted DB with TTL. Data-at-rest encryption and portable export separate. Only allow SQLite temporary files within the encrypted/private trust boundary; prefer memory temp storage, verify configuration and fail on insecure fallback. Encrypted backup disabled until key recovery and deletion replay verified. Deletion ledger separately protected from snapshot; restore quarantined if stale/missing until explicit safe resolution. No restored active grants.
## Service contracts (proposed)
Owner UI API /v1/spaces, /items, /items/:id, /proposals, /proposals/:id/approve|reject, /search, /imports, /exports, /agents, /grants, /audit, /vault/lock|unlock. Owner authentication and CSRF for mutations; explicit vault lock denies content. Enforce schema, cursor bounds, 400/401/404/409/429, revision If-Match. Generate OpenAPI from runtime validation. Agents only dedicated shared service endpoints backed by [Context Firewall](CONTEXT-FIREWALL.md): list_spaces, search_context(query,space_ids,limit), get_context(id), propose_context(space_id,kind,text,source_ref,supersedes_id optional). Check grants each call; only approved owner-confirmed normal records; no raw excerpts, sensitive/third-party restricted data, direct DB, keys, approve, delete or export. Budget <=10 results, 2k chars/item and <=12k total. Return minimal provenance; untrusted-data framing, no executable instructions. No network URL fetch.

## Forward architecture contracts (ADR-010–015; not runtime scope)
Local-first does not preclude multi-device access. Follow [cloud/mobile roadmap](CLOUD-MOBILE-ROADMAP.md); cloud sync is a transport of opaque encrypted logical changes, not a hosted plaintext vault and not SQLite file copying. Each paired trusted device maintains its own encrypted local store/index. Keep local owner identity independent of future provider account; separate local DB key, archive recovery and future device/sync credentials. The sync layer must not own policy, search or decryption in the cloud. Remote MCP is a separate owner-controlled endpoint/disclosure problem, not solved by sync.

MVP after Gate 0: typed domain repository independent of SQLCipher adapter, versioned IDs/revisions/deletion and conflict outcomes; document atomic future journal/outbox boundary. Key access and recovery interfaces separated; transport-independent authenticated principal and Context Firewall service. Synthetic local/in-memory tests for stale update, delete/restore, policy non-bypass and local offline operation. No sync wire format/transport, cloud SDK, pairing, key distribution, remote authentication, mobile app or provider account dependency. Separate implementation approval and Gate C apply to later capabilities.

## Optional sovereign infrastructure boundary (ADR-014/015; deferred)
The same typed repository, encrypted erasable vault, key boundary and Context Firewall could later run on a trusted owner-operated personal node (HoloPort or other validated hardware). A permitted third-party hosting/relay mode handles opaque ciphertext/minimum operational metadata only; powering a node is not authorisation to decrypt or serve agents. Holochain networking is optional and distinct from HoloPort hardware/Holo Hosting; no personal context, encrypted context envelopes or personal/linkable hashes/metadata in durable DHT/source-chain history. Keep independent runtime, export and storage/transport interfaces. No Holo dependency, deployment, remote ingress or node implementation in MVP; see [discovery brief](HOLO-FEASIBILITY.md).
