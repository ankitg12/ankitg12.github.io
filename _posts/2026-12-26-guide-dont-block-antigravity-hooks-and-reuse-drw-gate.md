---
layout: post
title: "Guide, Don't Block: Advisory Hooks and the One Hard Gate in Antigravity CLI"
date: 2026-12-26 14:00:00 +0530
categories: ai agents productivity
series: "AI coding agent productivity"
---

A session deadlocked after five web searches: the post-selection `/reuse` gate still insisted `1 web search(es) still required` and denied every non-search tool, including `ask_question`, while the end-of-turn stop hook refused to let the turn finish without `ask_question`. Fixing that deadlock exposed four structural flaws across my [Antigravity CLI (`agy`)](https://antigravity.google/) and [Oh My Pi (OMP)](https://github.com/can1357/oh-my-pi) guardrails — and pushed the whole rule engine from "deny by default" to "guide by default, block only where it pays for itself."

This continues [Making Antigravity CLI Feel Like OMP]({% post_url 2026-12-14-making-antigravity-cli-feel-like-omp %}) and [One Rules Corpus, Two Engines]({% post_url 2026-12-18-one-rules-corpus-two-engines %}). All `agy` hooks referenced here live in the public [`ankitg12/agy-extensions`](https://github.com/ankitg12/agy-extensions) plugin monorepo under [`plugins/context-discipline`](https://github.com/ankitg12/agy-extensions/tree/main/plugins/context-discipline).

## How a two-hook deadlock happened

Two independent bugs lined up at once:

1. **Broken `PostToolUse` matcher:** `hooks.json` had `reuse-freeze.py` registered on `PostToolUse` with `matcher: "ask_question"` — without `search_web`. Every `search_web` call succeeded, none of them triggered the decrement hook, and `await_search` stayed stuck.
2. **Mutual exclusion with `ask-gate`:** while `await_search > 0`, `reuse-freeze.py` denied `ask_question` and `update_steps`, so even when the agent tried to ask the user how to proceed, the stop hook required `ask_question` and the pre-tool hook denied it.
3. **Unserialized state updates:** concurrent `search_web` completions did unlocked read-modify-write on the same JSON state file, so parallel searches could overwrite each other's decrements.
4. **Comma-splitting bug in selection counting:** multi-select option labels containing commas (for example, `"Fix A, B, and C"`) inflated the required search count beyond the actual number of options selected.

The immediate fix updated the matcher to `ask_question|search_web`, allowlisted `ask_question` and `update_steps` during `await_search`, skipped no-op selections (`Wrap up`, `Done`), counted exact selected option strings rather than splitting on commas, and serialized state mutations with Python's [`fcntl.flock`](https://docs.python.org/3/library/fcntl.html) via a shared `turn_state.update_state()` helper.

## Moving from block-by-default to guide-by-default

Once the deadlock was fixed, a bigger friction stood out: `ttsr-tool-gate.py` was hard-blocking tool calls on `PreToolUse` for every Markdown reminder rule — documentation corpus hints, new-script DRW checks, formatting nudges — forcing the agent to waste a failed tool turn and retry. OMP already runs its reminder hooks as advisory guidance without blocking tool execution.

Checking `agy`'s hook contract ([Antigravity documentation](https://antigravity.google/docs/home)) showed why an advisory hook cannot simply return context from `PreToolUse`:

- `PreToolUse` accepts only `{decision, reason, permissionOverrides, overwrite}` — there is no `additionalContext` field on `allow`.
- `PostToolUse` accepts only `{overwriteResult}`, with a single winner per tool call (already owned by `output-clamp.py`).
- `PreInvocation` runs before **every** model step (`invocationNum` 0, 1, 2, ... — including immediately after tool execution) and accepts `injectSteps` containing a `systemMessage`.

That gives a clean two-stage advisory pipeline in `agy`:

1. **`PreToolUse`:** evaluates matching Markdown rules (and the >30-line new-script DRW check). Unless the rule explicitly opts into blocking, it appends a `<system-reminder>` to a locked `pending_guidance` queue in the conversation's state file and returns `{"decision": "allow"}`.
2. **`PreInvocation`:** atomically drains `pending_guidance` and returns it via `injectSteps.systemMessage`, so the model sees the guidance on its very next step without ever losing the tool call.

Opting back into hard blocks stays explicit and tiered (highest precedence first):

1. Per-rule frontmatter: `enforce: block` (or `enforce: advisory`), applied to safety rules that prevent raw SSH invocations where an interactive session is required.
2. Config allowlist: `ttsr_gate.block_rules` in `~/.gemini/config/agy-guard.json`.
3. Global mode: `ttsr_gate.mode` (`"advisory"` default, `"block"` to restore legacy behavior).

## The one gate that stays hard-blocking (and an SRP split)

Not every rule should be advisory. After `/reuse` surfaces moves and the user selects N options, prose reminders ("search the web before building") had already failed in practice. Both harnesses now share the same split:

| Check | Enforcement | `agy` implementation | OMP implementation |
|---|---|---|---|
| Shared Markdown reminder rules | Advisory by default (`enforce: block` opt-in for safety rules) | `ttsr-tool-gate.py` (`PreToolUse` queue → `PreInvocation` `injectSteps`) | Native TTSR rules (`interruptMode: never`) |
| New >30-line script DRW check | Advisory | `ttsr-tool-gate.py` (`drw-search-before-new-code`) | `drw-before-new-script.ts` (`tool_result` nudge) |
| `/reuse` post-selection counted web search | **Hard block** until N searches succeed | `reuse-freeze.py` (`PreToolUse` deny; allows `search_web`, `ask_question`, `update_steps`) | `reuse-drw-gate.ts` (`tool_call` `block: true`; allows `web_search`, `ask`, `todo_write`) |

Mirroring the hard-blocking `/reuse` gate into OMP originally landed inside a combined `drw-write-gate.ts` extension alongside the advisory new-script nudge. That violated the Single Responsibility Principle: the two checks had zero shared state, separate escape hatches (`OMP_SKIP_REUSE_DRW_GATE=1` vs `OMP_SKIP_DRW_GATE=1`), separate test files, and opposite policies (hard `tool_call` block vs advisory `tool_result` nudge). Splitting them into `reuse-drw-gate.ts` and `drw-before-new-script.ts` — and allowlisting only `reuse-drw-gate.ts` in OMP's pre-commit no-blocking-extensions check — kept both extensions small and explicit.

## Killing 3-repo hook drift

Because `agy` hooks live in a working hooks directory, a local `~/.gemini/config/hooks.json`, and the published `ankitg12/agy-extensions` plugin tree, the copies had drifted silently (missing `PreInvocation` entries, stale scripts, and matcher mismatches).

A single `hooks-manifest.json` plus a stdlib-only `sync_hooks.py` (`--check` / `--apply`) now generates every target's `hooks.json` and syncs scripts from one source. A pytest contract test runs `sync_hooks.py --check` on every test run so drift fails immediately:

```bash
$ python3 ~/tools/agy-hooks/sync_hooks.py --check
OK: all targets match hooks-manifest.json.

$ pytest -q ~/tools/agy-hooks/
45 passed in 5.55s

$ agy plugin validate ./plugins/context-discipline --strict
Validating context-discipline (plugins/context-discipline/plugin.json)
  skills 3 · agents 0 · rules 2 · hooks 10 · mcpServers 0 · sidecars 0 · themes 0
✔ Validation passed
```

The test suite also exercises the race condition directly by spawning four parallel `search_web` `PostToolUse` subprocesses against a 4-option `/reuse` selection and verifying that `await_search` reaches zero cleanly under `turn_state.update_state()`.

## Why not X

- **Why not inject guidance in `PostToolUse`?** `agy` only allows a single `overwriteResult` winner per `PostToolUse`, and `output-clamp.py` already owns tool output truncation/spilling. Routing advisory reminders through `PreInvocation` avoids contention and preserves tool results verbatim.
- **Why not split `drw-search-before-new-code` out of `ttsr-tool-gate.py` in `agy` too?** Unlike in-process TypeScript extensions in OMP, every `agy` hook entry spawns a Python subprocess. Keeping the advisory new-script check inside `ttsr-tool-gate.py` shares the same `pending_guidance` queue and `last_search_web_ts` state file without adding another subprocess per `write_file` and `PreInvocation`.
- **Why not replace these with an existing `agy` plugin?** Checking [`biTQ-m/awesome-antigravity-plugins`](https://github.com/biTQ-m/awesome-antigravity-plugins) and [`Domush/antigravity-plugin-context-mode`](https://github.com/Domush/antigravity-plugin-context-mode) turned up strong context-filtering and sidecar plugins, but none covering declarative Markdown advisory rules (`PreToolUse` → `PreInvocation`), `/reuse` counted search gates, or single-source cross-harness rule sync.

## Not checked

- Long-run compliance rate of advisory-only `PreInvocation` reminders vs hard `PreToolUse` denies across multi-hour sessions has not been measured yet.

## Source

- [`ankitg12/agy-extensions`](https://github.com/ankitg12/agy-extensions) — `context-discipline` and `session-reminder` plugins for `agy`
- [Antigravity CLI documentation](https://antigravity.google/docs/home)
- [Oh My Pi (`can1357/oh-my-pi`)](https://github.com/can1357/oh-my-pi)
- [`biTQ-m/awesome-antigravity-plugins`](https://github.com/biTQ-m/awesome-antigravity-plugins)
- [`Domush/antigravity-plugin-context-mode`](https://github.com/Domush/antigravity-plugin-context-mode)
- [Python `fcntl` documentation](https://docs.python.org/3/library/fcntl.html)
