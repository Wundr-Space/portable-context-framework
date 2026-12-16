# ADR-015: Decentralised networking and Holochain interoperability

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering, security and privacy reviewers to be named.  
Gate 0 forward-design decision 15 of 15; approval does not authorise implementation, procurement, remote deployment or live data processing.

## Context and problem
Holochain's agent-centric model, signed local histories, peer validation and distributed networking are philosophically aligned with PCF. Decentralisation is not itself a confidentiality, availability or erasure guarantee. PCF may contain changing, highly sensitive, third-party or inaccurate context and must permit correction, erasure, portable exit and recipient-specific policy. Holochain is an application framework; Holo Hosting is an operator infrastructure service; a HoloPort is hardware. Choosing one does not imply choosing the others.

## Recommended decision
**Evaluate Holochain as an optional interoperability/networking adapter, not the authoritative context store or mandatory runtime.** Preserve PCF's encrypted and erasable local domain vault, independent portable schema, owner-controlled identity/recovery and transport-independent Context Firewall (ADR-001/002/007/008/010–014). Prefer conventional replaceable ciphertext storage/transport or owner-node hosting first; only introduce a Holo-specific integration where synthetic evidence demonstrates material value over simpler alternatives and all principle requirements continue to hold.

### Mandatory data and authority boundaries
- **Do not publish personal context to a Holochain source chain or DHT in this proposed design:** no raw/curated context, semantic metadata (labels, tags, titles, provenance links), special-category/third-party content, stable user/vault/device identifiers linked to a person, grants, credential/key material, recovery data, audit history, content hashes of personal facts or encrypted context envelopes/snapshots in a durable/immutable shared log. A content hash is not automatically anonymised; encryption/key destruction is not a substitute for tested retention/erasure. This prohibition includes encrypted material because retained ciphertext/metadata and later key exposure may cause harm. Only generated synthetic fixtures and deliberately non-personal protocol experiments are permitted in discovery.
- Holochain documents that public entries and actions replicate across peers; private entry payloads remain local but action metadata may be shared. Its standard delete operation adds a marker without actually erasing prior data; old versions may remain reachable and valid re-creations may revive content. These are incompatible with assuming PCF erasure/change semantics are provided by the DHT. Do not treat private entries, a restricted DNA, encrypted transport, key rotation, tombstones or crypto-erasure alone as evidence of lawful and effective deletion. See [data model](https://developer.holochain.org/build/working-with-data/), [DHT model](https://developer.holochain.org/concepts/4_dht/) and [entry deletion](https://developer.holochain.org/build/entries/).
- If exploring peer discovery or signalling, prefer ephemeral, minimal, non-identifying routing material and reviewed authenticated connections between trusted devices. Verify what is actually written to peer databases, actions, network bootstrap/relay, operator logs and backups; pseudonymous IDs, timestamps, sizes and linkability can remain personal data. Never assume Holochain capabilities, DNA membership or a valid signature equals a PCF owner or agent grant; separate identity binding, key distribution and per-call policy checks. A signed statement proves origin/integrity within its protocol, not factual truth or owner consent. The Firewall remains final authority.
- If exploring ciphertext transport outside the DHT, obey ADR-010–012 requirements: replaceable opaque storage, bounded deletion and retention, authenticated replication, conflict/disputed state, replay/rollback/fork resistance, independent key epochs, recovery and provider exit. Validate asynchronous connectivity through a trusted node; do not promise P2P delivery when no peer holds the update. No auto-publication, source-chain mirroring, plaintext gateway, public Web Bridge reading of vault records, remote issuer of broad grants, token passthrough or model access via a bypass route. A future proposal to put any real personal or encrypted context in an immutable network requires a new ADR, demonstrable erasure/retention, independent security/privacy assessment and explicit product-owner approval; reject if conditions cannot be met.
- Separate Holochain agent keys from PCF identity/DB/recovery/sync keys. No assumption that a Holo runtime keystore meets platform hardware protections or recovery requirements; verify independently. No reliance on HoloFuel, wallet, token, vendor-specific IDs, marketplace registration or Holo-hosted service to access/export local PCF. Preserve independent interoperability and data migration. Evaluate licence obligations (including CAL where it applies) prior to incorporating code; no licence change implied.

### Candidate layers, not commitments
| Candidate | Disposition |
|---|---|
| HoloPort as owner-controlled hardware | Evaluate under ADR-014; no Holochain dependency implied |
| Holo EdgeNodes or Holo Hosting containers as opaque external transport/relay | Evaluate deployment and provider capability under ADR-012/014; keep third-party operators outside decryption boundary; verify rather than assume generic workload support |
| Holochain network for minimal peer discovery, authenticated signalling or interoperability | Synthetic-only feasibility; prove absence of personal metadata/durable context publication and a meaningful advantage over conventional protocols before selecting; if unmet, reject |
| Holochain DHT/source-chain as context vault, immutable audit or replication journal | Reject for Personal baseline, including encrypted context or personal hashes; no data in durable shared history |
| Holo Web Bridge as general remote context API | Reject; public/standard HTTP access to DHT is not PCF agent consent. Owner-controlled scoped MCP remains ADR-013 |

## Alternatives considered
Standard reviewed encrypted object sync plus an owner-operated node; conventional authenticated P2P/relay transport; encrypted local-only archives; native Holochain-first rewrite. Prefer simplest solution that satisfies confidentiality, availability, integrity, erasure and ownership. Native rewrite increases programming, packaging, platform, supply-chain and migration complexity and conflicts with current data lifecycle; reject for MVP. Retain optional future evaluation without architectural lock-in.

## Current technical signals (as at 16 December 2026)
Holochain 0.7.2 release notes report iOS build fixes but acknowledge remaining mobile background limitations ([release notes](https://blog.holochain.org/dev-pulse-158-holochain-0-7-2-brings-ios-fixes/)). Holo's [hosting services](https://holo.host/product/hosting-services/) and [roadmap](https://holo.host/product/roadmap/) indicate EdgeNodes, web bridge and infrastructure capability; verify tested versions and actual integration/support rather than deriving PCF readiness from marketing or roadmap. No claim of production readiness, platform-independent availability, supplier security assurance or regulatory compliance.

## MVP contract (after Gate 0)
No Rust/Holochain runtime, DNA, DHT, blockchain, token, wallet, Holo identity, Holo SDK, provider dependency, or third-party network participation in v0.1. Preserve existing repository, key, policy, portable export and transport contracts. Gate 0 design evidence consists of this boundary and candidate evaluation/test plan. No live discovery required for first release; no personal data in Holo-network experiments.

## Future evidence / release blockers
After separate scoped approval, execute the [Holo feasibility discovery](../HOLO-FEASIBILITY.md) on generated data and an isolated environment. Record precise version, licence, deployment and observed flow; compare independent transport baseline, peer/key authority, mobile availability, operator/network metadata, malicious peer, replay/fork, stale grants, delete and offline exit. Prove actual side effects and retention with canaries in traffic/storage/logs/source chains/DHT; private payload not enough. Independent security/privacy/cryptography review and revised DPIA, supplier assessment and Gate C before any future real-data release. If the prohibited data boundaries cannot be assured, use ordinary transport and decline Holochain integration rather than weaken principles.

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Implementation: deferred beyond local MVP; separate scoped approval and Gate C apply.
