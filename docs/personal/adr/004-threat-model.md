# ADR-004: Threat model and secure-by-design testing

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering and relevant security/privacy reviewers to be named.  
Gate 0 local baseline decision 4 of 15 (ADR-010–015 are future design contracts).

## Context
Aggregated context can harm people if disclosed, manipulated or destroyed. Security at the end is too late.

## Decision recommended
**Adopt threat modelling and negative-test evidence as engineering gates.** Use STRIDE-style threat mapping plus harms to rights/freedoms; treat third-party provider and model outputs as untrusted. Refer to THREAT-MODEL.md; maintain abuse cases and scoped severity; security reviewer signs design and later implementation. Deny-by-default, no bypass including search and caches, no autonomous actions. Synthetic data only until releases verified.

## Alternatives considered
Checklist-only design omits attack paths; penetration test after implementation is useful but not substitute for early controls. Formal methods beyond MVP, targeted policy tests mandatory.

## Consequences and residual risks
Needs time and reviewer independence. Some endpoint/provider risks cannot be eliminated, so explicitly limit supported use; no assertion of zero risk.

## Verification and approval evidence
Map assets, entry points, adversaries and mitigations to test IDs; run policy matrix, canary tests, supply-chain and import attacks, logs check, document residual risk and treatment; no unmitigated high risks to actual processing. Register must include: build/update channel trust (ADR-016 — no auto-update, signed tags, SBOM, lockfile verification), non-owner OS users reaching the loopback service on shared hosts, owner misclassification of sensitive content, and named out-of-scope exclusions (OS-level screen capture/sharing).

## Decision record
- Owner: Approved — @marvinfray, product owner, 18 December 2026
- Reviewers and date: pending — named engineering/security/privacy reviewers required before status flips to Accepted (ADR-009)
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Supersedes: earlier MVP assumptions where conflicting, only upon acceptance; no implementation authorised until Gate 0 recorded.
