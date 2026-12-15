---
layout: post
title: "Making Antigravity CLI Feel Like OMP: Five Lifecycle Hooks and a Plugin Monorepo"
date: 2026-12-14 09:30:00 +0530
categories: ai agents productivity
series: "AI coding agent productivity"
---

Switching from [Oh My Pi (OMP)](https://github.com/can1357/oh-my-pi) to [Antigravity CLI (`agy`)](https://antigravity.google/) v1.5.30 surfaced five gaps in a single afternoon: unbounded file reads burned through the context window in a few turns, the built-in context percentage hit 15% at only 76.8k tokens on a 1M-token window, there was no warm-context-only `/reuse` mode, clickable multi-select follow-up pickers relied on prompt memory, and there was no wall-clock session reminder. All five turned out to be solvable with `agy`'s lifecycle hooks and packaged into two native plugins in [`ankitg12/agy-extensions`](https://github.com/ankitg12/agy-extensions).

## Five gaps, five hooks

`agy` exposes lifecycle hooks (`PreToolUse`, `PostToolUse`, `PostInvocation`, `Stop`) plus a `statusLine` command hook in `~/.gemini/config/hooks.json` and `~/.gemini/antigravity-cli/settings.json` (see the [Antigravity documentation](https://antigravity.google/docs/home)). Two hook capabilities do most of the heavy lifting:

1. `PreToolUse` can **rewrite tool arguments in flight** by returning `{"decision": "allow", "overwrite": {...}}`.
2. `Stop` receives `conversationId`, `rootConversationId`, and `continuationActive`, which lets a gate enforce end-of-turn contracts on the main agent without touching subagents or causing retry loops.

| Habit carried over from OMP | `agy` hook event | Script / artifact |
|---|---|---|
| Bounded file reads instead of whole-file dumps | `PreToolUse` (`read_file`) | `read-clamp.py` + `rules/lean-reads.md` |
| Warm-context-only planning (`/reuse`) | `PreToolUse` (`read_file`, `run_command`, …) | `reuse-freeze.py` + `skills/reuse/SKILL.md` |
| Real-token context meter + `125k` compaction alert | `statusLine` + `PostInvocation` | `statusline.py` + `ctx-guard.py` |
| Always-clickable multi-select next-step picker | `PreToolUse` (`ask_question`) + `Stop` | `ask-gate.py` + `rules/interactive-choices.md` |
| Periodic 10-minute session-log nudge | `PostInvocation` | `session-reminder.py` |

## The 512k denominator trap

The first surprise was why a 15% context alert fired almost immediately on a 1M-token model. Printing the raw JSON payload `agy` pipes into `statusLine` showed:

```text
total_input_tokens:  89898
context_window_size: 1048576
used_percentage:     17.56
```

`89,898 / 1,048,576` is `8.57%`, not `17.56%`. `89,898 / 512,000` is `17.56%`. `agy`'s `used_percentage` field divides by `512,000` rather than `context_window_size`, which meant a 15% threshold fired at `76,800` raw tokens.

Instead of trusting `used_percentage`, both `statusline.py` and `ctx-guard.py` read raw `total_input_tokens` and compare it against a shared config at `~/.gemini/config/agy-guard.json`:

```json
{
  "warn_tokens": 100000,
  "alert_tokens": 125000,
  "reset_tokens": 115000
}
```

- `statusline.py` computes the real window share (`total_input_tokens / context_window_size * 100`), renders `ctx 128k/125k (12.2%)`, and persists the latest token count per session to `/tmp/agy-ctx-<session_id>.json`.
- `ctx-guard.py` runs on `PostInvocation`, checks that state file, and injects a one-shot `additionalContext` nudge once `total_input_tokens >= alert_tokens` (`125,000`). Hysteresis (`reset_tokens: 115,000`) clears the latch automatically as soon as `/compact` drops usage back under `115k`, so the warning neither spams every turn nor stays stuck after compaction.

When the live session crossed the threshold, the hook fired on the exact turn it crossed:

```text
Context is at 127,778 / 125,000 tokens (12.2% of window). Recommend running /compact now.
```

## Clamping reads, freezing warm context, and gating pickers

### `read-clamp.py`

An instruction rule alone (`rules/lean-reads.md`) gets ignored under pressure. `read-clamp.py` enforces it mechanically on `PreToolUse` for `read_file`:

- If a call omits `StartLine` and `EndLine`, it rewrites the arguments to lines `1..30` via `{"decision": "allow", "overwrite": {"StartLine": 1, "EndLine": 30}}`.
- If a call requests an explicit span wider than 80 lines, it caps `EndLine` to `StartLine + 79`.

Paired with [ripgrep](https://github.com/BurntSushi/ripgrep) (`rg`) for line-number lookup and [mdq](https://github.com/yshavit/mdq) for pulling specific Markdown headings, the agent stops dumping 500-line files into context.

### `reuse-freeze.py` + `reuse` skill

Sometimes you want the agent to answer or propose options strictly from what is already in context, without spending tokens on fresh reads or shell commands. Invoking the `reuse` skill drops a session-scoped marker file; `reuse-freeze.py` then denies fresh `read_file`, `run_command`, and web search calls until the marker is cleared after the user chooses an option.

### `ask-gate.py`

Ending every substantive turn with a clickable picker — and defaulting every picker to multi-select so several options can be combined in one click — used to depend on prompt compliance. `ask-gate.py` handles both halves in one script:

1. On `PreToolUse` (`ask_question`), it rewrites every question to `is_multi_select: true` unless the question text explicitly opts into single-choice with `[single]`, and records that `ask_question` ran in the current turn.
2. On `Stop`, if `rootConversationId == conversationId` (main agent only), `fullyIdle` is true, `continuationActive` is false (so it can never loop), and the turn performed tool work without calling `ask_question`, it returns `{"decision": "block"}` once to remind the agent to offer choices.

### `session-reminder.py`

In an earlier post, [session-reminder-omp]({% post_url 2026-07-16-session-reminder-omp %}) (part of [omp-extensions](https://github.com/ankitg12/omp-extensions)) added a wall-clock nudge inside OMP. `session-reminder.py` ports that pattern to `agy`'s `PostInvocation` hook: every 10 minutes of wall-clock time (configurable via `~/.gemini/config/session-reminder.json`), it injects a system message reminding the agent to append a one-line checkpoint to the day's [Logseq](https://logseq.com/) journal.

## Packaging as native `agy` plugins

`agy` natively supports installing plugins directly from GitHub subdirectories, and resolves hook commands relative to the plugin root. The hooks, rules, and `reuse` skill are packaged into two plugins in [`ankitg12/agy-extensions`](https://github.com/ankitg12/agy-extensions):

- [`plugins/context-discipline`](https://github.com/ankitg12/agy-extensions/tree/main/plugins/context-discipline) — `read-clamp`, `reuse-freeze`, `ctx-guard`, `ask-gate`, `continue-shortcut`, `magic-keywords`, `ttsr-tool-gate`, `io-preview` + `agy-watch`, `statusline.py`, `rules/lean-reads.md`, `rules/interactive-choices.md`, and skills `reuse`, `deep`, and `omfg`.
- [`plugins/session-reminder`](https://github.com/ankitg12/agy-extensions/tree/main/plugins/session-reminder) — `session-reminder.py` and its `PostInvocation` hook.

Validating both plugins before publishing:

```bash
$ agy plugin validate plugins/context-discipline --strict
Plugin 'context-discipline' is valid.

$ agy plugin validate plugins/session-reminder --strict
Plugin 'session-reminder' is valid.
```

Installing directly from GitHub:

```bash
$ agy plugin install https://github.com/ankitg12/agy-extensions/tree/main/plugins/context-discipline
$ agy plugin install https://github.com/ankitg12/agy-extensions/tree/main/plugins/session-reminder
```

One `agy` plugin limitation: `plugin.json` can bundle `hooks.json`, `rules/`, `skills/`, `agents/`, and `mcp_config.json`, but it cannot bundle `statusLine` or `keybindings.json`. To feed raw token counts to `ctx-guard.py` and render the stacked status line, wire `statusLine` once in `~/.gemini/antigravity-cli/settings.json`:

```json
{
  "verbosity": "high",
  "statusLine": {
    "type": "command",
    "command": "python3 ~/.gemini/antigravity-cli/plugins/context-discipline/hooks/statusline.py",
    "stack_with_default": true
  }
}
```

## Auto-compaction and `agy` CLI limits

- **Native auto-compaction via `AGY_CLI_AUTO_COMPACT_OVERRIDE`:** Hooks and the local Conversations HTTP API still cannot invoke `/compact` mid-turn, but `agy` (v1.5.15+, with `/context`, `/model`, `ctx XX%`, and `statusLine` `used_percentage` aligned since v1.5.30) honors the `AGY_CLI_AUTO_COMPACT_OVERRIDE` environment variable. It accepts raw tokens (`125000`), `K`/`M` shorthand (`125K`, `0.2M`), or percentages (`25%`). Exporting it from a small shell wrapper that reads `context.auto_compact_override` from `~/.gemini/config/agy-guard.json` turns the `125k` budget from a nudge into real native auto-compaction while keeping `ctx-guard.py` as a safety net.
- **Hidden `read_file` / `write_file` bodies in the TUI:** Even with `"verbosity": "high"` and `"showThinking": true`, `agy` collapses `read_file` to `Read N lines` and `write_file` overwrites to `Wrote N lines` (only `edit_file` renders inline `+`/`-` diffs, and hook `metadata.user_markdown` is not rendered in the CLI TUI). Because `PostToolUse` receives tool arguments plus `result` and `error` on stdin, `io-preview.py` (`matcher: ".*"`) streams full colorized reads, writes, edit diffs, command outputs, and arbitrary tool results in real time to `/tmp/agy-io-stream.log` for a companion `agy-watch` split pane.
- **No `/tree` session branching:** Unlike OMP's `/tree`, `agy` has no interactive mid-session tree navigation. Conversations can be listed or resumed via `/resume`, and full transcripts live as JSONL under `~/.gemini/antigravity-cli/brain/<conversation-id>/.system_generated/logs/transcript.jsonl`.

## Not checked

- `agy` releases newer than v1.5.31 (whether `AGY_CLI_AUTO_COMPACT_OVERRIDE` moves into `settings.json` or the CLI TUI begins rendering hook `metadata.user_markdown`).
- Running the hook scripts under Windows (tested on Linux and macOS with Python 3).

## Source

- [`ankitg12/agy-extensions`](https://github.com/ankitg12/agy-extensions) — public plugin monorepo (`context-discipline` and `session-reminder`)
- [`plugins/context-discipline`](https://github.com/ankitg12/agy-extensions/tree/main/plugins/context-discipline) — read clamping, reuse freeze, `125k` context guard, multi-select `ask-gate`, `.` continue shortcut, `orchestrate`/`ultrathink` magic keywords, shared TTSR tool gate, live `io-preview` / `agy-watch` stream, rules, and `reuse`/`deep`/`omfg` skills
- [`plugins/session-reminder`](https://github.com/ankitg12/agy-extensions/tree/main/plugins/session-reminder) — periodic wall-clock `PostInvocation` reminder
- [Antigravity documentation](https://antigravity.google/docs/home)
- [Oh My Pi (OMP)](https://github.com/can1357/oh-my-pi) and [`ankitg12/omp-extensions`](https://github.com/ankitg12/omp-extensions)
- Prior post: [session-reminder-omp: periodic reminders inside a coding-agent session]({% post_url 2026-07-16-session-reminder-omp %})
- Tools referenced: [ripgrep](https://github.com/BurntSushi/ripgrep), [mdq](https://github.com/yshavit/mdq), [Logseq](https://logseq.com/)
