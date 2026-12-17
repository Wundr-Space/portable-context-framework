# ADR-003: Data flows and runtime trust boundaries

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering and relevant security/privacy reviewers to be named.  
Gate 0 local baseline decision 3 of 15 (ADR-010–015 are future design contracts).

## Context
Remote assistants need context but opening an endpoint expands risks. Original plan assumed a remote MCP/API and OIDC.

## Bootstrap and disclosure flow
```mermaid
sequenceDiagram
  autonumber
  participant O as Owner
  participant UI as Browser UI
  participant S as Local service (loopback)
  participant B as MCP bridge
  participant C as AI client
  O->>S: first launch — setup credential read from private dir (0600)
  S->>UI: one-time exchange → HttpOnly SameSite=Strict session
  O->>UI: work (unlocked — OS account is trust anchor)
  C->>B: tool call (stdio)
  B->>S: request + scoped per-install credential
  S->>S: Context Firewall — grant, lock, scope, budget, audit
  S-->>B: minimised result or denial
  B-->>C: response
  O->>UI: lock
  UI->>S: lock → close DB handles, deny owner+agent, invalidate sessions
```

## Decision recommended
**Choose local app + local context service + encrypted SQLite + local MCP stdio bridge.** Owner UI served from loopback with one-time local bootstrap, owner-session cookies, strict exact Host/Origin checks, CSRF, no permissive CORS; no privileged unauthenticated HTTP endpoints. Local MCP bridge receives individually provisioned high-entropy scoped credential via OS-protected config/credential store; never shared admin key, no token passthrough. Bind only loopback and do not expose DB. Use owner-mediated selective disclosure to actual client/provider; no automatic external extraction, sync or public endpoint. Reject cloud-only clients unless independently approved transport is available.

**Owner bootstrap and sessions (specified):** first run generates a high-entropy setup credential written into the private vault directory (0600); the UI exchanges it once for an HttpOnly SameSite=Strict session cookie (Secure where transport permits), bound to the owner session; idle lock plus explicit lock. **Locked** closes DB handles, denies owner and agent calls, and invalidates sessions at next request. The OS account is the trust anchor for v0.1 — no separate vault passphrase is required unless the packaging decision ([ADR-016](016-runtime-packaging-update.md)) changes the trust model.

**Form factor:** the loopback-served browser UI is permitted for v0.1 only with the full hardening list implemented and tested; a packaged desktop shell is the evaluated alternative — the decision and its distribution/update implications are recorded under ADR-016 before Gate R.

**Shared-host boundary (disclosed):** loopback is shared across local OS users; a non-owner account on a multi-user machine can reach the port. Session credential, exact Host/Origin and rate limiting mitigate but do not eliminate this; v0.1 is restricted to single-owner machines and this limit is shown in setup UX.

**Demo client criteria:** two independent local-capable MCP clients required (e.g. Claude Desktop plus one of Windsurf/Devin-class, Cursor, or a minimal SDK reference client). An SDK reference client counts as "independent" only with explicit product-owner acceptance. Record actual client and SDK versions in evidence.

**Context capture (forward — already supported, not yet specified):** the grant operations are `read|propose`, so an agent may hold proposal rights without write rights. A session-summary write-back flow — agent emits an end-of-session summary which lands as a `Proposal` (`assertion_origin: inferred`, `agent_id` recorded, pending/unreviewed) for selective owner approval — is a product workflow on existing primitives, not a new trust boundary, and is deferred to the roadmap (issue #16). Two cautions recorded now: it is also a poisoning vector (a compromised agent could propose misleading context — covered by the pending-unreviewed default and no-share-until-reviewed rule, but owed a threat-register row when specified), and owner review fatigue is the main UX risk; auto-approval of proposals would violate the verification model and is not an acceptable shortcut. A related forward idea — per-session "relearn bundles" where the provider keeps no durable memory and relearns the owner from the vault each session — follows from the same disclosure model and is likewise deferred.

## Alternatives considered
Remote Streamable HTTP/OAuth expands access and metadata exposure, defer under ADR-013 until separate threat/DPIA and provider review. Browser-only local vault limits agent integrations. Direct file MCP bypasses policy; reject.

## Consequences and residual risks
Need compatible local clients and secure bootstrap/transport spike. Browser and agent processes on same OS are not fully isolated against malicious same-user malware. A scoped credential authenticates the bridge installation (a pipe), not an attested client application — any local process holding it is indistinguishable from the intended client; residual recorded, improved only by signed/packaged distribution. Remote ChatGPT connector cannot be promised; use two distinct local-capable MCP clients and document actual provider. Network/offline functionality still works for vault even when model client does not.

## Verification and approval evidence
Data-flow diagram with plaintext, keys, recipient and audit boundaries; test loopback-only, DNS rebinding, unauthenticated/cross-origin/missing-Origin calls, bootstrap flow, session invalidation on lock, shared-host boundary disclosure, no unexpected network egress; confirm two real compatible clients with synthetic data.

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Supersedes: earlier MVP assumptions where conflicting, only upon acceptance; no implementation authorised until Gate 0 recorded.
