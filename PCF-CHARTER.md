# Portable Context Framework Charter

**Proposed framework constitution | 16 December 2026 | Owner approval required**

Context belongs with the individual. PCF exists to preserve human agency as relationships with AI become more persistent. Ownership here means meaningful custody and control, not a claim that personal data is property or that one person owns information about others.

## Three foundational commitments

1. **Ownership:** The individual may understand, inspect, correct, restrict, transfer, recover and erase their context. The framework must remain usable without Wundr Space or a particular AI provider. Custody, infrastructure and key management must be transparent; context must not become collateral for a subscription.
2. **Data protection:** Process the minimum information for an explicit, legitimate purpose, with appropriate lawful basis, retention and transparency. Respect other people's rights. A model's interpretation is not a fact about a person. Never silently construct an identity from unvalidated inferences.
3. **Security:** Prevent unauthorised disclosure, modification and destruction through explicit trust boundaries, least privilege, secure defaults, verifiable controls and accountable operation. Minimise the need to trust intermediaries, including Wundr Space.

Portability, interoperability, openness and transparency enable these principles. Where capability conflicts with a foundational commitment, reduce capability first. Wundr Space will not sell context, monetise it through advertising or use it to train models; no hidden telemetry or privileged backdoor. Revenue may come from tooling, infrastructure and support. Disclosure to independent AI providers requires separate user decisions; PCF cannot promise their subsequent deletion or retention behaviour.

## Local-first, not local-only

Portability includes the ability to move across a person's trusted devices and change infrastructure without surrendering custody. Optional cloud synchronisation must preserve user-held decryption keys, provider-independent offline exit and explicit disclosure; storage and retrieval authority are separate. Device loss, recovery, metadata and previously retained copies have real limits that must be visible. No cloud-readable fallback may be introduced merely for convenience.

Infrastructure ownership is a choice as well: optional owner-operated context nodes and distributed transport must preserve independent deployment, meaningful erasure and user-controlled keys. Decentralisation never overrides minimisation, retention and rights; immutable personal context history is not acceptable in the proposed Personal design.

## Governance

All editions inherit these commitments. The charter sets product direction; the [design principles](docs/DESIGN-PRINCIPLES.md), approved ADRs and release criteria turn it into engineering controls. Gate 0 must explicitly approve the decisions; no draft is evidence of compliance. Changes that weaken protections require a recorded public rationale, review of risks and owner approval; convenience or deadlines are not exceptions. No licence change is implied by this charter.
