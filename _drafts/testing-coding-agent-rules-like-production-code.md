---
layout: post
title: "Testing Coding-Agent Rules Like Production Code"
date: 2026-12-17
categories: ai agents engineering tooling
---

Coding-agent rule files fail quietly in two opposite ways. A regex condition that is slightly too broad fires on every prose reply and burns thousands of context tokens every week. A regex condition left behind after an OS migration sits at zero fires forever and clutters the rule directory.

Most agent setups treat rules like documentation: write Markdown, copy a regex, hope it works. After running a 30-day audit across 420 sessions and 99,117 messages, I moved my coding-agent rules onto the same loop I expect from production code: regression tests in pre-commit, fast telemetry over raw session logs, and advisory-only hooks that never drop an edit on the floor.

## What a 30-Day Audit Actually Found

Counting rule files tells you nothing; counting `ttsr-injection` and error records in the raw session JSONL logs tells you everything. One surprise right away: my session viewer SQLite database only indexed `user` and `assistant` messages, so it silently dropped every `custom_message` (`ttsr-injection`, late LSP diagnostics, retro hooks). Auditing the raw JSONL files uncovered four concrete failure modes:

| Failure Mode | 7d / 30d Measurement | Root Cause | Fix |
| --- | --- | --- | --- |
| Noisy regex rules | Top 4 rules fired 78x in 7d (~22k tokens) | Over-broad triggers firing on prose and backticked identifiers | Tightened patterns + added negative cases in `rule-tests.yml` |
| Dead legacy rules | 6 rules with 0 fires across 420 sessions (30d) | Windows-only PowerShell/PuTTY rules left active on Linux/macOS | Archived to `_archive-windows/` (39 -> 33 active rules) |
| Misclassified always-on rules | 4 always-on rules reported as "dormant" | Audit script checked fire counts without reading `condition:` frontmatter | Shared `rule_loader.py` classifies no-condition rules as `always-on` |
| Silent extension edit-drops | 13 dropped edits across 5 sessions in 7d | `repo-map-before-edit` hook returned `block: true` on first edit | Converted to advisory `tool_result` (`additionalContext`) + tracked `ext-block:` |

That last row was the real eye-opener. An extension meant to show a helpful repo map before a blind edit was returning `block: true`, discarding the edit payload and forcing a retry. Worse, because its error text did not contain the word "blocked", the audit classifier dumped it into `other:edit`, making 13 wasted round-trips invisible until we explicitly classified `[extension-name]` prefixes as `ext-block:<name>`.

## 1. Compile and Test Rule Regexes in the Real Engine

Python's `re` module and JavaScript's `RegExp` do not agree on every regex construct. Because the agent runtime evaluates rule `condition:` patterns in JS/Bun, a Python-only linter can pass a pattern that fails at runtime or behaves differently on lookbehinds and flags.

I paired the rule directory with a declarative `rule-tests.yml` and a thin `test-rules.py` runner that parses all rule frontmatter through one shared `rule_loader.py` and pipes the compiled pattern map into Bun:

```yaml
# agent/rules/rule-tests.yml
no-llm-isms:
  should_match:
    - "Let us delve into this architecture carefully."
  should_not_match:
    - "The rule `no-llm-isms` checks for `delve` in prose."
```

Running `test-rules.py` in `pre-commit` takes under half a second and verifies every active rule compiles cleanly under Bun and passes its positive and negative regression cases:

```text
test-rules: OK (33 rules compiled via bun, 33 regression cases passed)
```

Whenever a rule shows up over threshold in a weekly audit, the edit is never just a regex tweak: the false-positive snippet that caused the noise goes into `no_match` first, so the fix stays fixed. Because OMP records the exact triggering slice inside `details.matched` on every `ttsr-injection` event, `day-introspect --audit-rules --suggest-tests` pulls live snippets straight out of the JSONL logs and prints ready-to-paste `rule-tests.yml` YAML stubs.

## 2. One Shared Loader, Zero Drift Between Gate and Telemetry

Both the pre-commit test runner and the daily retro audit need the same metadata from each rule file: `name`, `condition` / `astCondition`, `interruptMode`, and whether the rule is `always-on` or conditional.

Having two separate regex frontmatter parsers is exactly how four always-on rules (`condition` omitted) got misreported as "dormant" rules with zero fires. Extracting a single `rule_loader.py` (with PyYAML and a small stdlib fallback) next to the rules keeps the pre-commit gate and the telemetry script reading the exact same `RuleMeta` schema.

## 3. Make Auditing Fast Enough to Run Every Day

Scanning 54 raw session JSONL files (~15,000 messages) from scratch took 1.14 seconds. That is fine for a manual audit, too slow to drop into every morning briefing.

Because completed session logs are immutable, an mtime-and-size-keyed per-session summary cache (`~/.cache/omp-context-audit/session-cache-v1.json`) solves the bottleneck cleanly. The one edge case is forked sessions, which share parent entry IDs across two JSONL files. Recording each file's first `(timestamp, id)` key detects colliding fork groups in O(1) and runs exact shared-set deduplication only on those colliding pairs.

Measured on 54 real sessions (7-day window):

- Uncached full scan: **1,135.9 ms**
- Warm cached scan: **80.1 ms** (**14.2x speedup**, 128 KB cache file)
- Output parity (`warm == uncached` including `duplicates_skipped`): **`True`**

## 4. Close the Loop Into a 3-Line Banner

Metrics that require remembering a special CLI flag do not get checked. With cached scans down to 80 ms, the daily retro and Monday morning briefing now print a compact 3-line Harness Health banner:

```text
## 11. Harness Health (7d)

  - TTSR noise (7d): 4 rule(s) over threshold — top `always-end-with-ask` (30x, ~9,328 tok)
  - Tool friction (7d): bashInterceptor=98, edit-mismatch=60, policy-block=4, ext-block=13
  - OMP gates: config=in sync · rules=OK (33 rules compiled via bun, 33 regression cases passed)
```

One nuance worth remembering when reading rolling-window banners: right after tightening a noisy rule, its 7-day count will still look high until older sessions age out. Checking fires after the rule's last git commit timestamp separates live regressions from rolling-window history.

## Advisory Beats Blocking

Every blocking hook carries a hidden tax: a dropped tool call, a second model turn, and extra prompt tokens to re-emit the exact same patch. I converted my remaining blocking extensions to purely advisory `tool_result` hooks (`additionalContext`), added a pre-commit gate forbidding `block: true` in `agent/extensions/`, and put the same advisory pattern to work on the top two tool errors in telemetry:

- **`todo-fuzzy-hint.ts`**: caches the verbatim task strings rendered by `todo` and suggests the closest match on missing-task errors (30 failed calls across 13 sessions in 7d).
- **`edit-raw-hint.ts`**: on an `edit` hunk mismatch (63 failed calls in 7d), locates the closest lines on disk and injects the verbatim line-numbered window so the retry succeeds in one turn.

Classify every block and mismatch into telemetry, keep helpers advisory, and let mechanical gates in pre-commit hold the line.
