# Gate 0: design approval (blocking)
Status: **OPEN — no sign-offs recorded**. Tracking issue [#15](https://github.com/Wundr-Space/portable-context-framework/issues/15). All sixteen ADRs are proposed (001–009 and 016 local MVP baseline; 010–015 forward-design contracts). Independent review evidence and amendment history: [review](review/GATE-0-RECOMMENDATION.md). Gate precedes Personal context engine/schema build, integrations and dashboard implementation; isolated synthetic P01 legacy hardening and throwaway compatibility/crypto spikes allowed. No real data, paid provisioning, remote deployment or public launch. Seven engineering day timebox starts only after Gate 0.

## Gate structure
```mermaid
flowchart LR
  G0["Gate 0 — design approval<br/>16 ADRs · named reviewers<br/>this issue"] --> IMP["P01–P09 implementation<br/>synthetic data only"]
  IMP --> GR["Gate R — real-data release<br/>tested evidence · updated DPIA<br/>owner + security + privacy sign-off"]
  GR --> PI["Local pilot"]
  F["Future: sync · mobile · remote ·<br/>sovereign nodes · Holochain eval"] -.->|"direction approved here,<br/>not implementation"| G0
  F --> GC["Gate C per capability<br/>separate scoped approval"]
```
| Check | ADR | Required design evidence | Review |
|---|---|---|---|
| 1. Ownership and custody | [ADR-001](adr/001-ownership-custody.md) | Custody map, offline demo feasibility, no provider dependency | Pending |
| 2. Encryption and key management | [ADR-002](adr/002-encryption-key-management.md) | SQLCipher/keychain/recovery feasibility, key lifecycle and threat limits | Pending |
| 3. Data flows and runtime trust boundaries | [ADR-003](adr/003-data-flows-boundaries.md) | Data flow and trust boundaries, two-client compatibility spike | Pending |
| 4. Threat model and secure-by-design testing | [ADR-004](adr/004-threat-model.md) | Threat register, abuse cases and test map | Pending |
| 5. DPIA and privacy governance | [ADR-005](adr/005-dpia.md) | DPIA scope/roles, lawful-basis and residual-risk action plan | Pending |
| 6. Classification, provenance and verification | [ADR-006](adr/006-classification-provenance.md) | Schema/UX sample incl. classification and provenance | Pending |
| 7. Data lifecycle, erasure and portability | [ADR-007](adr/007-deletion-portability.md) | Retention and export/restore contract; backup deletion strategy | Pending |
| 8. Agent access and Context Firewall | [ADR-008](adr/008-agent-disclosure.md) | Policy matrix, recipient limits and credential design | Pending |
| 9. Residual risk acceptance and change control | [ADR-009](adr/009-residual-risk-approval.md) | Named reviewers and risk/approval register | Pending |
| 10. Encrypted multi-device sync | [ADR-010](adr/010-encrypted-multi-device-sync.md) | Review logical mutation/revision, conflict and delete contract; no sync build | Pending |
| 11. Device identity and recovery | [ADR-011](adr/011-device-identity-key-recovery.md) | Key custody and separation, trusted enrolment/recovery direction | Pending |
| 12. Storage provider abstraction | [ADR-012](adr/012-storage-provider-abstraction.md) | Opaque transport boundary, portability and provider capability criteria | Pending |
| 13. Remote MCP and selective disclosure | [ADR-013](adr/013-remote-mcp-selective-disclosure.md) | Transport-independent policy, recipient and availability/fail-closed model | Pending |
| 14. Sovereign infrastructure and personal nodes | [ADR-014](adr/014-sovereign-infrastructure-personal-nodes.md) | Owner-controlled decrypting node vs opaque provider boundary; review deployment and availability constraints | Pending |
| 15. Decentralised networking and Holochain | [ADR-015](adr/015-decentralised-networking-holochain.md) | Define immutable-history prohibition, optional networking/hosting scope, evidence and exit plan | Pending |
| 16. Runtime packaging, distribution and update | [ADR-016](adr/016-runtime-packaging-update.md) | Packaging/distribution decision, no auto-update, signed verifiable distribution, keychain trust disclosure | Pending |
## Gate exit
- [ ] Product owner accepts/rejects each ADR explicitly, with dated rationale; any rejection requires revised coherent design.
- [ ] Engineering verifies feasibility on macOS/target host with synthetic data; security/privacy reviewers review evidence and risks.
- [ ] Draft DPIA reviewed at design stage; list live-data blockers and named owners.
- [ ] No unresolved architecture blocker; no assumption of privacy or security conformance until evidence.
- [ ] Update ADR statuses and reconcile specification/backlog/README; record decision commit and issue.
- [ ] Product owner marks Gate 0 accepted in issue and repo after reviewers sign; only then P02–P09 implementation starts.

Gate R (real data) is separate: tested security, privacy, data lifecycle and provider-specific disclosures; DPIA updated and approved as applicable, no unresolved critical/high security findings or high residual privacy risks, owner plus reviewers sign [ACCEPTANCE-CRITERIA.md](ACCEPTANCE-CRITERIA.md). Synthetic demonstration may follow P08 preparation and contributes final evidence to Gate R; real data only after Gate R. Stop and reopen gate if custody, crypto, data scope, recipients or purposes change.

## Forward design scope
ADR-010–015 approve direction and small local architecture seams only; engineering reviews their design evidence and planned synthetic local tests at Gate 0. No cloud provisioning, native mobile build, sync implementation, remote endpoint, pairing, Holo deployment or Holochain integration required for the MVP. Gate 0 reviews the ADR-014/015 direction and proposed discovery plan only; actual Holo compatibility is not a local MVP gate-exit condition. [Holo feasibility discovery](HOLO-FEASIBILITY.md) is deferred and requires separate scope/resource approval. Actual future implementation requires new scoped approval and [Gate C](CLOUD-MOBILE-ROADMAP.md) before any real-data use; Gate C retains relevant Gate R controls.
