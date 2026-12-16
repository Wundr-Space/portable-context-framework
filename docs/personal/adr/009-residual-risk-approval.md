# ADR-009: Residual risk acceptance and change control

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering and relevant security/privacy reviewers to be named.  
Gate 0 local baseline decision 9 of 15 (ADR-010–015 are future design contracts).

## Context
A product owner should not confuse approval of design documents with proof of safety. Deadlines must not bypass gates.

## Decision recommended
**Two-stage approval: Gate 0 design decision approval before core implementation; Gate R evidence and privacy review before any actual context.** Product owner approves each ADR after engineering and security/privacy reviewers provide written input; record named signatories, dates, evidence and scoped residual risks. Unresolved high risk blocks real data; where required obtain regulator consultation, not merely owner acceptance. No blanket exceptions. P01 isolated synthetic hardening and scoped throwaway compatibility/crypto spikes allowed pre-gate; no new persistent Personal vault/schema implementation. Reopen relevant ADR/DPIA on material changes.

## Alternatives considered
Implicit approval by merge or a one-stage release gate is insufficient. Full production accreditation is out of MVP; proportionate evidence and named review are required.

## Consequences and residual risks
Seven-day timebox starts after design gate; may extend for feasibility and reviewers. Reduce functionality instead of weakening controls. Proposed statuses remain Proposed until explicit owner acceptance.

## Verification and approval evidence
Gate 0 register all sixteen ADRs approved (local baseline 001–009 and 016; forward-design decisions 010–015) with evidence and named reviewers; at least one security or privacy reviewer must be independent of the delivery work, with names recorded on the gate issue before Gate 0 can close. Gate R all mandatory acceptance tests with results, no open critical/high security findings or unresolved high privacy risks; product owner and security/privacy reviewer record approval. Future capability requires separate scoped implementation approval and Gate C before live use; no future capability is approved by the local Gate R.

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Supersedes: earlier MVP assumptions where conflicting, only upon acceptance; no implementation authorised until Gate 0 recorded.
