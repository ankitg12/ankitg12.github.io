---
layout: post
title: "One Rules Corpus, Two Engines"
date: 2026-12-18
categories: ai agents
series: "AI coding agent productivity"
---

My agent had a written instruction to search the web for an existing tool before building anything new. It read the relevant source files first and searched afterwards — only when I asked whether the search had happened at all. Prose rules do not enforce themselves.

This post covers what I changed in response: the rules corpus my two coding-agent harnesses share was audited for drift, the engines' reminder-latch semantics were unified, one engine's built-in rules were exported into the shared corpus, and the "search first" instruction became a mechanical gate that counts searches against the number of options selected. It follows the configuration concerns in [Patterns of Agentic AI]({% post_url 2026-03-29-patterns-of-agentic-ai %}).

## The audit came first

Before changing anything, an inventory of both harnesses (rules, hooks, extensions) established that the hand-written corpus was already single-source: one directory of Markdown rules, read natively by one engine and by a hook in the other. The drift was elsewhere:

- The hook engine ignored `repeatMode` (whether a reminder may fire again) that the other engine honored.
- The hook could not read the second engine's built-in rules at all.
- The audit tooling to *see* effective policy did not exist.

`ttsr-audit` now prints that policy table — every rule, both engines, effective repeat mode and gap, and whether the regex-only hook can fire it:

```
$ ttsr-audit --only ts-no-any
rule                               dir              omp          agy            omp-repeat     agy-repeat
ts-no-any                          rules-builtins   re1/ast0     regex          after-gap/25   after-gap/25

total=1 dirs={'rules-builtins': 1}
```

```
$ ttsr-audit | tail -2

total=65 dirs={'rules': 39, 'rules-builtins': 21, '—': 5}
```

65 unique rules: 39 hand-written corpus rules, 21 exported built-in rules, and 5 built-ins that stayed engine-only (see below).

## Latch semantics, unified

A reminder rule needs a repeat policy: fire once per session, or refire after N user turns. The two engines disagreed — one honored a frontmatter `repeatMode: after-gap` with a 25-turn gap, the other latched forever per session. Both now implement the same contract: frontmatter wins, then the engine global, then `after-gap`/25. Explicit `once` still fires a single time. Turn counting uses the transcript's user-input steps on the hook side, state migrated from the legacy fired-list shape automatically, and compaction clears the latch while preserving the turn index.

## Built-in rules, exported not copied

The second engine ships 26 built-in rules. 21 are regex-matchable and now exist as generated Markdown in the shared corpus; 5 are AST-pattern-only (matchers over a parsed tree) and cannot be expressed as regexes, so they remain engine-only and are named in the generated README. Regeneration is one command, and the generator wipes and rewrites its output directory so stale rules cannot linger:

```
$ python3 ~/tools/export_omp_builtin_rules.py --dry-run
builtins=26 exported=21 skipped=5
```

One implementation detail earned its keep: the gate unquotes frontmatter scalars with Python's [`json` module](https://docs.python.org/3/library/json.html), so the generator quotes with `json.dumps` — regex backslashes survive the round trip exactly, which a hand-rolled quoting scheme would eventually get wrong.

Live-fire check through the real hook, one corpus rule and one exported built-in:

```
$ printf '%s' '{"hookEventName":"PreToolUse","conversationId":"demo-1","toolCall":{"name":"write_file","args":{"Path":"x.ts","Content":"const x: any = 1"}}}' | python3 ~/tools/agy-hooks/ttsr-tool-gate.py
{"decision": "deny", "reason": "User-defined rule matched tool-call arguments. ... rule=\"ts-no-any\" ..."}
```

## Search first, counted

The failure that started this work was a skipped web search before building. The fix is a gate on both harnesses:

- A reuse-mode selection arms it (floor: 1 search; the question tool stays allowed until the user actually selects).
- The selection itself sets the requirement: **at least as many successful searches as options selected**. One search cannot service five checks. Searches done before the selection do not count toward it.
- While the count is short, every other tool is blocked, and the reason carries progress (`progress: 2/5`).

```
[reuse-drw-gate] Blocked: after a reuse selection, at least 5 web search(es)
are required — one per selected option (progress: 2/5). ...
```

Why not adopt a general-purpose sync tool such as [rulesync](https://github.com/dyoshikawa/rulesync)? It compiles instruction files between agent tools — a text-file model. The setup here is not file copies but one corpus consumed natively by both engines, with engine-side mechanisms (blocking, latch resets) per harness. An external syncer would have modeled the wrong layer; the missing pieces were a generator, an audit, and aligned semantics, all of which now live in-tree.

## Not checked

- One engine cannot reset its once-only latches mid-session (no API for it); the legacy text-scope rules still cannot fire in the tool-only hook engine. Both are capability gaps, recorded rather than papered over.
- Whether the counted gate changes behavior in long sessions beyond the test suites (33 hook tests, 49 extension tests, all passing) is unmeasured.

## Source

- Hook engine gate and reuse gate: `~/tools/agy-hooks/` (`ttsr-tool-gate.py`, `reuse-freeze.py`, `turn_state.py`)
- Generator: `~/tools/export_omp_builtin_rules.py`; audit: `~/tools/ttsr_audit.py`
- Contract doc: `~/Notes/omp/gate-spec.md`; inventory: `~/Notes/omp/rules-cross-harness.md`
- Screened sync tool: [dyoshikawa/rulesync](https://github.com/dyoshikawa/rulesync)
- Prior post: [Patterns of Agentic AI]({% post_url 2026-03-29-patterns-of-agentic-ai %})
