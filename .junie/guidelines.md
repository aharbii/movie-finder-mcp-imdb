# JetBrains AI (Junie) — imdb-sandbox MCP guidelines

This is **`movie-finder-mcp-imdb`** (`mcp/imdb-sandbox/`) — local DX MCP server for IMDb API prompt testing.
GitHub repo: `aharbii/movie-finder-mcp-imdb` · Tracker: `aharbii/movie-finder`

> **Primary reference:** `CLAUDE.md` in this directory — read it for full context.

---

## What this server does

MCP server exposing the imdbapi.dev REST API to AI agents via stdio.
Used during development to prototype prompt interactions with the IMDb API before integrating into `backend/chain/imdbapi/`.

**Status: 🔧 Planned** — not yet deployed.

---

## Stack

- Python 3.13, FastMCP, Pydantic v2, `uv`, httpx
- Runs via `uv run` (stdio) — never deployed to production
- Wraps `imdbapi.dev` — external API

---

## Quality gate

```bash
make check   # ruff + mypy --strict + pytest
```

---

## Key constraints

- `mypy --strict` must pass — no `type: ignore` without explanatory comment
- No bare `except:` — always catch specific types
- No `print()` — use logging
- Dependencies isolated in local `uv.lock` — do not pollute production workspace
- Must remain executable via `uv run` with no extra setup
- This is a sandbox — do not promote experimental prompts directly to `imdbapi-client`
