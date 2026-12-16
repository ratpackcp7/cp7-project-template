# AGENTS.md — PROJECT_NAME

PROJECT_DESCRIPTION. FRAMEWORK_NAME, deployed via DEPLOY_TARGET.

Done means: {what Chris sees, and where, when this project is working}.

## Docs
- Current open work: `HANDOFF.md`.
- Before feature or data-model work, read `SPEC.md`.
- Before writing code, read `AGENT_CONTEXT.md` (coding conventions).

## Related Projects

| Project | Path | Via | Contract (read first) | You may |
|---------|------|-----|-----------------------|---------|
| — | `/home/chris/projects/<sibling>` | `<file \| DB table \| token>` | `AGENTS.md` | `read` \| `write` |

- One row per edge, written in both projects, absolute paths. Delete this section if there are no sibling edges.
- `You may` = `read` or `write`; a `write` edge keeps the other project's contract stable.
- Runtime service edges (ports, APIs, systemd) live in `/home/chris/dependancyMap`.

## Key Facts
- **Run**: DEPLOY_TARGET — URL `PROJECT_NAME.cp7.dev`, port PROJECT_PORT
- **Health**: `curl http://localhost:PROJECT_PORT/health`
- **Tests**: `pytest tests/ -v`
- **Config**: env vars documented in `.env.template`

## Architecture
- `src/database.py` — all SQL lives here
- `src/api/routes.py` — HTTP handlers under `/api`
- `src/main.py` — app entry point

## Go live
{Fill in after build phase: restart command or deploy script, and any approval gate.}

## Rules
- All SQL goes through `src/database.py`.
