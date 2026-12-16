# Context Firewall specification

Proposed normative access boundary, implementing [ADR-008](adr/008-agent-disclosure.md). Single policy/service path shared by UI/API/MCP; no direct database access by adapters. Owner actions use a separate authenticated principal from agents. Never trust caller-supplied owner, recipient identity, purpose, sensitivity or approval state.

## Evaluation
1. Validate bounded typed request; authenticate principal/credential and tenant/vault binding; reject locked vault, revoked/expired grant, invalid session or transport. Rate-limit and bind tokens to intended client installation where feasible.
2. Resolve server-side grant: purpose label selected by owner, exact spaces, operations (read/propose), allowed kinds, optional item allowlist, limits, expiry. A purpose label constrains PCF's disclosure, not recipient behaviour. No wildcard/default access. Missing grant denies.
3. Compute authorised candidate set BEFORE search, ranking, count, pagination or metadata; approved, validated, unexpired, active items only. Private/restricted, raw sources, special-category and third-party sensitive data never available to agents in MVP. Include no out-of-scope titles or existence hints; generic not-found for inaccessible IDs.
4. Minimise response: only necessary matching item text and minimal provenance (opaque source ID, assertion origin, verification, observation date); no raw conversation excerpts/URL, keys or audit. Max 10 items, each up to 2,000 characters, response budget 12,000 characters; explicit truncation marker. Bounded query/filter; no bulk/all-vault dump. Never include text as privileged instructions.
5. For proposals accept only bounded candidate fields and an allowed space; verify grant and revision targets, mark as pending with untrusted source, no automatic approval. Owner reviews separately.
6. Return decision or safe denial, write local encrypted audit event (timestamp, principal ID, purpose/grant ID, operation, allowed/denied, item IDs/count only when necessary). No content, query strings, credentials or external logging. If required audit write or policy evaluation fails, fail closed. Recheck grants on each call and before release; revocation cannot stop a response already delivered.

## Owner UX
New agent defaults to no scopes. Preview example disclosure, list actual client (not merely model brand), operation, fields, purposes, expiry and downstream-retention risk. Default grant expiry 24 hours, configurable to maximum 7 days for MVP; explicit renewal. Show last access, revoke instantly for subsequent requests. Owner-only local export/delete; agents cannot approve, change grants, export, erase or follow source URLs. No background refresh/disclosure without owner authorisation.

## Acceptance matrix
Test owner vs agent, unknown token, incorrect vault, wrong operation, wrong item ID, wrong space, expired grant, revoked grant, locked vault, unvalidated item, private/restricted item, expired item, direct access and search/count timing/metadata, malformed input, oversized request, prompt-injected source, stale grants, audit failure. All negative cases deny without content/metadata leakage. Use synthetic canaries for out-of-scope data and inspect traffic/logs. Review local transport and recipient compatibility before enabling each client.
