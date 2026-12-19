# ADR-008: Agent access and Context Firewall

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering and relevant security/privacy reviewers to be named.  
Gate 0 local baseline decision 8 of 15 (ADR-010–015 are future design contracts).

## Context
AI client identity is not a blanket right to all data. Purpose and downstream processing differ by recipient.

## Evaluation pipeline (every call)
```mermaid
flowchart TD
  R["Request (any transport)"] --> A{"principal + scoped credential<br/>+ vault binding + lock"}
  A -->|fail/locked/expired| D["Deny"]
  A --> G{"grant: purpose, spaces,<br/>kinds/items, ops, expiry"}
  G -->|missing/revoked/expired| D
  G --> C{"eligible candidate set<br/>BEFORE search/count/rank"}
  C -->|"private·restricted·flagged·<br/>pending·expired·out-of-scope"| D
  C --> M["minimise: ≤10 items,<br/>≤2k each, ≤12k total"]
  M --> AU{"audit write"}
  AU -->|fail| D
  AU --> OK["Release + owner-visible audit"]
  D --> OK2["Safe denial, no metadata leak"]
```

## Decision recommended
**Centralise policy in Context Firewall (CONTEXT-FIREWALL.md).** Per-installation, expiring credential; owner chooses purpose label, space, kind/item scope and read/propose operation. Default no grant; only approved, validated normal items eligible; restrict field output and rate/response budget. Filter before ranking/counts and check again before release. Proposals are untrusted and pending. Deny restricted/private, raw excerpts, direct DB, export/delete/approval/admin. Audit minimal allowed/denied events locally; fail closed. Revocation takes effect on subsequent calls, not already delivered data. No external extraction in MVP.

## Alternatives considered
All-vault token, per-provider shared credential and model-side policy only are unacceptable. Per-call interactive consent increases friction; opt for time-limited user grant plus preview and explicit renewal; more granular approval later.

## Consequences and residual risks
Grants cannot police what recipient does subsequently; provider may retain text. Short expiry/more friction accepted. ADR-013 requires the identical Firewall on future remote transports, including stale/offline-state denial; no remote implementation authorised. Same-user malicious client may circumvent app if host compromised; disclose trusted host assumption. A scoped credential authenticates the bridge installation (a pipe), not an attested client application — residual recorded; an arbitrary local process holding the credential is indistinguishable from the intended client until packaging/signing improvements under ADR-016. If the audit store is unavailable, deny the request and surface an owner-visible "policy unavailable" state — never silent fail-open or retry-loop. Audit retains opaque item IDs after item deletion (90-day audit retention); acceptable — IDs carry no content.

## Verification and approval evidence
Test per-agent disjoint scopes, cross-ID/search/count, token expiry/revocation, lock, audit failure, output budgets, blocked sensitive sources and prompt-injected text; owner can inspect actual recipient and grant.

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Supersedes: earlier MVP assumptions where conflicting, only upon acceptance; no implementation authorised until Gate 0 recorded.
