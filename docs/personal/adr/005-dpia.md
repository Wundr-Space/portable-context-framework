# ADR-005: DPIA and privacy governance

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering and relevant security/privacy reviewers to be named.  
Gate 0 local baseline decision 5 of 15 (ADR-010–015 are future design contracts).

## Context
Personal history may reveal sensitive or inaccurate information, including third-party and children's data. UK GDPR duties depend on actual processing roles.

## Decision recommended
**Treat DPIA as mandatory project governance before implementation; complete and reassess it before personal data.** Keep MVP local and synthetic during build, no external extractor/analytics. Determine actual controller/processor roles and lawful bases; identify special-category/criminal-offence conditions, rights handling, retention and transfers before relevant processing. Do not conflate product approval with legal consent. No use for automated consequential decisions or secondary monetisation. Draft DPIA is not compliance certification.

## Alternatives considered
Screening-only would be inadequate for anticipated sensitivity; blanket consent inappropriate; cloud analysis risks disproportionate transfer. A fuller external beta assessment is deferred, not waived.

## Consequences and residual risks
Requires privacy reviewer and actual mode/provider terms; third-party data cannot be assumed covered by user's approval. DPIA may require feature exclusion. Review with ICO guidance and consult regulator before processing where legally required for unresolved high risk. A named privacy reviewer is required before Gate 0 can close; where the organisation cannot staff an independent privacy reviewer, use a proportionate external review.

## Verification and approval evidence
Review documented purpose/necessity, categories/flows, role map, lawful basis actions, risks, consultation and retention; designated privacy reviewer signs design or blocks; prior to real data resolve legal/operational gaps, complete assessment with evidence, and record the household-exemption vs controller-role determination with rationale. See DATA-PROTECTION-IMPACT-ASSESSMENT.md and linked ICO sources.

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Supersedes: earlier MVP assumptions where conflicting, only upon acceptance; no implementation authorised until Gate 0 recorded.
