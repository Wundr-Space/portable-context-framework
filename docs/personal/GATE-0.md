# Gate 0: design approval (blocking)
Status: **OPEN — no sign-offs recorded**. Tracking issue [#15](https://github.com/Wundr-Space/portable-context-framework/issues/15). All nine ADRs are proposed. Gate precedes Personal context engine/schema build, integrations and dashboard implementation; isolated synthetic P01 legacy hardening and throwaway compatibility/crypto spikes allowed. No real data, paid provisioning, remote deployment or public launch. Seven engineering day timebox starts only after Gate 0.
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
## Gate exit
- [ ] Product owner accepts/rejects each ADR explicitly, with dated rationale; any rejection requires revised coherent design.
- [ ] Engineering verifies feasibility on macOS/target host with synthetic data; security/privacy reviewers review evidence and risks.
- [ ] Draft DPIA reviewed at design stage; list live-data blockers and named owners.
- [ ] No unresolved architecture blocker; no assumption of privacy or security conformance until evidence.
- [ ] Update ADR statuses and reconcile specification/backlog/README; record decision commit and issue.
- [ ] Product owner marks Gate 0 accepted in issue and repo after reviewers sign; only then P02–P09 implementation starts.

Gate R (real data) is separate: tested security, privacy, data lifecycle and provider-specific disclosures; DPIA updated and approved as applicable, no unresolved critical/high security findings or high residual privacy risks, owner plus reviewers sign [ACCEPTANCE-CRITERIA.md](ACCEPTANCE-CRITERIA.md). Synthetic demonstration may follow P08 preparation and contributes final evidence to Gate R; real data only after Gate R. Stop and reopen gate if custody, crypto, data scope, recipients or purposes change.
