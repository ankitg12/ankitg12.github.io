---
layout: post
title: "Mining What Coding Agents Think, Not Just What They Run"
date: 2026-12-09
categories: ai agents productivity tools
series: "AI coding agent productivity"
---

A client-side workaround extension was quietly degrading my coding agent's parallel tool calls 60 times across 19 sessions, and every single tool call exited `0`. Because nothing threw an error, log mining over tool invocations missed it completely.

In [Mining AI agent session logs for skill candidates]({% post_url 2026-05-30-mining-agent-session-logs-skill-candidates %}), I built `avmine.py` on top of [AgentsView](https://agentsview.io) to mine tool retries, failure streaks, and command patterns from its [SQLite](https://www.sqlite.org/) database (`~/.agentsview/sessions.db`). That catches loud failures. It misses silent ones: workarounds the model talks itself into, actions it plans and drops, and tools that pleasantly surprise it. All of those live in `messages.thinking_text`.

## Checking AgentsView before writing code

Before extending `avmine.py`, I checked whether [AgentsView](https://github.com/wesm/agentsview) (`v0.48`) could run this synthesis natively with its built-in `insight` and `friction` commands.

```bash
$ agentsview insight generate --agent invalid_test_probe
fatal: invalid agent: must be one of claude, codex, copilot, gemini, kiro
```

`agentsview insight generate` shells out to a fixed list of external agent CLIs and does not support [oh-my-pi](https://github.com/can1357/oh-my-pi) (`omp`) sessions or direct model API calls over `messages.thinking_text`. Its built-in `friction` tracker already records recurring tool errors and deferrals, not thought-vs-action mismatches or positive signals.

The boundary stays clean: `agentsview` ingests sessions into SQLite, and `avmine.py` adds the thinking-trace analysis layer on top.

## Three generic layers instead of hardcoded regexes

The tempting shortcut was grepping `thinking_text` for phrases tied to today's bug (such as "only call one tool at a time"). That only rediscovers bugs you already know. Instead, `avmine.py` uses three vocabulary-free or self-updating layers in [Python](https://www.python.org/):

1. **Structural thought-vs-action invariants (zero domain vocabulary).** For each assistant turn that has `thinking_text`, compare what the trace states against the same turn's rows in `tool_calls`:
   - `thought-parallel-collapse` — the model explicitly plans multiple parallel calls or cites a single-call constraint, yet emits only one tool call.
   - `thought-dropped-action` — the model decides to run a command or edit, yet emits zero tool calls.
   - `thought-missing-flag` — the model discovers a CLI flag or subcommand mismatch mid-turn and immediately re-invokes with `--help`.
2. **Contrastive phrase mining plus bright spots.** Instead of hand-maintaining a friction dictionary, `avmine.py` splits thinking turns into friction-adjacent (turns with tool failures, retries, or structural mismatches) vs. clean turns and ranks bigrams with [Fightin' Words](https://www.cambridge.org/core/journals/political-analysis/article/fightin-words-lexical-feature-selection-and-evaluation-for-identifying-the-content-of-political-conflict/81B3703230D21620B81EB6E2266C7A66) contrastive log-odds with an informative Dirichlet prior (Monroe et al., 2008). In parallel, it extracts tooling-anchored *bright spots* — moments where the trace notes that an existing script, skill, or doc worked cleanly without extra work.
3. **Self-improving taxonomy via structured LLM clustering.** Following the bottom-up clustering pattern from Anthropic's [Clio](https://arxiv.org/abs/2412.13678) and [Transluce Docent](https://docs.transluce.org/analysis/analysis-plans) analysis plans, a single daily synthesis call clusters the top friction excerpts and bright spots into a persistent JSON file (`~/.local/state/avmine/thought-taxonomy.json`). Each run tracks recurring pattern slugs across days and may propose up to 3 new literal friction cues and 2 bright-spot cues (sanitized to plain characters only and capped at 40 friction / 25 bright cues so the lexicon cannot bloat or inject broken regexes).

Running a blind 8-day scan (`2026-12-01` to `2026-12-09`) surfaced the silent extension bug immediately alongside real timeout friction:

```bash
$ python3 ~/tools/avmine.py --mine-thoughts --since 2026-12-01 --until 2026-12-09 --top 8
Structural signals:
  thought-parallel-collapse  60 calls / 19 sessions
  thought-dropped-action     14 calls / 9 sessions

Top Fightin' Words contrastive bigram:
  "timed out"  z=6.34  (30 friction turns / 0 clean turns, 12 sessions)
```

## Making it model-agnostic and login-triggered

My laptop shuts down overnight, so a 2 a.m. cron job never runs. A [systemd user timer](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html) with `Persistent=true` and `OnStartupSec=90s` runs once per day shortly after login, and `avmine.py --daily-report` is idempotent (skipping the API call if today's report already exists unless `--force` is passed).

I originally hard-coded a flagship model name into the unit description and `ExecStart`. Pulling model selection out into an environment file makes swapping models a one-line change without touching code or unit files:

```bash
$ cat ~/.config/avmine/thought-mining.env
AVMINE_MODEL=<configured-model-id>
AVMINE_DAYS=7
# Optional: set AVMINE_API_URL=http://127.0.0.1:8080/v1 for a local OpenAI-compatible server
```

```ini
# ~/.config/systemd/user/avmine-thought-mining.service
[Unit]
Description=Daily LLM thought-layer desire-path and bright-spot mining
After=network-online.target graphical-session.target

[Service]
Type=oneshot
WorkingDirectory=%h
EnvironmentFile=-%h/.config/avmine/thought-mining.env
ExecStart=/usr/bin/python3 %h/tools/avmine.py --daily-report
```

```ini
# ~/.config/systemd/user/avmine-thought-mining.timer
[Unit]
Description=Run daily LLM thought-layer mining shortly after login (once per day)

[Timer]
OnCalendar=daily
Persistent=true
OnStartupSec=90s
RandomizedDelaySec=30s

[Install]
WantedBy=timers.target
```

Enable the timer and check its schedule:

```bash
$ systemctl --user daemon-reload
$ systemctl --user enable --now avmine-thought-mining.timer
$ systemctl --user list-timers avmine-thought-mining.timer --no-pager
NEXT                        LEFT LAST                         PASSED UNIT                        ACTIVATES
Thu 2026-12-10 00:00:13 IST 15h  Wed 2026-12-09 08:56:58 IST  35s ago avmine-thought-mining.timer avmine-thought-mining.service
```

The generated Markdown report lands at `~/.local/state/avmine/thought-mining/YYYY-MM-DD.md` with a `latest.md` symlink that my daily retrospective CLI reads directly instead of burning fresh LLM tokens on every run.

## A/B testing 7 models on the exact same 7-day prompt

Picking a model by gut feel is expensive. I added a read-only `--ab-models` flag to `avmine.py` that sends the identical 6,228-character 7-day evolution prompt to a comma-separated list of models in parallel (`ThreadPoolExecutor`, 45-second per-model timeout) without mutating `thought-taxonomy.json`.

All 7 candidates below were tested over the same OpenAI-compatible endpoint (model identifiers are anonymized by tier and approximate input price per million tokens):

| Tier | Input $/M | Latency | In / Out Tok | Valid JSON | Clusters | Bright Spots | New Cues | Observed result |
|---|---:|---:|---:|---|---:|---:|---:|---|
| **Fast A** | **$0.26** | **11.6s** | 1,804 / 857 | **OK** | **4** | **4** | **5** | Fastest; caught timeouts, sandbox blocks, and reusable script bright spots (~$0.001/day) |
| Fast B | $0.50 | 18.1s | 1,916 / 604 | OK | 3 | 3 | 4 | Strong runner-up; caught shell line-wrapping and timeout clusters |
| Budget | $0.07 | 18.9s | 1,752 / 1,408 | OK | 2 | 3 | 4 | Valid JSON, but missed the primary command-timeout cluster |
| Flagship A | $3.00 | ERR | — | FAIL | 0 | 0 | 0 | Malformed JSON delimiter error without `response_format` (12x cost of Fast A) |
| Flagship B | $2.00 | ERR | — | FAIL | 0 | 0 | 0 | Empty / non-JSON response on the unified endpoint |
| On-prem A | $0.00 | ERR | — | FAIL | 0 | 0 | 0 | Timed out at 45s |
| On-prem B | $0.00 | ERR | — | FAIL | 0 | 0 | 0 | Timed out at 45s |

Two engineering findings came out of that one benchmark:

1. **The flagship lost on both cost and reliability.** Fast A produced the richest, most specific clusters and bright spots in 11.6 seconds at roughly one-tenth of a cent per daily run (~$0.36/year), while Flagship A failed JSON parsing twice before `response_format` was enabled.
2. **Structured output needs `response_format`, not prompt wishes.** After seeing Flagship A drop a comma inside raw JSON, I updated `_call_gateway_meta()` to pass `"response_format": {"type": "json_object"}` (falling back automatically if an endpoint returns HTTP `400`).

## Verification

Unit tests in [pytest](https://docs.pytest.org/) cover structural signal detection, bright-spot anchoring, regex-unsafe cue rejection, taxonomy evolution, and same-day idempotency:

```bash
$ pytest -q ~/tools/tests/test_avmine_desire_paths.py
.........                                                                [100%]
9 passed in 0.06s
```

Live execution through the [systemd user service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) with Fast A configured in `thought-mining.env`:

```bash
$ systemctl --user start avmine-thought-mining.service
$ systemctl --user status avmine-thought-mining.service --no-pager
○ avmine-thought-mining.service - Daily LLM thought-layer desire-path and bright-spot mining
     Loaded: loaded (/home/user/.config/systemd/user/avmine-thought-mining.service; static)
     Active: inactive (dead) since Wed 2026-12-09 08:57:06 IST
   Duration: 8.262s
   Main PID: 204628 (code=exited, status=0/SUCCESS)
```

That run wrote `~/.local/state/avmine/thought-mining/2026-12-09.md` with 5 tooling/harness friction clusters, 2 bright spots, and updated `thought-taxonomy.json` in 8.26 seconds.

## Not checked

- **On-prem A and B with a timeout above 45 seconds** (or against a dedicated local server via `AVMINE_API_URL`) — both timed out during the 45-second benchmark window, so their cluster quality at $0/token is still unmeasured.
- **Flagship A and B after enabling `response_format: {"type": "json_object"}`** — the fix was added after the initial 7-model run; they were not re-benchmarked because Fast A already met the quality and latency bar at a fraction of the cost.
- **Multi-week taxonomy drift** — today is run #1 of `thought-taxonomy.json`; whether learned cues stay high-precision or need periodic pruning will only show up after a few weeks of daily runs.

## Source

- Prior post: [Mining AI agent session logs for skill candidates]({% post_url 2026-05-30-mining-agent-session-logs-skill-candidates %})
- Session analytics & SQLite store: [AgentsView](https://github.com/wesm/agentsview) ([agentsview.io](https://agentsview.io))
- Coding agent runtime: [oh-my-pi](https://github.com/can1357/oh-my-pi)
- Contrastive log-odds method: Monroe, Colaresi, & Quinn (2008), [Fightin' Words: Lexical Feature Selection and Evaluation for Identifying the Content of Political Conflict](https://www.cambridge.org/core/journals/political-analysis/article/fightin-words-lexical-feature-selection-and-evaluation-for-identifying-the-content-of-political-conflict/81B3703230D21620B81EB6E2266C7A66)
- Bottom-up trace clustering: [Clio (arXiv:2412.13678)](https://arxiv.org/abs/2412.13678) and [Transluce Docent Analysis Plans](https://docs.transluce.org/analysis/analysis-plans)
- User timers: [systemd.timer(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html) and [systemd.service(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
