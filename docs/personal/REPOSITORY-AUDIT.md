# Static repository audit
Reviewed main README, Developer Edition README, MCP README/package, src/index.ts, lib/storage.ts, lib/types.ts, schemas/tool-schemas.ts, all three tools and test.ts; directory listings for landing and context-data. No execution or dependency scan performed.
- storage.ts joins caller-controlled project into filesystem path for reads/writes; index.ts casts arguments rather than validating. Potential traversal; reject invalid slugs, enforce resolved containment and reject symlinks; test both read/write.
- JSON plaintext in repo-relative context-data; gitignore only log/tmp. Never store personal data there; inspect tracked files/history for secrets without reproducing them. Rotate exposed credentials if found; history rewrite requires owner approval.
- No auth or per-agent policy in legacy stdio implementation; local OS trust only. Never expose legacy server remotely.
- No delete, revision, provenance approval or retention controls; implement in Personal separately.
- query-context loads all files and uses unbounded caller limit; cap inputs/results; validate malformed records. Timeline mixes UTC date and local time; use UTC consistently.
- test.ts logs success without assertions and writes persistent fixtures. Replace with isolated temp-dir tests.
- node_modules/build tracked; remove from index on implementation branch and add ignores, retain lockfiles. Package MIT vs root Apache-2.0: obtain owner confirmation before changing notices.
- Node >=18 and SDK ^1.0.4 baseline; select supported Node LTS, update SDK after compatibility review, npm audit and lockfile checks.
- Landing is Next.js; no detailed UI source audit yet. Reuse only after build and accessibility review.
