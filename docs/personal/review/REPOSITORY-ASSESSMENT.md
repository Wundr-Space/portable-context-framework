# Repository assessment — PCF Personal Gate 0

**Status: independent assessment for human review, 16 December 2026.** Reviewed `pcf-personal/mvp` HEAD (`eba329b`) plus all remote branches; extends the static [REPOSITORY-AUDIT](../REPOSITORY-AUDIT.md) with executed checks (build, test, file inspections, spike installs in `/tmp` with synthetic data). No code changes made.

## 1. What exists

| Area | Content | Relevance to PCF Personal |
|---|---|---|
| `docs/` + `PCF-CHARTER.md` | Charter, design principles, 15 proposed ADRs, security/privacy/schema/UX specs, roadmap, DPIA, threat model | **Directly reusable** — the substantive asset of this repo. Docs quality is high; recommendations elsewhere in this review target amendments, not rewrites |
| `mcp-server/` | Dev-edition TypeScript MCP stdio server: 3 tools (`add_context`, `query_context`, `get_timeline`), JSON file storage, ~430 LOC source | **Partial reuse** — proves the MCP stdio plumbing pattern and SDK integration; the domain (development-session context, plaintext JSON files, no auth) is different and must not carry over its trust model |
| `landing/` | Next.js 16 / React 19 / Tailwind marketing site | Out of MVP scope; reuse for owner UI **not recommended** — a marketing site and a loopback vault UI share little beyond React |
| `context-data/` | `.gitkeep`, one clearly-synthetic EXAMPLE session, two generated test fixtures | Synthetic only, no secrets found; keep EXAMPLE, drop generated fixtures from tracking |
| `codex/implement-azure-devops-integration-for-mcp-6gkbwk` (branch, unmerged) | Adds `generate-backlog` tool to legacy server | Keep isolated per audit; same input-validation gaps presumably apply; not MVP scope |

## 2. Verified code findings (legacy `mcp-server`)

Confirmed by reading and, where noted, execution — consistent with the static audit:

| # | Finding | Evidence | Severity for Personal |
|---|---|---|---|
| F1 | **Path traversal**: `session.project` (caller-controlled) is joined into read/write paths with no slug validation, containment check or symlink rejection | `lib/storage.ts` `saveSession`/`loadAllSessions` — `path.join(CONTEXT_DATA_DIR, 'projects', session.project, …)`; `index.ts` casts args without validation | Would be critical if reused; **do not port this pattern** |
| F2 | **No runtime input validation**: `args as unknown as X` casts; unbounded `limit`; `loadAllSessions` reads every file | `index.ts:57-94`, `query-context.ts` | Replace with schema-validated bounded requests (zod exists in dep tree via SDK) |
| F3 | **No assertions in tests**: `test.ts` logs output, prints "All Tests Passed", and writes persistent fixtures into the repo | Executed — confirmed it created `context-data/projects/test-project/sessions/2026-12-16T*.json` | Replace with a real runner (vitest/node:test), temp dirs, negative tests |
| F4 | **Plaintext context under repo root**: `context-data/` is inside the checkout | `storage.ts` `ROOT_DIR = path.resolve(__dirname, '../../..')` | Personal vault must live in a private OS dir — design already says so |
| F5 | **Tracked generated files**: ~5,300 files under `mcp-server/node_modules` and `build/` committed; no root `.gitignore` exists | `git ls-files` count | Remove from index, add ignores, keep lockfile (P01) |
| F6 | **Stale floors**: `engines >=18` (Node 18 EOL Apr 2025); `@modelcontextprotocol/sdk ^1.0.4` vs latest 1.32.2 (installed 1.24.3) | `package.json`, npm registry | Raise to Node ≥24, SDK ^1.32.x in P01 |
| F7 | **Licence inconsistency**: root Apache-2.0 vs `mcp-server` MIT | `LICENSE`, `package.json` | Owner decision; do not change unilaterally (per audit) |
| F8 | **Timezone mixing**: `getTimeline` derives date from `toISOString` (UTC) but time from `toTimeString` (local) | `get-timeline.ts:43-44` | Fix in P01 or leave legacy-isolated |
| F9 | **No auth/policy on legacy tools** — by design for dev-edition; never expose remotely | `index.ts` | Keep isolated; never mount legacy tools on the Personal vault |
| F10 | **No secrets in tracked files or suspicious filenames in history** | grep for common secret patterns + history filename scan | Clean; deeper scanner (gitleaks) belongs in CI |

## 3. Reuse decision

**The repository is a suitable foundation — primarily as a documentation and governance base, not as a code base.** The Personal engine is effectively greenfield:

| Component | Reuse? | Notes |
|---|---|---|
| MCP stdio server skeleton (`index.ts` registration pattern, StdioServerTransport) | Reuse as **reference pattern** for the Personal bridge (#12) | Rebuild handlers against the Firewall; do not share code paths with legacy tools |
| `storage.ts` file store | **Replace** | SQLCipher per ADR-002; traversal pattern must not be ported |
| TypeScript strict config | Reuse with minor updates (target/module for current LTS, `NodeNext`) | — |
| `test.ts` approach | **Replace** with vitest or node:test + temp dirs + assertions | — |
| Landing site | Not used in MVP runtime | — |
| Docs/ADRs/specs | Reuse directly | — |

## 4. Deviation, debt and risk summary

- **Architectural deviations:** none from the proposed Personal architecture (no Personal code exists yet); legacy deviates from the proposed model in exactly the ways the audit lists (plaintext files, no policy, repo-local data) — acceptable for a prototype, must stay isolated.
- **Technical debt:** tracked `node_modules`/`build`, no `.gitignore`, assertion-less tests, stale engine/SDK floors, licence mismatch, committed generated fixtures.
- **Dependency/licensing risks:** legacy tree is tiny (SDK + zod transitively); known licensing landmine for the *new* stack is `@signalapp/sqlcipher` (AGPL-3.0-only — exclude). New deps validated: `@journeyapps/sqlcipher` BSD-3, `age-encryption` BSD-3, `@napi-rs/keyring` MIT, `better-sqlite3-multiple-ciphers` MIT.
- **Test coverage:** effectively zero (no assertions anywhere; landing untested).
- **Simplification opportunities:** (a) single deployable unit (service + UI + bridge) rather than separate packages for v0.1; (b) keyword/FTS5 search only — no embedding infra; (c) keep legacy untouched behind isolation rather than "hardening" beyond the minimal P01 fixes that CI/secrets hygiene require.

## 5. Recommendation

Proceed on this repository. P01 scope is correct: minimal legacy hardening (F1/F2/F3-class fixes), remove tracked generated dirs, add `.gitignore`, raise engine/SDK floors, resolve licence question with owner, keep legacy isolated from the Personal vault. Personal implementation is new code in a new module area — carry over only the stdio-plumbing pattern and the docs.
