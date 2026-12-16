# ADR-013: Remote MCP access and selective context disclosure

**Status: Proposed — strong recommendation, not accepted**  
Date: 16 December 2026  
Decision owner: PCF product owner; engineering, security and privacy reviewers to be named.  
Gate 0 forward-design decision 13 of 15; approval does not authorise cloud/mobile implementation or live data processing.

## Context
A mobile PCF app with locally decryptable context does not automatically enable a cloud-hosted AI assistant to call it. E2EE storage cannot answer arbitrary plaintext search while all trusted devices are locked/offline. Remote access is a separate disclosure and availability problem from sync.

## Recommended decision
**Keep the Context Firewall on an owner-controlled decrypting endpoint; transport is not authority.** Preserve ADR-008 for every adapter and classify actual recipient and retention. Prefer native device access and explicit selective disclosure first, followed by an opt-in owner-operated always-on node (at home or private infrastructure under the owner's control) with encrypted vault and policy. For remote MCP, use an authenticated outbound connection/tunnel or reviewed remote ingress, end-to-end protected to the trusted endpoint where feasible; a relay handling plaintext would be a new recipient/trust boundary. Do not expose local loopback service directly on the internet. A node that decrypts adds host/admin/build risks and requires its own assessment; it is not equivalent to opaque sync. No ambient unlock to make remote agents work.

| Mode | Recommendation / availability |
|---|---|
| PCF mobile app | Local search/review/edit while unlocked; explicit selection/share into another app where supported, disclose OS share/clipboard and recipient risks. No automatic injection or universal mobile MCP promise. |
| Device-mediated MCP | Later: authenticated request delivered to a trusted, unlocked and reachable owner device, which evaluates policy and consent; locked/offline/uncertain authorisation -> deny. |
| Owner-operated context node | Later: optional always-on trusted endpoint for access while phone/Mac offline, separately enrolled and policy-controlled; availability depends on node and lock state. |
| Limited context capsule | Later: owner deliberately selects a minimal approved snapshot for named recipient/purpose and expiry, encrypted to intended recipient or released by scoped trusted node; no general vault query. Expiry governs future PCF-mediated release, not recipient-retained copies. |
| Wundr/cloud-readable context engine | Reject as default Personal mode. Any proposed managed plaintext computation is a different custody model requiring new explicit opt-in, ADR, threat model, DPIA and release approval; never a fallback when owner device is offline. |

Remote authorisation: conform to supported current MCP transport/authorisation specification (evaluated revision: 2026-07-28; note Dynamic Client Registration is being displaced by Client ID Metadata Documents — re-check the current revision before implementation), validate issuer, intended audience/resource, client identity, expiry and scopes, use short-lived credentials and applicable OAuth protections (including PKCE/consent for applicable flows); no token passthrough or accepting tokens for another service.

**Recorded open question:** the device-mediated delivery channel — how a remote request reaches a trusted, unlocked, reachable owner device (owner-initiated outbound persistent connection, push-notification-mediated wakeup, or polling) — is unspecified and is a genuine design problem not solved by OAuth. It must be resolved in the remote-MCP design review before any implementation; do not assume it exists. Bind connection, principal, vault, grant and actual destination; separate upstream credentials. Apply per-request policy, bounds, expiry, audit and revocation recheck before release; no broad grant or unrestricted source retrieval. Deny locked device, stale/divergent membership/authorisation, missing audit and unauthorised recipient. No sending restricted/private or flagged sensitive data to agents; no remote approval/admin/delete/export by agents. No public unauthenticated ingress; rate limits/abuse and network/DNS/SSRF/relay protections reviewed. No guarantees of provider retention/deletion once disclosed.

## MVP contract (after Gate 0)
Existing local stdio and owner transport invoke a common typed service/Firewall. Keep business rules, principal and policy separate from transport, local grant issuance and OS session. Demonstrate identical deny semantics for two local clients; no remote server, tunnel, OAuth infrastructure, capsules or mobile development in v0.1. No assumption that any named cloud UI or mobile app supports our transport; record exact client versions and capabilities later.

## Alternatives / consequences
Reject giving sync provider keys or weakening grants to support remote AI availability. Explicit user selection or always-on owner node adds friction/operations. Current products expose different remote integration paths; verify actual support rather than equating API capabilities with consumer mobile UI. See [MCP authorisation security considerations](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx) and [OpenAI API MCP guide](https://developers.openai.com/api/docs/guides/tools-connectors-mcp).

## Evidence / future release blockers
Gate 0: trust boundary, transport independent policy contract and availability limits reviewed. Later: real client compatibility matrix, synthetic token/audience/replay/relay/cross-vault/expired/revoked/locked/stale/malformed tests, verified no leakage in transit/relay, independent security review, recipient disclosure assessment, updated DPIA and Gate C. See [ADR-008](008-agent-disclosure.md), [ADR-010](010-encrypted-multi-device-sync.md).

## Decision record
- Owner: pending
- Reviewers and date: pending
- Evidence links: pending
- Accepted residual risks / conditions: pending
- Implementation: deferred beyond local MVP; review again before sync/mobile/remote release.
