# PCF design principles and conformance

Normative proposed requirements. MUST means a release-blocking requirement, not an implemented capability. Read with [charter](../PCF-CHARTER.md) and [Gate 0](personal/GATE-0.md). Apply to every PR, edition and deployment; legacy deviations require remediation rather than claiming conformance.

| ID | Principle | MUST | Observable evidence |
|---|---|---|---|
| O1 | Custody | A user-operated instance works without Wundr account, licence server or model API. No vendor key escrow or hidden operator access. | Offline launch, create/read/search/export; network egress test; custody diagram. |
| O2 | Exit | Open schema, documented restore and independent implementation; no secret tokens in export. | Round-trip fixture through clean install and independent schema validator. |
| O3 | Agency | Owner can edit, approve, reject, restrict, revoke, lock, erase and choose backup/recovery. | UX and API tests including revoked credentials and lost-key warning. |
| D1 | Purpose/minimisation | Default no ingestion, no extraction API calls, no shared context; explicit selection and purpose; never send raw archives by default. | Network capture; import preview; response budgets; purpose/scope tests. |
| D2 | Epistemic integrity | Provenance, assertion origin, verification, sensitivity, dates and review are distinct. Inference remains pending; sensitive inferences excluded by default. | Source and approval fixtures; misleading/conflicting inference test. |
| D3 | Lifecycle | Retention by category, deletion of derivatives, restore suppression and clear disclosure limits. | Fake-clock expiry, delete/reindex, stale-backup test, documented limits. |
| D4 | Accountability | Data mapping, role/lawful-basis assessment, DPIA and supplier/transfer decision before actual processing. No personal data in engineering artefacts. | Reviewed DPIA and processing register; synthetic-data checks. |
| S1 | Trust boundary | Plaintext and keys remain within user-controlled host except explicit disclosure; encrypted vault/backups, reviewed key lifecycle. | Inspect db/WAL/index, key separation, lock/recovery/tamper tests. |
| S2 | Default deny | One Context Firewall checks all access, including counts and direct IDs, with per-agent scope and revocation. | Policy matrix and end-to-end negative tests across every transport. |
| S3 | Secure engineering | Validate inputs; no arbitrary URLs/tools; hardened local transport, dependency/secret checks, signed or verifiable builds, redacted logs. | CI evidence, threat model, SBOM, local origin/host tests. |
| S4 | Transparency | Explain operator visibility, actual recipient, risks, errors and disclosures. Audit minimal metadata under owner control. | UI disclosure receipt; no context/keys in logs, crash reports or telemetry. |

## Forward conformance for cloud, mobile and remote access

The same principle IDs carry into future modes; these are proposed release requirements, not MVP features. See [ADR-010–015](personal/adr/README.md) and [Gate C](personal/CLOUD-MOBILE-ROADMAP.md).

| IDs | Additional evidence before future release |
|---|---|
| O1–O3 | Independent local access, authenticated trusted-device onboarding, user-held recovery, provider migration/exit and lost-device revocation; no vendor ability to decrypt. |
| D1–D4 | No semantic plaintext/keys at sync provider; explicit metadata/retention/role assessment, conflict and delete propagation, no stale/disputed agent release; independent DPIA for new mode. |
| S1–S4 | Reviewed encrypted replication, authenticated integrity and key epochs, replay/rollback/fork and recovery tests, platform secure storage, recipient-bound remote authorisation, policy and audit parity; availability and offline limits made visible. |

## Conflict and exceptions

Do not bypass controls to hit schedule, improve search recall or support a provider. Disable a feature that cannot meet them. Any proposed exception must identify affected IDs, risk, scope, expiry and remediation, and be approved by product owner and relevant security/privacy reviewer; no exception can override law, charter or block for unresolved high risk. Changes to custody, crypto, agents, providers, data categories or purpose reopen the relevant ADR and DPIA. Publish decisions, not private user data.

## Additional forward conformance for sovereign and distributed infrastructure
ADR-014/015 extend existing principle IDs, not the MVP. O1–O3: independently deployable owner node and exit, no mandatory hardware/operator/token or escrow. D1–D4: no personal context (including ciphertext), personal hashes/identifiers or linkable metadata in durable immutable history; actual peer/operator data flows, lifecycle and supplier/DPIA evidence. S1–S4: trusted endpoint/key/lock boundary, isolation and update provenance, independent policy/recipient authorisation and transparent availability/metadata risks. Reject a layer that cannot satisfy these requirements; [feasibility discovery](personal/HOLO-FEASIBILITY.md) remains separate.
