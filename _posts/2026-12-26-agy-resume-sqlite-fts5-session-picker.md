---
layout: post
title: "A 100ms Session Picker for Antigravity CLI Using Its Own SQLite FTS5 Index"
date: 2026-12-26 15:30:00 +0530
categories: ai agents productivity
series: "AI coding agent productivity"
---

Running bare `agy -r` in [Antigravity CLI (`agy`)](https://antigravity.google/) fails because `-r` is an alias for `--conversation <ID>` rather than an interactive picker like `omp -r` in [Oh My Pi (OMP)](https://github.com/can1357/oh-my-pi). Inspecting `~/.gemini/antigravity-cli/` while building an [fzf](https://github.com/junegunn/fzf) wrapper surfaced something better than scraping CLI output: `agy` already maintains a local SQLite database with a built-in [SQLite FTS5](https://www.sqlite.org/fts5.html) full-text index over every user prompt and agent reply.

This continues [Making Antigravity CLI Feel Like OMP]({% post_url 2026-12-14-making-antigravity-cli-feel-like-omp %}) and [Guide, Don't Block: Advisory Hooks and the One Hard Gate in Antigravity CLI]({% post_url 2026-12-26-guide-dont-block-antigravity-hooks-and-reuse-drw-gate %}).

## What sits inside `conversation_summaries.db`

On `agy` `1.6.4`, `~/.gemini/antigravity-cli/conversation_summaries.db` holds two tables that matter for session navigation:

```bash
$ sqlite3 ~/.gemini/antigravity-cli/conversation_summaries.db ".tables"
conversation_parents       conversations_fts_content  conversations_fts_idx
conversation_summaries     conversations_fts_data     search_schema_version
conversations_fts          conversations_fts_docsize  summarystore_meta
conversations_fts_config
```

Inspecting the counts and virtual table schema shows why reading the database directly beats wrapping `agy conversations list`:

```bash
$ sqlite3 ~/.gemini/antigravity-cli/conversation_summaries.db \
  "SELECT COUNT(*), SUM(CASE WHEN non_top_level=0 THEN 1 ELSE 0 END) FROM conversation_summaries;"
64|44
```

```sql
CREATE VIRTUAL TABLE conversations_fts USING fts5(
  conversation_id UNINDEXED,
  chunk_index UNINDEXED,
  chunk_first_step UNINDEXED,
  chunk_last_step UNINDEXED,
  last_modified_time UNINDEXED,
  step_count UNINDEXED,
  last_step_created_at UNINDEXED,
  archived UNINDEXED,
  user_step_byte_offsets UNINDEXED,
  agent_step_byte_offsets UNINDEXED,
  title,
  workspace,
  project,
  user_body,
  agent_body,
  tokenize = 'unicode61 remove_diacritics 2',
  prefix = '1 2 3'
);
```

Four schema details stood out immediately:

1. **`last_user_input_time` vs. `last_modified_time`:** `agy` restarts and backfills bump `last_modified_time` on older conversations. Sorting by `COALESCE(NULLIF(last_user_input_time, ''), last_modified_time)` restores true user-activity order instead of interleaving untouched sessions.
2. **`non_top_level = 0`:** 20 of the 64 rows on my machine were subagent runs (`non_top_level = 1`). Filtering `non_top_level = 0` keeps the picker focused on resumable top-level sessions.
3. **Full-text search is already indexed:** `conversations_fts` indexes `title` (column 10), `workspace` (11), `project` (12), `user_body` (13), and `agent_body` (14) with `prefix = '1 2 3'` — so prefix queries return highlighted snippets across full transcripts in milliseconds without opening per-session `.db` files or JSONL logs.
4. **Symlinked workspaces:** `workspace_uris` stores canonical `file://` URIs. Matching against both `os.path.normpath` and `os.path.realpath` keeps cwd-scoped filtering working when a project directory is reached through a symlink.

## The WAL `mode=ro` trap

The first read-only check failed with SQLite error 14 (`SQLITE_CANTOPEN`):

```bash
$ sqlite3 -readonly ~/.gemini/antigravity-cli/conversation_summaries.db "SELECT COUNT(*) FROM conversation_summaries;"
Error: unable to open database file
```

In [SQLite WAL mode](https://www.sqlite.org/wal.html), opening a checkpointed database strictly read-only (`mode=ro`) can fail when `-wal` and `-shm` do not exist and SQLite cannot create the shared-memory index file. Opening normally and immediately issuing [`PRAGMA query_only = ON`](https://www.sqlite.org/pragma.html#pragma_query_only) avoids the error while guaranteeing read-only queries, with a fallback to the [`immutable=1` URI](https://www.sqlite.org/uri.html) if the directory itself is not writable:

```python
def open_summary_db(db_path: Path) -> sqlite3.Connection:
    try:
        conn = sqlite3.connect(str(db_path), timeout=2.0)
        conn.execute("PRAGMA query_only = ON")
        return conn
    except sqlite3.Error:
        conn = sqlite3.connect(f"file:{db_path}?immutable=1", uri=True, timeout=2.0)
        conn.execute("PRAGMA query_only = ON")
        return conn
```

For ad-hoc inspection of the same database from the shell, [sqlite-utils](https://sqlite-utils.datasette.io/) and [tbls](https://github.com/k1LoW/tbls) handle schema exploration and markdown documentation cleanly without custom scripts.

## Wiring `fzf` + live FTS5 search + safe delete

The picker (`agy-resume`) reads `conversation_summaries.db` directly, scopes to the current working directory by default, and wires four keybindings inside `fzf`:

| Key / Flag | Behavior |
|---|---|
| `Enter` | Resume selected session via `agy --conversation <ID>` |
| `Ctrl-A` | Toggle between current directory and all folders (adds a `cwd` column in all-folder view) |
| `Ctrl-S` | Toggle live FTS5 body search (`change:transform:` reloads matches with highlighted snippets as you type) |
| `Ctrl-D` | Preview disk usage via `agy conversations clean --dry-run <ID...>`, prompt for confirmation, then delete via `--yes` |
| `agy -r -s <term>` | Open picker directly in FTS5 search mode pre-seeded with `<term>` |
| `agy -l [-a] [--json] [--include-subagents]` | Print sessions as a plain table (or a JSON array) without opening `fzf`; subagent runs are marked `sub` |

A small zsh function intercepts bare `agy -r` / `agy --resume` (with optional `-a`/`--all` or `-s`/`--search <term>`) and leaves `agy -r <conversation-id>` untouched:

```zsh
agy() {
  local _i=1 _bare_resume=0 _all=0 _search="" _arg _next
  while (( _i <= $# )); do
    _arg="${@[$_i]}"
    if [[ "$_arg" == "-r" || "$_arg" == "--resume" ]]; then
      if (( _i == $# )) || [[ "${@[$((_i + 1))]}" == -* ]]; then
        _bare_resume=1
      fi
    elif [[ "$_arg" == "-a" || "$_arg" == "--all" ]]; then
      _all=1
    elif [[ "$_arg" == "-s" || "$_arg" == "--search" ]]; then
      if (( _i < $# )); then
        _search="${@[$((_i + 1))]}"
        (( _i++ ))
      fi
    fi
    (( _i++ ))
  done
  if (( _bare_resume )); then
    local -a _args=(--print-id)
    (( _all )) && _args+=(--all)
    [[ -n "$_search" ]] && _args+=(--search "$_search")
    local _id
    _id="$(agy-resume "${_args[@]}")" || return $?
    [[ -n "$_id" ]] && command agy --conversation "$_id"
    return $?
  fi
  command agy "$@"
}
```

## Measured latency

Timed on 64 stored conversations (44 top-level) with `/usr/bin/time -p`:

| Path | Observed wall time | What it gives you |
|---|---|---|
| `agy conversations list --sort age` | `0.65s` | Subprocess output only; oldest-first; no cwd filter; no body search |
| `agy-resume --list` | `0.12s`–`0.19s` | Direct SQLite read, `last_user_input_time` order, cwd filter, `.db` + `.db-wal` sizes |
| `agy-resume --fts-list fzf` | `0.09s` | Full-body FTS5 match with highlighted snippet |

```bash
$ /usr/bin/time -p sh -c 'agy conversations list --sort age >/dev/null'
real 0.65
user 0.15
sys 0.17

$ /usr/bin/time -p sh -c 'agy-resume --list >/dev/null'
real 0.19
user 0.07
sys 0.04

$ /usr/bin/time -p sh -c 'agy-resume --fts-list fzf >/dev/null'
real 0.09
user 0.06
sys 0.02
```

## Why not `agy agentview` or `/resume`?

- **`agy agentview`** opens a full-screen viewer rather than returning a conversation ID inside the current directory workflow, and has no `fzf`-style multi-select delete or `Ctrl-A` cwd toggle.
- **`/resume`** only works after `agy` is already running inside a TUI session, not from a shell prompt.
- **Wrapping `agy conversations list` + reading transcript files** works as a fallback when `conversation_summaries.db` is missing, but pays `0.65s` per reload before opening a single transcript file and cannot search past conversation bodies.

## Not checked

- Whether `conversation_summaries.db` schema stays stable across future `agy` releases beyond `1.6.4` (the picker falls back to `agy conversations list` if the DB file is absent, not if a column is renamed).
- Behavior on Linux or with bash/fish shells — the wrapper above was only tested in zsh on macOS.
- Whether `agy-resume` is worth spinning out into a standalone public package after dogfooding it for a week.

## Source

- [Antigravity CLI (`agy`)](https://antigravity.google/)
- [Oh My Pi (OMP)](https://github.com/can1357/oh-my-pi)
- [fzf](https://github.com/junegunn/fzf)
- [SQLite FTS5 Extension](https://www.sqlite.org/fts5.html)
- [SQLite Write-Ahead Logging](https://www.sqlite.org/wal.html)
- [SQLite `PRAGMA query_only`](https://www.sqlite.org/pragma.html#pragma_query_only)
- [SQLite URI Filenames (`immutable=1`)](https://www.sqlite.org/uri.html)
- [sqlite-utils](https://sqlite-utils.datasette.io/)
- [tbls](https://github.com/k1LoW/tbls)
