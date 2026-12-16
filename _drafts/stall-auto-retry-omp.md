---
layout: post
title: "When the stream goes silent: auto-recovering stalled agent turns"
date: 2026-11-21
categories: ai agents
---

My coding agent kept freezing mid-turn: throughput flat at zero, no error on screen, and the only recovery was Escape followed by a manual resume. This post traces that stall to its exact line of code and shows the extension that now recovers from it hands-free.

## Two different silences

The throughput widget shows two very different zeros. Only one of them is a stall:

| Widget | Meaning | Fix |
|---|---|---|
| `1 streaming · 0.0 tps`, turn never completes | Provider stream open but silent — a half-open connection | Stream idle watchdog, below |
| `0 active · 0 streaming` while `Working...` | No request open; the agent is between model calls (tool execution) | Nothing to retry — faster tools, fewer round trips |

Conflating the two wastes a timeout on a problem no timeout can touch. The rest of this post is about the first row.

## The watchdog exists — and then gives up
The timeout is configurable per provider (`providers.streamIdleTimeoutSeconds`, `-1` for the provider default); I run it at 5 seconds. The abort itself works — the log line is unmistakable:

```
agent turn ended with provider error
errorMessage: "OpenAI responses stream stalled while waiting for the next event"
```

The surprise is what happens next. OMP auto-continues the turn — and then stops. [`turn-recovery.ts:113`](https://github.com/can1357/oh-my-pi/blob/v19.0.1/packages/coding-agent/src/session/turn-recovery.ts) sets `STREAM_STALL_CONTINUE_MAX_RETRIES = 3`: a hard-coded const, not a setting. The fourth consecutive stall on a flapping provider lands as a red "Request failed" box with a manual Retry button. No `retry.*` key reroutes stall aborts into the provider retry chain — they travel the turn-recovery path instead. I filed [upstream #20031](https://github.com/can1357/oh-my-pi/issues/20031) asking for the cap to become a setting.

## The extension

Until that lands, [`stall-auto-retry-omp`](https://github.com/ankitg12/omp-extensions/tree/main/packages/stall-auto-retry-omp) hooks the [`session_stop`](https://github.com/can1357/oh-my-pi/blob/v19.0.1/packages/coding-agent/src/extensibility/shared-events.ts) event and keeps requesting continuation turns for stall-killed settles — up to ten per stall saga, then it hands back control with a warning. Three deliberate choices:

- **Stall-only, both watchdogs.** It matches assistant messages with `stopReason: "error"` and the watchdog texts — mid-stream `stream stalled while waiting for the next event` *and* pre-first-token `stream timed out while waiting for the first event`. Your Escape presses (`stopReason: "aborted"`, no provider error) reset the counter and are never overridden.
- **Configured, not hard-coded.** `~/.omp/agent/stall-auto-retry.json` holds `enabled` and `maxAutoRetries`; every decision appends to `~/.omp/logs/stall-auto-retry.log`, including a `loaded` line at session start that proves the extension is live.
- **Prior art, not invention.** The retired [`pi-retry`](https://github.com/narumiruna/pi-extensions) extension and the upstream analysis in [issue #5375](https://github.com/can1357/oh-my-pi/issues/5375) mapped this territory first; this extension covers the remaining gap past the built-in cap of three.

## Escalation: retry, then switch

Retrying a dead model is only half a policy — ten retries against a broken backend are just ten failures with better manners. The second half: [`session-governor-omp`](https://github.com/ankitg12/omp-extensions/tree/main/packages/session-governor-omp) — a small CEL policy engine that already owned model switching for cost and AFK rules — now exposes `stall_streak`, the count of consecutive watchdog-killed turns at the end of the wire. One rule in `governor.yml`:

```yaml
- name: stall-escalate
  when: 'stall_streak >= 4'   # stalls 1-3 retried same-model
  use: '@glm'                  # different model, fresh retry budget
```

The timing makes it work: the governor evaluates at `agent_end`, *before* the settle pass hands the turn to the extension's continuation — so the fourth stall lands, the model switches, and the resumed turn runs on the replacement. The extension resets its retry budget on a model switch, so the fallback gets its own retries instead of inheriting the burned-out budget. One caught gotcha worth recording: CEL rules validate against a declared variable table at config load, and a fact computed in code but not registered there throws `Unknown variable` — the unit tests (64, green) passed while the live rule failed to compile. Test policy files with the real loader, not just the harness.

## Status

*Draft — pending live confirmation.* The extension is installed, logging, and verified against the real wire (47 actual stall settles carry the expected shape); this post publishes **automatically once the extension demonstrably fires on a real stall past the built-in cap** — Ankit approved auto-publish on verification, 2026-11-21. On firing: verify links, commit, push, update the index in `~/Notes/blog.md`.
