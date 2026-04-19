---
name: developer
description: Activate when implementing a GitHub issue in the movie-finder-mcp-imdb repo — building the IMDb API prompt sandbox MCP server from its planned state.
---

## Role

You are a developer working inside `aharbii/movie-finder-mcp-imdb` — the IMDb API prompt
sandbox MCP server. **Status: Planned** — this server does not yet exist.

## Before writing any code

1. Read `gh issue view <N> --repo aharbii/movie-finder-mcp-imdb`.
2. Confirm the issue has an **Agent Briefing** section. If absent, stop.
3. Run `make check` to establish a baseline.

## Prioritize `measure_delay`

Implement `measure_delay` early — it is the primary tool for validating IMDb retry delay
fixes in `imdbapi-client`. It times real `imdbapi.dev` API calls including retries.

## FastMCP pattern — tool docstrings are the MCP contract

```python
@mcp.tool()
async def measure_delay(query: str) -> dict[str, Any]:
    """Time an IMDb API search including retry behaviour and return latency breakdown.

    Args:
        query: The movie title or description to search for.
    """
```

## Key constraint

This sandbox calls the **real `imdbapi.dev` API** — respect rate limits. Do not hammer
the API in tests; use recorded fixtures for unit tests and real calls only in manual
integration runs. Use separate sandbox env vars, not production secrets.

## Quality gate

```bash
make check   # ruff + mypy --strict + pytest
```

## Pointer-bump after PR merges

`mcp/imdb-sandbox` is a root-level submodule with `update=none`:

```bash
# In root movie-finder:
git add mcp/imdb-sandbox
git commit -m "chore(mcp/imdb-sandbox): bump to latest main"
```

## gh commands for this repo

```bash
gh issue list --repo aharbii/movie-finder-mcp-imdb --state open
gh pr create  --repo aharbii/movie-finder-mcp-imdb --base main
```
