---
layout: post
title: "Mirroring a Local Agent Workbench in Antigravity Remote: Discovery Quirks, OAuth Plugins, and Disjoint Subagents"
date: 2026-12-27 20:00:00 +0530
categories: ai agents productivity
series: "AI coding agent productivity"
---

Booting a fresh [Google Antigravity Remote Agents](https://antigravity.google/docs/remote-agents/) cloud VM mounted all attached repositories and eight connected OAuth plugins, yet 18 of 25 custom skills never appeared in the agent's skill list, every hook in `~/.gemini/config/hooks.json` produced zero probe output, and three local CLI shims threw unhandled `FileNotFoundError` tracebacks. Bringing a local agent workbench cleanly into a cloud VM turned out to be less about installing tools and more about matching discovery paths, remote tool names, and missing-binary fallbacks.

This continues [Making Antigravity CLI Feel Like OMP]({% post_url 2026-12-14-making-antigravity-cli-feel-like-omp %}) and [Guide, Don't Block: Advisory Hooks and the One Hard Gate in Antigravity CLI]({% post_url 2026-12-26-guide-dont-block-antigravity-hooks-and-reuse-drw-gate %}). The public plugin suite referenced below lives in [`ankitg12/agy-extensions`](https://github.com/ankitg12/agy-extensions) (alongside the standalone task queue CLI [`ankitg12/tsq`](https://github.com/ankitg12/tsq)).

## What loaded vs. what silently stayed dark

An idempotent bootstrap script (kept in a private config repo and triggered on VM startup via `~/env-setup.sh`) recreates the same symlink layout used on my desktop machines: `~/.agents/`, `~/.gemini/config/`, and `~/.local/bin/` shims. Auditing a fresh remote conversation exposed a sharp split between what remote workspace discovery picked up and what it ignored:

| Path | Populated at boot | Observed in remote session | Root cause / fix |
| --- | --- | --- | --- |
| `~/.agents/AGENTS.md` | Symlinked | Loaded | Workspace root instructions are discovered directly. |
| `~/.gemini/config/rules/*.md` | 2 rules symlinked | Loaded | Global rules directory is read at session boot. |
| `~/.agents/skills/*` | 7 skills symlinked | Loaded (7/7) | Remote workspace discovery scans `~/.agents/skills/`. |
| `~/.gemini/config/skills/*` | 25 valid `SKILL.md` symlinks | **Unloaded** (remaining 18 absent) | Mirror all resolved skills into `~/.agents/skills/`. |
| `~/.gemini/config/hooks.json` | Valid JSON + schema-only probe | **Zero hook runs** | Expand `$HOME`, add `PreToolUse`/`PostToolUse` to probe, and symlink `~/.agents/hooks.json`. |
| `statusline.py` (`Ctx` badge) | Symlinked under hooks | Not rendered | Local CLI `statusLine` feature only; remote UI does not render CLI status lines. |

To verify whether every skill symlink was valid before blaming discovery, I checked each entry for `SKILL.md`:

```bash
$ for f in ~/.gemini/config/skills/*; do [ -e "$f/SKILL.md" ] && echo "OK $(basename "$f")" || echo "MISS $(basename "$f")"; done | wc -l
25
```

All 25 resolved cleanly, yet only the 7 also linked under `~/.agents/skills/` showed up in the model's skill catalog. Mirroring the resolved set into `~/.agents/skills/` fixed the mismatch in three lines of shell:

```bash
for s in "$GEMINI_CFG/skills"/*; do
  [ -e "$s/SKILL.md" ] || continue
  ln -sfn "$s" "$HOME_DIR/.agents/skills/$(basename "$s")"
done
```

## Why the `Ctx` badge stays hidden on remote

A schema-only probe hook (`remote-hook-probe`) merged into `~/.gemini/config/hooks.json` wrote nothing to `/tmp/agy-remote-hook-probe.jsonl` during the session. Two independent facts explain why a CLI-style `Ctx` badge cannot be painted from a remote VM hook:

1. **Hook payloads omit token counters:** Per the [Antigravity Hooks](https://antigravity.google/docs/hooks/) input contract, every hook receives metadata (`conversationId`, `workspacePaths`, `transcriptPath`, `artifactDirectoryPath`, `modelName`, `lastUserInput`, `hookEventName`, `cwd`) — no prompt-token or context-window fields.
2. **Context display and compaction are surface-owned:** In [Antigravity CLI](https://antigravity.google/docs/cli/commands/context/), `/context` and the `ctx XX%` prompt indicator come from CLI usage indicators; in [Antigravity App Settings](https://antigravity.google/docs/settings/), the live Context Window meter is a client UI toggle. Automatic compaction runs server-side as a session approaches the model ceiling, and [`/compact`](https://antigravity.google/docs/commands/compact/) (or `/compact <next instruction>`) triggers a checkpoint on demand.

The remaining hook question is whether workspace-level `~/.agents/hooks.json` with expanded `$HOME` paths executes on a fresh remote boot. Mid-session symlinking did not hot-load it:

```bash
$ ls -la /tmp/agy-remote-hook-probe.jsonl
ls: cannot access '/tmp/agy-remote-hook-probe.jsonl': No such file or directory
```

## Remote tool-name parity and missing-binary fallbacks

Local workstation tools assume desktop binaries that do not exist on a fresh Ubuntu cloud VM (for example, desktop mail syncers, a Go journal binary under `~/go/bin/`, or local session indexers). Running the shims immediately surfaced four classes of failure:

| Component | Failure on remote VM | Fix |
| --- | --- | --- |
| Hook matchers (`agy-extensions`) | Remote tool names differ (`view_file`, `write_to_file`, `replace_file_content`, `google_search`) | Added remote tool names across [`plugins/context-discipline`](https://github.com/ankitg12/agy-extensions/tree/main/plugins/context-discipline) and [`plugins/ttsr-rules`](https://github.com/ankitg12/agy-extensions/tree/main/plugins/ttsr-rules). |
| Journal append wrapper | `os.execv` crashed when `~/go/bin/lsq` was absent | Added a pure-Python fallback for `-a`, `-A`, `-c`, `-y`, `-n`, `-s`, and `-d` when the Go binary is missing. |
| Morning brief CLI | Skipped calendar and inbox when desktop mail CLI was missing | Added fallback queries against preinstalled `gcalendar` and `gmail` OAuth CLIs. |
| Audit & introspection CLIs | Unhandled `FileNotFoundError` / `sqlite3.OperationalError` tracebacks | Check binary/DB presence and print a single-line skip message; preserve monkeypatched unit-test compatibility. |
| VM defaults | UTC timezone and placeholder git author (`Antigravity <noreply@github.com>`) | Export `TZ="Asia/Kolkata"` in `~/.bashrc` and set git `user.name`/`user.email` when placeholder defaults are active. |

Every fix was verified with [pytest](https://docs.pytest.org/) before committing:

```bash
$ python3 -m pytest -q tests/test_lsq_timestamp.py retro/tests/test_jeeves_brief.py
........................                                                 [100%]
24 passed in 0.25s
```

## Parallel subagents with disjoint ownership and OAuth rate limits

Connected OAuth plugins (`gh`, `gmail`, `gcalendar`, `gdrive`, `gdocs`, `gsheets`, `gslides`, plus [Google Cloud](https://cloud.google.com/run) via `gcloud`) make cloud sessions genuinely useful while away from the keyboard — provided parallel subagents never fight over the same files or git indices.

Running five concurrent [subagents](https://antigravity.google/docs/subagents/) worked cleanly once each worker received a strictly disjoint write boundary:

1. **Read-only triage worker:** wrote only to a scratch Markdown artifact.
2. **Finance sheet + sync CLI worker:** created a new Google Sheet (leaving existing sheets read-only) and wrote code only inside a brand-new `finance/` subdirectory, with the coordinator handling `git add`/`commit`/`push`.
3. **Long-form Google Doc worker:** read-only across repos, writing only to a new private Google Doc.
4. **Standalone web app worker:** worked exclusively inside a brand-new repository directory (including an independent security-rules audit loop).
5. **Read-only hygiene & test auditor:** scanned all 15 repos, symlink integrity, and `pytest` suites without mutating any file, catching five real broken tests (including a host-coupling regression introduced earlier in the same session).

One practical constraint surfaced under load: the Gmail and Google Drive OAuth plugins share per-minute API rate limits and throttle when multiple concurrent queries burst at once. For recurring scheduled jobs (daily brief and weekly finance sync via `/schedule`), keeping OAuth CLI calls strictly sequential with bounded `--max 10..15` queries avoids throttling.

## Why not bake a custom container image?

Maintaining a custom Docker image for personal dotfiles, shims, and skills adds image-build latency and drift every time a rule or script changes. A ~150-line idempotent shell bootstrap in a git repository stays editable from any machine, updates every future cloud VM on the next `git push`, and keeps secrets out of disk images because OAuth tokens are injected by the host proxy at request time.

## Not checked

- Whether `~/.agents/hooks.json` with expanded `$HOME` paths fires at boot in a **fresh** remote session (mid-session symlinking did not trigger `remote-hook-probe`; verification waits for the next fresh conversation).
- Whether recurring `/schedule` runs set `AGY_UNATTENDED` and force `gmail mutate send` to fall back to `gmail mutate create-draft`.
- Re-packaging [`ankitg12/agy-extensions`](https://github.com/ankitg12/agy-extensions) release zips (`marketplace.json` SHA-256 refresh) for a `v0.1.1` tag.

## Source

- [Google Antigravity — Remote Agents](https://antigravity.google/docs/remote-agents/)
- [Google Antigravity — Lifecycle Hooks](https://antigravity.google/docs/hooks/)
- [Google Antigravity — Custom Subagents](https://antigravity.google/docs/subagents/)
- [Google Antigravity — Settings](https://antigravity.google/docs/settings/)
- [Google Antigravity — `/compact` Command](https://antigravity.google/docs/commands/compact/)
- [Google Antigravity — `/context` Command](https://antigravity.google/docs/cli/commands/context/)
- [`ankitg12/agy-extensions`](https://github.com/ankitg12/agy-extensions) (public Antigravity CLI plugins monorepo)
- [`ankitg12/tsq`](https://github.com/ankitg12/tsq) (public Logseq task/goal queue CLI)
- [pytest](https://docs.pytest.org/)
- [Google Cloud Run](https://cloud.google.com/run)
