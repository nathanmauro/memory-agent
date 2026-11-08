# AGENTS.md — Memory Agent

## Project Overview

MCP server providing persistent structured memory for AI coding agents.
Python 3.11+, SQLite + FTS5, local or cloud LLM backend.
Pydantic models for validation; otherwise procedural.

## File Layout

| File / Directory          | Purpose                                                      |
|---------------------------|--------------------------------------------------------------|
| `src/mcp_memory_agent/server.py` | Entry point: calls `init_db()`, runs `mcp.run()`     |
| `src/mcp_memory_agent/tools.py` | MCP `FastMCP` app + 14 `@mcp.tool()` functions        |
| `src/mcp_memory_agent/db.py` | DB config, FTS/query helpers, archive/hot/proposal paths |
| `src/mcp_memory_agent/llm.py` | LLM dispatch (Ollama / LM Studio / Bedrock / Codex), JSON extractors, ranking |
| `src/mcp_memory_agent/hook_handler.py` | CLI entry for client lifecycle hooks (`inject-context`, `record`, `summarize-session`, `finalize-session`, `sweep`, `curator`); always exits 0 |
| `src/mcp_memory_agent/integrations/` | Claude and Codex installer adapters                |
| `src/mcp_memory_agent/install.py` | Idempotent installer: `--client claude`, `--client codex`, or `--client both` |
| `src/mcp_memory_agent/models/` | Pydantic models package                               |
| `tests/test_integration.py` | Integration tests (live LLM)                            |
| `tests/test_validation.py` | Local validation tests (mocked LLM)                     |
| `docs/`                   | Design specs                                                 |

Transient state:

- `~/.claude/memory/memory.db` — default persistent SQLite store; override root with `MEMORY_AGENT_HOME`.
- `<MEMORY_AGENT_HOME>/sessions/<session_id>.jsonl` — transient per-session transcript buffer.
- `<MEMORY_AGENT_HOME>/archive/sessions/<scope>/<session_id>.jsonl` — cold archived transcript source of truth.
- `<MEMORY_AGENT_HOME>/hot/<scope>.md` — bounded hot memory file.

## Dependencies

Runtime packages are declared in `pyproject.toml`: `mcp` (MCP Python SDK) and `pydantic`. `boto3` only if using the Bedrock backend; the Codex backend requires a working Codex CLI. Install manually with:

```sh
pip install "mcp[cli]" pydantic
# optional: pip install boto3
```

## Build / Run / Test Commands

```sh
# Run the MCP server (no build step)
python -m mcp_memory_agent

# Idempotent install: registers MCP server + writes hook entries
python -m mcp_memory_agent.install --client claude
python -m mcp_memory_agent.install --client codex

# Run ALL integration tests (live LLM — defaults to Ollama, set LLM_BACKEND to switch)
python tests/test_integration.py

# Run local validation tests (mocks the LLM; no network)
python tests/test_validation.py

# Run a SINGLE integration test — edit tests/test_integration.py:
#   1. Find the `tests = [...]` list near line 301
#   2. Replace with a single-element list, e.g.: tests = [test_store_basic]
#   3. Run: python tests/test_integration.py
```

No linter, formatter, CI pipeline, or pre-commit hooks are configured.
Follow PEP 8 conventions manually.

## Key Infrastructure

- **Database:** SQLite with FTS5 (optional — degrades gracefully)
- **LLM:** Ollama (default, `qwen2.5:14b`), LM Studio (`lm-studio` or `lmstudio`), Amazon Bedrock (`us.anthropic.claude-3-5-haiku-20241022-v1:0`), or Codex (`codex exec`) via `LLM_BACKEND` env
- **Auth:** none for Ollama or LM Studio; AWS credentials via `~/.aws/credentials` or `AWS_PROFILE` for Bedrock; Codex CLI auth for Codex
- **Config:** `MEMORY_AGENT_HOME`, `LLM_BACKEND`, `OLLAMA_URL`, `OLLAMA_MODEL`, `LM_STUDIO_URL`, `LM_STUDIO_MODEL`, `LM_STUDIO_MAX_TOKENS`, `AWS_REGION`, `BEDROCK_MODEL`, `CODEX_BIN`, `CODEX_MODEL`, `CODEX_REASONING`, `CODEX_TIMEOUT`
- **MCP tools:** `memory_store`, `memory_query`, `memory_index`, `memory_get`, `memory_pin`, `memory_unpin`, `memory_list`, `memory_timeline`, `memory_forget`, `memory_session_search`, `memory_session_get`, `memory_hot_read`, `memory_hot_edit`, `memory_consolidate`

## Code Style

### Imports

Stdlib first, then third-party, then local modules, separated by blank lines.
Alphabetical within groups. All at module top level. No relative imports. No `from __future__`.

```python
import json
import os
import sqlite3

from mcp.server.fastmcp import FastMCP

import db
import llm
from models import MemoryRecord, MemoryMetadata
```

### Naming Conventions

| Element             | Convention         | Examples                                   |
|---------------------|--------------------|--------------------------------------------|
| Files               | `snake_case`       | `server.py`, `test_integration.py`         |
| Functions           | `snake_case`       | `get_db()`, `llm_call()`, `memory_store()` |
| Variables           | `snake_case`       | `mem_id`, `fts_query`, `merged_content`    |
| Constants           | `UPPER_SNAKE_CASE` | `DB_PATH`, `AWS_REGION`, `BEDROCK_MODEL`   |
| Temp/loop vars      | Short `snake_case` | `m`, `r`, `row`, `idx`                     |

Pydantic model classes use `PascalCase` (e.g. `MemoryRecord`, `MemoryMetadata`).

### Type Annotations

- Annotate function signatures (params + return). Do NOT annotate locals.
- Use PEP 585 lowercase generics: `list[dict]`, not `List[Dict]`.
- Only import `Annotated` from `typing` — no `Optional`, `Union`, `Any`.
- Use Pydantic `BaseModel` for validated data structures. No dataclasses, TypedDicts, or NamedTuples.
- Use `Annotated` with `BeforeValidator` for reusable field-level validation.

```python
def rank_memories(query: str, candidates: list[MemoryRecord], limit: int) -> list[MemoryRecord]:
```

### Error Handling — Defensive, Never-Crash

- **LLM calls:** Always `try/except Exception`, return sensible defaults on failure.
- **FTS operations:** `try/except sqlite3.OperationalError: pass` on every FTS read/write.
  FTS is optional — fall back to LIKE queries silently.
- **No custom exceptions.** No `raise`. Errors are absorbed locally with fallbacks.
- Consolidation failures: `except Exception: continue` (skip action, keep going).

```python
# LLM call with fallback
try:
    raw = llm_call(system, user)
    result = json.loads(raw[raw.find("{"):raw.rfind("}") + 1])
except Exception:
    pass
return default_value

# Optional FTS operation
try:
    conn.execute("INSERT INTO memories_fts ...")
except sqlite3.OperationalError:
    pass
```

### Functions

- All `def` — no lambdas, no async/await (boto3 is blocking).
- Access module-level globals directly (`DB_PATH`, `bedrock`, `mcp`).
- MCP tools: decorated `@mcp.tool()` with docstrings containing `Args:` sections.
- Use default parameter values for optional args: `scope: str = "global"`.

### Docstrings and Comments

- Module-level docstrings at top of file (triple-quoted).
- MCP tool functions: docstrings with `Args:` (one line per arg, no types in docstring).
- Internal helpers: no docstrings required.
- Inline comments for non-obvious logic. No TODO/FIXME/HACK in production code.

### Module Responsibilities

| Module               | Owns                                                       |
|----------------------|-------------------------------------------------------------|
| `models/types.py`    | `VALID_CATEGORIES`, validator functions, `Annotated` aliases|
| `models/memory.py`   | `MemoryRecord`, `MemoryMetadata`                            |
| `models/options.py`  | `MemoryQueryOptions`, `MemoryListOptions`                   |
| `models/consolidation.py` | `ConsolidationAction`, `ConsolidationResult`           |
| `db.py`              | `DB_DIR`, `DB_PATH`, `SESSIONS_DIR`, archive/hot/proposal paths, `STOP_WORDS`, all DB helpers, session-buffer/archive iteration |
| `llm.py`             | `LLM_BACKEND`, Ollama + LM Studio + Bedrock + Codex dispatch, `llm_call`, JSON extractors, ranking |
| `tools.py`           | `mcp` (FastMCP app), all `@mcp.tool()` functions, `_insert_memory`, `_gather_candidates` |
| `hook_handler.py`    | All client lifecycle handling; reuses `tools._insert_memory` so dedup/merge stays consistent |
| `server.py`          | Entry point only: `init_db()` + `mcp.run()`                 |

### Data Patterns

- DB rows: fetch as `sqlite3.Row`, convert via `MemoryRecord.from_row(r)`.
- UUIDs: `str(uuid.uuid4())`
- Timestamps: `datetime.now(timezone.utc).isoformat()`
- JSON from LLM: `extract_json_object(raw)` / `extract_json_array(raw)`, then `Model.model_validate()`
- Config: `os.environ.get("KEY", "default")`

### Testing Patterns

- Tests are plain functions (no framework, no decorators, no classes).
- Report with `ok(name)` / `fail(name, reason)` helpers.
- All test data uses `scope="__test__"` for isolation.
- Patch module globals at the source: `db.DB_PATH = TEST_DB`, `llm.llm_call = mock_fn`.
- Cleanup removes all `__test__` scope data; test DB deleted after run.
- Tests run sequentially from a list; exceptions caught by runner. Exit 0/1.

## Architecture reference

### What This Is

An MCP server that gives coding agents persistent, structured memory. SQLite + a local or cloud LLM handle storage, categorization, dedup/merge, and relevance ranking. No vector databases or embeddings.

The server is registered in `~/.mcp.json` and started automatically by Claude Code.

### Commands

```bash
# Run the server directly (debugging)
.venv/bin/python -m mcp_memory_agent

# Integration tests — exercise the live LLM. Default backend is Ollama (qwen2.5:14b);
# set LLM_BACKEND=lm-studio, bedrock, or codex to switch.
.venv/bin/python tests/test_integration.py

# Pure-local validation tests — patch llm.llm_call with a mock, no LLM required.
.venv/bin/python tests/test_validation.py

# Run a single integration test: edit the `tests = [...]` list near the bottom
# of tests/test_integration.py to a single-element list, then re-run.
```

No build step, linter, formatter, or CI is configured. See `AGENTS.md` for code-style conventions (imports, naming, type annotations, defensive error handling).

### Architecture

The codebase is small and procedural; `models/` is the only package.

| File / Dir                | Role                                                          |
|---------------------------|---------------------------------------------------------------|
| `src/mcp_memory_agent/server.py` | Entry point: `db.init_db()` then `mcp.run()`.       |
| `src/mcp_memory_agent/tools.py` | `FastMCP` app + 14 `@mcp.tool()` handlers, plus `_insert_memory` / `_gather_candidates` shared helpers. |
| `src/mcp_memory_agent/db.py` | SQLite path/init, FTS upsert/delete, query-term extraction, archive and lifecycle helpers. |
| `src/mcp_memory_agent/llm.py` | LLM dispatch (Ollama / LM Studio / Bedrock / Codex), JSON extraction, ranking. |
| `src/mcp_memory_agent/hook_handler.py` | Client hook entrypoint: `inject-context`, `record`, `summarize-session`, `finalize-session`, `sweep`, `curator`. Always exits 0. |
| `src/mcp_memory_agent/integrations/` | Claude and Codex installer adapters.                |
| `src/mcp_memory_agent/install.py` | Idempotent installer for Claude, Codex, or both.     |
| `src/mcp_memory_agent/models/` | Pydantic models + reusable `Annotated` validators.    |
| `tests/test_integration.py` | Live-LLM tests, isolated to `memory_test.db` + `__test__` scope. |
| `tests/test_validation.py` | Local tests; mocks `llm.llm_call`, uses tempdir DB + sessions/archive dirs. |

#### LLM backend

`llm.llm_call(system, user)` dispatches based on `LLM_BACKEND`:

- `ollama` (default): POSTs to `OLLAMA_URL` (default `http://localhost:11434`), model `OLLAMA_MODEL` (default `qwen2.5:14b`).
- `lm-studio` / `lmstudio`: POSTs to the OpenAI-compatible `LM_STUDIO_URL` (default `http://localhost:1234`), model `LM_STUDIO_MODEL` (default `qwen3-4b-instruct-2507-mlx`), with `LM_STUDIO_MAX_TOKENS` (default `4096`).
- `bedrock`: lazy `boto3` client, `BEDROCK_MODEL` (default `us.anthropic.claude-3-5-haiku-20241022-v1:0`), `AWS_REGION` (default `us-east-1`), `AWS_PROFILE` optional.
- `codex`: shells out to non-interactive `codex exec` for cloud summarization, with `CODEX_BIN` (optional explicit binary path), `CODEX_MODEL` (empty uses the Codex CLI default), `CODEX_REASONING` (default `low`), and `CODEX_TIMEOUT` seconds (default `180`).

LLM responses are parsed with `extract_json_object` / `extract_json_array` (find first `{...}` / `[...]`), then validated through Pydantic models. LLM failures are swallowed and fall back to safe defaults — no `raise` propagates out of `llm.py`.

#### Database

SQLite defaults to `~/.claude/memory/memory.db`, WAL mode, with `MEMORY_AGENT_HOME` available for client-neutral storage. Core tables are `memories` plus `memories_fts` for warm memory search and `session_archive` plus `session_archive_fts` for cold transcript search. FTS is treated as optional — every FTS write/read is wrapped in `try/except sqlite3.OperationalError: pass` so the server still works on builds without FTS5.

Tests patch `db.DB_PATH` before calling `db.init_db()` to redirect to a test DB.

#### Data flow

- **`memory_store`** — load up to 30 most-recent memories in scope, ask LLM for `{category, tags, importance, merge_with_id?, merged_content?}`. If a merge is suggested, `UPDATE` the existing row; otherwise `INSERT` a new UUID. Both paths upsert into FTS. The body lives in `tools._insert_memory` so `hook_handler` shares it.
- **`memory_query`** — `tools._gather_candidates` runs FTS5 MATCH first (terms extracted via `extract_search_terms`, stop words filtered, punctuation stripped to avoid MATCH syntax errors). If FTS returns < 5 rows, supplement with a LIKE fallback. Candidates are then re-ranked by the LLM (`rank_memories`), truncated to `limit`, and marked accessed. Defaults to `status="active"`; pass `status="stale"`, `status="archived"`, or `status=""` when deliberately reviewing older records.
- **`memory_index`** — same `_gather_candidates` flow as `memory_query` but **no** LLM rerank. Returns one compact line per hit (id8, category, importance, tags, snippet) and marks returned rows accessed. Use to scan many candidates cheaply. Defaults to active memories.
- **`memory_get`** — accepts a list of full UUIDs or 8-char prefixes (each resolved via `db.resolve_memory_id`). Returns full `MemoryRecord.format()` for each found id and marks returned rows accessed.
- **`memory_pin` / `memory_unpin`** — set or remove startup-injection privilege. Pinning also reactivates the memory and refreshes `updated_at`.
- **`memory_list`** — pure DB query, no LLM. Defaults to active memories and accepts explicit `status`.
- **`memory_timeline`** — pure DB query ordered by `updated_at`. Bounded optionally by `before_iso` / `after_iso`. Switches to ASC ordering when `after_iso` is set. Defaults to active memories.
- **`memory_forget`** — accepts full UUID or first-8-char prefix; deletes from both tables.
- **`memory_session_search`** — searches archived session transcripts in cold storage.
- **`memory_session_get`** — thaws a full archived transcript by ID or prefix; ambiguous prefixes require a longer ID or scope.
- **`memory_hot_read` / `memory_hot_edit`** — read and safely edit bounded per-scope hot memory files.
- **`memory_consolidate`** — load all memories in a scope, ask LLM for `{actions: [merge|delete|update], summary}`, and write a proposal by default. With `apply=True`, back up the scope and apply each action best-effort.

#### Auto-capture flow (Claude Code hooks)

`install.py` registers four entries in `~/.claude/settings.json`:

- **`SessionStart` → `hook_handler.py inject-context`** — derives scope from `cwd` (basename of nearest `.git` toplevel, else basename of cwd, else `global`), injects bounded hot memory plus explicitly pinned active warm memories, and leaves broad warm memories or cold session pointers to pull-based tools. No LLM call.
- **`UserPromptSubmit` / `PostToolUse` → `hook_handler.py record --kind …`** — append a JSON line to `~/.claude/memory/sessions/<session_id>.jsonl`. Each `data` field is truncated to 500 bytes. Dumb, fast, no LLM.
- **`SessionEnd` → `hook_handler.py summarize-session`** — read the buffer, archive any non-empty session, skip warm-memory extraction if `< 3` records, otherwise call LLM with the transcript, parse `{session_summary, memories[], open_actions[]}`, and insert each via `tools._insert_memory` (memories dedup/merge via LLM metadata; open actions stored as `open_action`).

Every hook script ends with `exit 0`, and the Python entry wraps `main()` in `try/except Exception: pass` — a memory-agent fault cannot break a Claude Code session.

#### Schema

- Categories: `session_summary`, `code_decision`, `user_preference`, `project_knowledge`, `open_action` (normalized in `models/types.py`; unknown values fall back to `project_knowledge`).
- Scope: project name (e.g. `arduino`) or `global`. Test scope is `__test__`.
- Importance: 1–5 (5 = critical), clamped via Pydantic `BeforeValidator`.

### Conventions Worth Knowing Up Front

- Pydantic is used for **validation only** (input options, LLM output parsing, DB row mapping via `MemoryRecord.from_row`). The rest of the code is plain procedural Python with module-level globals (`mcp`, `DB_PATH`, etc.).
- Defensive style: LLM and FTS calls never raise outward. Add new ones the same way.
- New reusable validators go in `models/types.py` as `Annotated[..., BeforeValidator(...)]` aliases. See `AGENTS.md` § "Code Style" for full details.

### Known Quirks

- The design doc under `docs/superpowers/specs/` predates the Ollama backend and the hook-based auto-capture.
- FTS query terms are stripped of punctuation and short/stop words before being joined with `OR` — anything shorter than 3 chars or in `db.STOP_WORDS` is dropped.
- `hook_handler.py` reuses `tools._insert_memory`, which calls `llm.extract_memory_metadata`. If Ollama is down during SessionEnd, the LLM call returns empty, the summarizer logs nothing, and the session buffer is removed anyway — by design, so the buffer dir doesn't grow unbounded.
