# ADR-003: Data flows and runtime trust boundaries

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering and relevant security/privacy reviewers to be named.  
Gate 0 local baseline decision 3 of 13 (ADR-010–013 are future design contracts).

## Context
Remote assistants need context but opening an endpoint expands risks. Original plan assumed a remote MCP/API and OIDC.

## Decision recommended
**Choose local app + local context service + encrypted SQLite + local MCP stdio bridge.** Owner UI served from loopback with one-time local bootstrap, owner-session cookies, strict exact Host/Origin checks, CSRF, no permissive CORS; no privileged unauthenticated HTTP endpoints. Local MCP bridge receives individually provisioned high-entropy scoped credential via OS-protected config/credential store; never shared admin key, no token passthrough. Bind only loopback and do not expose DB. Use owner-mediated selective disclosure to actual client/provider; no automatic external extraction, sync or public endpoint. Reject cloud-only clients unless independently approved transport is available.

## Alternatives considered
Remote Streamable HTTP/OAuth expands access and metadata exposure, defer under ADR-013 until separate threat/DPIA and provider review. Browser-only local vault limits agent integrations. Direct file MCP bypasses policy; reject.

## Consequences and residual risks
Need compatible local clients and secure bootstrap/transport spike. Browser and agent processes on same OS are not fully isolated against malicious same-user malware. Remote ChatGPT connector cannot be promised; use two distinct local-capable MCP clients and document actual provider. Network/offline functionality still works for vault even when model client does not.

## Verification and approval evidence
Data-flow diagram with plaintext, keys, recipient and audit boundaries; test loopback-only, DNS rebinding, unauthenticated/cross-origin calls, no unexpected network egress; confirm two real compatible clients with synthetic data.

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Supersedes: earlier MVP assumptions where conflicting, only upon acceptance; no implementation authorised until Gate 0 recorded.
