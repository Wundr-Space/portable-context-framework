# ADR-014: Sovereign infrastructure and personal context nodes

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering, security and privacy reviewers to be named.  
Gate 0 forward-design decision 14 of 15; approval does not authorise implementation, procurement, remote deployment or live data processing.

## Context and problem
Ownership should extend to the infrastructure on which a person's context is made available. A laptop or phone that is asleep cannot serve a live remote query; ciphertext-only cloud storage supports synchronisation but cannot itself perform plaintext search. An optional owner-operated personal context node could offer availability without requiring Wundr to possess keys. HoloPort is one possible hardware platform; Holo Hosting's EdgeNode infrastructure and container hosting are separate candidate services, not interchangeable trust models. See [ADR-010](010-encrypted-multi-device-sync.md), [ADR-011](011-device-identity-key-recovery.md), [ADR-012](012-storage-provider-abstraction.md), [ADR-013](013-remote-mcp-selective-disclosure.md).

## Recommended decision
**Support a provider-independent personal node as an optional future deployment of the same PCF core, beginning with owner-controlled hardware; do not make Holo or any other hosting provider a required dependency.** Prefer an owner-operated trusted node at home or in independently controlled premises, with the same encrypted, erasable vault, Context Firewall, key lifecycle, portable schema, local search, explicit grants and recovery. A HoloPort, mini PC or repurposed computer are candidates after validation, not product compatibility promises or procurement instructions. Keep local-only operation and offline exit independent of availability of any node/provider.

| Mode | Key/plaintext custody | Direction |
|---|---|---|
| PCF local (v0.1) | Owner's trusted local device | Required, unchanged |
| PCF Sovereign personal node | Owner-operated node, only decrypts while explicitly unlocked within the approved host boundary | Preferred optional future decrypting endpoint; host administrators and physical/OS compromise remain trusted risks |
| PCF Managed or Distributed opaque sync | Trusted paired endpoints hold keys; storage/network operators see encrypted payloads and necessary metadata, not the vault keys | Optional future provider/transport, including Holo candidate after review |
| Third-party hosted decrypting node | Hosting operator/admin/hypervisor and unlocked process may be able to access plaintext and keys | Reject as default Personal mode; separate explicit custody decision, new ADR/DPIA and approval before considering |

Names in this table are illustrative deployment descriptions, not separate products or promised commercial offerings.

### Owner-node control requirements
- Explicitly enrol the node as a distinct trusted device under ADR-011; distinguish sync-only locked/ciphertext relay from a node that can decrypt and serve context. Never silently give a hosted VM/container or relay the device/vault recovery keys. Device identity, content keys, local DB keys, agent credentials and provider credentials are separate.
- Owner chooses if/when node is unlocked and whether remote grants are available. No implicit unlock at boot, unattended resurrection of keys, broad ambient grant or fallback to provider decryption. A locked, unpaired, disconnected, stale or compromised node denies remote disclosure; an always-powered node is not necessarily always authorised. Validate keystore/sealing, physical access, recovery, secure boot or equivalent platform protections, disk encryption, minimum privileges, non-root container and patch/update trust. Do not weaken local key handling simply to use a headless OS.
- Encrypt content at rest including database/WAL/index/cache; protect persistent volumes and crash dumps. Apply the same transport-independent Firewall, scope, classification, verification, expiry, rate limits, audit, revocation and destination checks for all remote requests. Explicitly authorise node/recipient and use reviewed authenticated transport (outbound tunnel where appropriate); no direct exposure of loopback or database. Node only serves approved minimised content, no arbitrary query or admin interface to agents.
- Owner controls enrolment/removal, update/rollback, data retention, loss recovery, backup, lock, migration and retirement. Account for outages, home internet, router/NAT, power, hardware failure, tampering, physical theft and recovery after reboot. Offline owner devices remain usable independently. Show node status, last verified sync, lock and availability, expected metadata and residual risk. Test disabling node and switching to independent offline export.
- Separate a private PCF node from hosting marketplace or unrelated peer workloads. Do not co-locate a decrypting personal node with untrusted third-party applications or permit hosting/operator orchestration privileged access; any such proposal requires isolation assessment and new approval. No token, wallet, cryptocurrency, mandatory marketplace or commercial hosting account required for PCF local use. For future service evaluation separate operational/commercial terms from cryptographic custody.
- Maintain deployment portability via documented runtime/package interface and standard formats (e.g. OCI for eligible future packaging), not a Holo-specific data model. Do not assume local macOS Keychain design ports unchanged to Linux/headless/container environment. Verify software updates, signing/release provenance, dependency/OS maintenance and security response. No provider-managed escrow, plaintext telemetry, silent support access or forced subscription for offline vault access/exit.

### Holo feasibility hypothesis
Holo's [always-on node guide](https://holo.host/resources/always-on-holochain-node-guide/) describes HoloPorts and alternative hardware as dedicated peers for Holochain applications; [hosting services](https://holo.host/product/hosting-services/) describes EdgeNodes and container workloads. Neither establishes that an arbitrary PCF binary/container, hardware security/key storage, protected ingress or specific service terms are supported for PCF. Review actual hardware/OS, supported architectures and operator/admin visibility, storage, networking, isolation, licence compatibility, costs, SLA, jurisdictions and support before selecting. Holo-hosted sync or relay only if ADR-012 capability and confidentiality/lifecycle tests pass; no private decrypting deployment on shared third-party nodes. Use ADR-015 for Holochain-specific concerns.

## Alternatives considered
- Local laptop only: safest starting point, but live remote access depends on that device; retain local-only as baseline.
- Conventional owner-operated mini PC/private server: candidate with familiar packaging/persistent storage; compare security, ease, maintainability and availability against HoloPort.
- Managed ciphertext-only service: valuable for sync but cannot answer arbitrary plaintext queries; optional alongside owner node.
- Managed plaintext vault or default operator-provided key: undermines custody and changes threat model, reject.
- Mandatory Holo hosting or a single device brand: reduces portability/exit and adds operational dependency; reject.

## MVP contract (after Gate 0)
Existing local typed domain repository, separate key interface and common Firewall remain; document deployment/availability boundary, no new runtime or service, containerised node, hardware access, third-party hosting, remote connection, enrolment or key distribution in v0.1. Existing Mac-first acceptance and seven engineering day timebox unchanged. At Gate 0 approve/reject the future architecture direction only; no Holo compatibility proof required to begin local MVP.

## Future evidence / release blockers
After separate scoped approval, run the [Holo feasibility discovery](../HOLO-FEASIBILITY.md) with synthetic data only. Compare owner-controlled Linux/mini-PC reference against an eligible HoloPort/EdgeNode; separate reference opaque relay from decrypting node. Validate installation/update, key custody, lock/reboot/failure/restoration, offline operation/exit, actual client compatibility, authenticated remote denial, provider admin visibility, tenant/isolation assumptions, retention/deletion, data flows and costs. Independent security and privacy review of actual deployment; Gate C per capability. No high residual risk accepted by this document.

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Implementation: deferred beyond local MVP; separate scoped approval and Gate C apply.
