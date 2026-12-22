# CLAUDE

Contributor and agent guidance for this repository.

- Source of truth: follow `AGENTS.md` for all workflow and safety rules.
- Keep changes minimal, production-safe, and scoped to the requested files.
- Verify claims with command evidence before changing behavior.
- Never commit secrets, credentials, `.env` files, or private keys.
- Do not commit or push unless a human explicitly asks.
- For workflow edits, run local YAML parsing and `actionlint` on edited files.

If any guidance here conflicts with `AGENTS.md`, `AGENTS.md` wins.

## GitHub CLI check polling

- Do not run `gh run watch` or `gh pr checks --watch` concurrently across agents, shells, or repositories. If a long-running watcher is necessary, serialize it: only one active watcher for the shared GitHub account.
- Prefer spaced one-shot `gh pr checks` or `gh run view` calls. Coordinate polling ownership, avoid tight retry loops, and never report an in-progress check as passed.
- Concurrent watcher traffic can trigger GitHub HTTP 403/secondary rate limits. Stop duplicate watchers, respect `Retry-After` or rate-limit reset and back off before retrying; distinguish rate limiting from authorization failure. Do not log out, rotate credentials, or re-authenticate merely because a poll returned 403.
