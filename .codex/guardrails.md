# Codex Guardrails

- Never commit secrets; require env vars and provide `.env.example`.
- Gate any `/internal/*` route behind `Authorization: Bearer ${SHARED_KEY}`.
- If a change touches auth, crypto, storage, or permissions:
  - open a PR (do not push to main)
  - include Security Notes + Test Plan
  - add/extend tests
- Prefer parameterized queries, input validation, sane defaults, and rate limits.
- Respect SI naming: `NODE_ID`, `NODE_ROLE`, `sentinel-*` prefixes, `internal/` for trusted RPC.
- Use conventional commits and unified diffs.
