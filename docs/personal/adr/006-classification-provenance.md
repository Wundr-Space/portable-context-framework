# ADR-006: Classification, provenance and verification

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering and relevant security/privacy reviewers to be named.  
Gate 0 local baseline decision 6 of 15 (ADR-010–015 are future design contracts).

## Context
AI-derived interpretations can be wrong, stale or harmful. Importance and sensitivity are independent; approval is not truth.

## Decision recommended
**Separate assertion origin (declared, observed, inferred) from verification (unreviewed, owner_confirmed, disputed), lifecycle status and sensitivity (normal, restricted, private).** New import/agent proposals default private/unreviewed; owner reviews source, edits and explicitly classifies before share eligibility. Normal approved confirmed only is eligible. Block special-category, confidential third-party/child data and inferred sensitive attributes from agent sharing in MVP irrespective of label; no sensitive profiling. Sensitivity blocks are implemented via a named per-item `flags` field (enum: `special_category`, `third_party_confidential`, `child_sensitive`, `secret`; see CONTEXT-SCHEMA) — flagged items are never agent-eligible regardless of other labels. Flags are owner-set; owner misclassification is recorded as a rated risk in the DPIA/risk register, mitigated by default-closed lifecycle, review inbox and conservative warnings — detection is not guaranteed. Manual UI for classification; conservative warnings, not promise perfect detection. Store source pointer, minimal excerpt, asserted/observed timestamps, review date and revision; no invented provenance. Mark conflicts/disputed/stale for review, never silently overwrite.

**Enum versioning policy:** minor schema versions may add enum values additively; validators must reject unknown enum values within a known major version (fail closed); breaking changes require a major version bump.

## Alternatives considered
Single 'fact' field invites false authority; automatic inference/approval is unacceptable; provider-based classifiers introduce data leakage and false confidence. Fine-grained field taxonomy later.

## Consequences and residual risks
Extra review friction; may miss unknown sensitive data; owner accountable for classification but PCF must default closed and detect obvious secrets. A confirmed inference remains an inference; user confirmation is not objective fact.

## Verification and approval evidence
Test imports of statements, observations and AI conjectures, conflicting revisions, private and restricted defaults, labels vs origin, stale and disputed records; ensure no unreviewed or sensitive records in MCP results including items carrying any `flags` value, and that unknown enum values are rejected. UI displays both origin and verification.

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Supersedes: earlier MVP assumptions where conflicting, only upon acceptance; no implementation authorised until Gate 0 recorded.
