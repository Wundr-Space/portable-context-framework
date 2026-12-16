# Cloud and mobile roadmap — local-first, not local-only

**Proposed, 16 December 2026.** [Gate 0](GATE-0.md) approves design direction only. v0.1 remains offline and Mac-first; no cloud/mobile/remote implementation or provisioning in the seven-day timebox. Ownership, data protection and security take precedence over convenience and interoperability. [ADR-010–015](adr/README.md) define forward contracts.

## Target architecture

```mermaid
flowchart LR
  subgraph A[Trusted Mac]
    MA[PCF owner UI] --> MF[Local Context Firewall]
    MF --> MV[(Encrypted local vault + index)]
    MV <-->|logical changes| MS[Encrypt / verify / merge locally]
    MK[Device key store] --> MS
  end
  subgraph C[Optional untrusted sync infrastructure]
    CS[(Opaque encrypted objects and manifest)]
  end
  subgraph B[Trusted phone]
    PA[PCF mobile UI] --> PF[Local Context Firewall]
    PF --> PV[(Encrypted local vault + index)]
    PV <-->|logical changes| PS[Encrypt / verify / merge locally]
    PK[Device key store] --> PS
  end
  MS <-->|ciphertext + minimal routing metadata, TLS| CS
  PS <-->|ciphertext + minimal routing metadata, TLS| CS
  MF -->|separately authorised minimal disclosure| AI[AI recipient]
  PF -->|explicit supported disclosure| AI
```

The cloud provider may see account/connection/routing metadata, object sizes and timing, but must not receive plaintext context, index, encryption keys or recovery material. E2EE here is a future design objective for synchronisation between trusted devices, not a claim of current implementation or universal protection. Endpoints can decrypt when unlocked. External AI providers receive disclosed plaintext and may retain it.

## How a user moves from Mac to mobile

1. Enable optional sync locally, choose an approved storage provider, verify recovery material and review metadata/retention. Local-only remains available, including offline export.
2. Pair a phone with a trusted device using authenticated key verification, or recover using independent owner-held material. A provider login alone cannot decrypt.
3. Fetch encrypted objects and trusted checkpoint, authenticate/resolve changes and materialise a local encrypted vault/index on the phone. The Mac need not be online once the phone is provisioned; offline edits wait for connectivity. Owner approves disputed/conflicting updates; stale or uncertain security state blocks agent sharing.
4. Use PCF directly on the phone to search/review/edit. Share an explicitly selected fact through a supported OS/client integration, with destination and downstream-retention warning. Remote AI access to the entire local search service is a separate capability, not a consequence of sync.
5. If a phone is lost, revoke membership from another trusted device/recovery, rotate epoch and prevent its future access. Offline copies/previous disclosures cannot be instantly recalled. If leaving a provider, verify migration or restore from open-format encrypted archive and request deletion.

## Sequencing and deliverables

| Stage | Recommended deliverable | Gate |
|---|---|---|
| 1 — Personal v0.1 | Mac encrypted vault, open portable archive, local policy, local MCP; storage-independent domain/revision/delete contract and local synthetic seam tests | Gate 0 then local Gate R |
| 2 — Encrypted sync | Review and select protocol/library, implement authenticated logical replication, device pairing/recovery, malicious-provider and deletion testing; one optional opaque managed provider candidate plus provider-independent contract and clean migration test | Gate C for sync before real data |
| 3 — Mobile | Native iOS/Android capability spike, choose first platform based on feasibility and demand; paired local vault/secure key store, offline CRUD/search, sync status/conflicts/revoke, explicit OS share. Evaluate local app lock/background, data backups, app supply chain and UI accessibility | Gate C for mobile (new scope) |
| 4 — Remote context | Validate real remote client support; opt-in owner-controlled endpoint/tunnel or minimal capsule, central Firewall and consent; unavailable/locked endpoint fails closed | Gate C for remote disclosure (new scope) |
| 5 — Storage choice | Qualify BYOS and self-host adapters separately; provider migration, retirement/deletion and operational support | Gate C for each material change |
| Optional infrastructure evaluation | Compare owner-controlled personal node (HoloPort or independent hardware) and opaque distributed provider/transport; assess Holochain independently, never use immutable network as the vault | Separate scoped synthetic discovery approval; Gate C for each actual deployment/transport |

## Optional sovereign and distributed infrastructure
ADR-014/015 propose a provider-independent personal node for owner-controlled remote access and separate optional opaque distributed storage/relay; HoloPort, Holo Hosting and Holochain are candidates, not a stack commitment. A decrypting personal node is an explicitly enrolled, reachable, unlocked and policy-authorised trusted endpoint; a third-party provider/relay must remain outside the decryption boundary. No shared immutable context, encrypted context envelopes, personal identifiers/hashes or semantic metadata in a DHT or source chain. Holo feasibility work is deferred pending separate approval; [discovery brief](HOLO-FEASIBILITY.md). No change to local MVP.

## Future Gate C — cloud/mobile/remote release (OPEN; not approved)

Separate from local Gate 0/Gate R; explicitly scope approval to capability and version. Do not assume acceptance of one stage authorises another. Start future implementation only after explicit product-owner agreement on reviewed technical design, scope and resources. Use synthetic data until the applicable release gate is approved.

- [ ] ADR-010–015 accepted as direction and revisited for actual protocol/suites, storage/provider and client platform choices; independent security/cryptography review, threat model, abuse tests and evidence.
- [ ] Actual metadata and content flows, supplier/roles/retention/deletion, transfers, lawful basis, rights, incident handling and updated DPIA reviewed, including recipient implications; no unresolved high risks.
- [ ] Two independent trusted devices pass offline convergence, concurrent edits, conflict/denial, replay, rollback/fork detection with trusted checkpoint, deleted-record non-resurrection and simulated loss of provider/availability.
- [ ] Device pairing/key distribution, lock, lost/revoked phone, rotation, recovery without provider access (independent archive) and without surviving device (recovery material with required state), malicious enrolment, stale membership, wrong key and tamper tested. No new disclosure if authority uncertain; visibility/limitations explained to owner.
- [ ] Provider portability, encrypted artefacts/traffic/metadata capture, access controls, support/log hygiene, migration and tested retention/deletion with each supported provider.
- [ ] Mobile-specific platform controls and accessibility, if in scope; real remote client compatibility, recipient preview and Context Firewall negative tests if remote in scope.
- [ ] If sovereign/distributed mode is in scope: owner node hardware/OS/keystore/update/lock/recovery and host trust reviewed, independent deployment/exit tested, third-party operator access and metadata mapped; any decentralised adapter proves no durable personal context/metadata publication and passes actual lifecycle, abuse, availability and portability tests. Holo usage, licensing, suppliers and individual deployment capabilities assessed separately. See ADR-014/015 and discovery evidence.
- [ ] All applicable local Gate R criteria retained and tested for the new mode; named product, engineering, security and privacy reviewers record results, residual risks and sign-off; no real-data release with unresolved critical/high security findings or high residual privacy risks.

This is a proposed roadmap, not a delivery estimate or supplier commitment.
