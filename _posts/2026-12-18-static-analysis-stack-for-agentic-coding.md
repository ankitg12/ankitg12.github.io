---
layout: post
title: "Static Analysis for Agentic Coding: What Each Tool Catches, What I Skipped, and a Three-Layer Sync Stack"
date: 2026-12-18
categories: ai agents tooling
series: "AI coding agent productivity"
---

Coding agents write plausible code fast enough that human review stops scaling on day one — a bad directory name shadows imports across a monorepo, a `while True` loop leaves unreachable code behind, a GitHub Actions workflow quietly runs with write permissions, or a custom bash secret scanner silently passes on macOS BSD `xargs -0`.

In an [earlier post]({% post_url 2026-12-15-python-project-harness-uv-ruff-tach-prek %}), I set up [uv](https://docs.astral.sh/uv/), [Ruff](https://docs.astral.sh/ruff/), [Tach](https://docs.gauge.sh/), and [prek](https://prek.j178.dev/) for Python subprojects. That stopped Python style and import-cycle drift, but left shell scripts, TOML/YAML configs, TypeScript extensions, GitHub Actions workflows, secrets, and multi-workstation tool installs unmanaged. This post documents the full static-analysis stack I rolled out across five personal repositories, what each tool actually caught during dry runs, what I deliberately skipped to avoid over-engineering, and how [chezmoi](https://www.chezmoi.io/) + [mise](https://mise.jdx.dev/) keep the binaries synced across macOS and Linux.

## The Three-Tier Rule: Fast on Commit, Deeper on Push, Heavy On-Demand

An agentic pre-commit hook has one hard constraint: it must finish in a second or two with near-zero false positives. Anything slow or noisy gets bypassed or burns context tokens arguing with false alarms. Every tool in this stack landed in one of three tiers based on live dry runs, not wishful thinking:

- **Pre-commit (every commit):** sub-second, deterministic, zero-noise checks scoped by file pattern.
- **Pre-push (before sharing):** 1–3 second checks that inspect git history or cross-file dead code.
- **On-demand (installed on `PATH`, not in hooks):** heavier SAST, dependency, or prose audits invoked explicitly when refactoring or auditing.

## What Each Tool Is and Why It Earned Its Slot

### 1. Hook Runner & Repo Hygiene

| Tool | What it is | Tier | Why / what it caught |
| :--- | :--- | :--- | :--- |
| [prek](https://prek.j178.dev/) | Rust drop-in replacement for `pre-commit` | Pre-commit & pre-push | Supports `repo: builtin`, which bundles `trailing-whitespace`, `end-of-file-fixer`, `check-yaml`, `check-json`, `check-added-large-files`, and `detect-private-key` directly inside the binary — zero remote hook clones, zero `rev:` pins, zero Python hook venvs. |
| [lefthook](https://github.com/evilmartians/lefthook) | Go git-hook manager | Installed (alternate) | Installed as a fast non-`pre-commit` runner for repos that prefer YAML parallel jobs over `.pre-commit-config.yaml`. |

Switching five repos from remote `pre-commit-hooks` to `prek`'s built-in hooks removed every `rev:` pin:

```yaml
repos:
  - repo: builtin
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-json
      - id: check-added-large-files
      - id: detect-private-key
```

One real catch while auditing hook setups: Git 2.48+ supports config-based `hook.<name>.event` entries alongside `core.hooksPath`. One repository had *both* a `hook.prek-managed-pre-commit` entry in `.git/config` and a `githooks/pre-commit` script invoking `prek run`, silently running the entire hook suite twice on every commit. Removing the duplicate config section cut commit hook time in half:

```bash
$ git config --show-origin --list | rg -i 'hook|prek'
file:.git/config        core.hookspath=githooks
file:.git/config        prek.managedhook=pre-commit
file:.git/config        hook.prek-managed-pre-commit.event=pre-commit

$ git config --remove-section hook.prek-managed-pre-commit
$ git config --unset prek.managedhook
```

### 2. Secret Scanning

| Tool | What it is | Tier | Why / what it caught |
| :--- | :--- | :--- | :--- |
| [gitleaks](https://github.com/gitleaks/gitleaks) | Go regex + entropy secret scanner (150+ built-in rules) | Pre-commit | Replaced ~110 lines of duplicated custom bash secret hooks across five repos with a 28-line declarative `gitleaks.toml` (`[extend] useDefault = true` + 3 custom rules). Scanned 22.7 KB staged diff in 45–67 ms. |
| [trufflehog](https://github.com/trufflesecurity/trufflehog) | Secret scanner with git-history & live-credential verification | Pre-push | Incremental scan (`--since-commit HEAD~1 --fail --no-update`) ran in ~2.1 s with zero noise as a second defense layer before push. |
| [detect-secrets](https://github.com/Yelp/detect-secrets) | Baseline-driven secret auditor | On-demand | Useful when onboarding legacy repos that need an audited `.secrets.baseline` file. |

Two sharp gotchas surfaced while testing the shared `gitleaks.toml` with [bats](https://github.com/bats-core/bats-core):

1. **`[extend] path = "gitleaks.toml"` resolves relative to CWD, not the config file.** Invoking a child TOML from another repository failed with `open gitleaks.toml: no such file or directory`. Making each cross-repo config self-contained with `[extend] useDefault = true` fixed it cleanly.
2. **Test fixtures trip your own scanner.** Synthetic tokens in `bats` tests must be split across arguments (`printf '%s%s' "ghp_" "..."`) and must avoid AWS's documentation key `AKIAIOSFODNN7EXAMPLE`, which `gitleaks` allowlists by default.

Portable pre-commit entry that works on both macOS and Linux (and falls back cleanly to built-in rules on CI runners without `~/tools`):

```yaml
- id: gitleaks
  name: gitleaks (staged secrets + custom rules)
  entry: >-
    bash -c 'cfg="$HOME/tools/gitleaks/gitleaks.toml";
    [ -f "$cfg" ] && exec gitleaks protect --staged --redact --no-banner -c "$cfg";
    exec gitleaks protect --staged --redact --no-banner'
  language: system
  pass_filenames: false
  stages: [pre-commit]
```

### 3. Python Static Analysis & Testing

| Tool | What it is | Tier | Why / what it caught |
| :--- | :--- | :--- | :--- |
| [ty](https://docs.astral.sh/ty/) | Astral's Rust Python type checker | Pre-commit | Caught **18 import errors immediately** when a new top-level `config/` directory created an implicit Python namespace package that shadowed subproject `config.py` modules. Renaming `config/` to `gitleaks/` brought `ty check .` back to zero diagnostics. |
| [Ruff](https://docs.astral.sh/ruff/) | Rust Python linter & formatter | Pre-commit | Style, bugbear, and McCabe complexity checks in milliseconds. |
| [Tach](https://docs.gauge.sh/) | Rust Python module-boundary enforcer | Pre-commit | Prevents circular imports and undeclared cross-module dependencies. |
| [pytest](https://docs.pytest.org/en/stable/) | Python test runner | Pre-commit | Fast unit tests on hook scripts (14 tests in 0.76 s). |
| [vulture](https://github.com/jendrikseipp/vulture) | Python dead-code finder | Pre-push (scoped) | Ran in 0.80 s on a hooks directory (`--min-confidence 80`) and caught a real unreachable `return count` sitting after an infinite `while True:` loop. |
| [deptry](https://deptry.com/) | Unused/missing Python dependency checker | On-demand | **Skipped in root hooks:** running `deptry .` at a utility-monorepo root produced **363 false positives** because standalone `uv` scripts don't declare dependencies in a root `pyproject.toml`. Only belongs inside packaged subprojects. |

Running `vulture` on the hooks directory immediately paid for itself:

```bash
$ vulture hooks/ --min-confidence 80
hooks/stream.py:235: unreachable code after 'while' (100% confidence)
```

Wrapping the `while True:` block in `try: ... except KeyboardInterrupt: return count` made `Ctrl-C` return the event count cleanly and satisfied both `vulture` and `ty`.

### 4. GitHub Actions, Configs, Shell, JS/TS, Lua & Docs

| Tool | What it is | Tier | Why / what it caught |
| :--- | :--- | :--- | :--- |
| [actionlint](https://github.com/rhysd/actionlint) | GitHub Actions syntax, expression & embedded shellcheck linter | Pre-commit (`^\.github/workflows/`) | Zero false positives across all workflows; catches bad expressions, invalid runner labels, and shell bugs inside `run:` blocks. |
| [zizmor](https://docs.zizmor.sh/) | Rust GitHub Actions security auditor | Pre-commit (hardened repos) | Caught real findings on the first run: missing `permissions: contents: read` (`excessive-permissions`), missing `persist-credentials: false` on `actions/checkout` (`artipacked`), and unpinned `@v4`/`@v10` action tags (`unpinned-uses`). |
| [taplo](https://taplo.tamasfe.dev/) | Rust TOML validator & formatter | Pre-commit (`\.toml$`) | Catches malformed TOML in `gitleaks.toml`, `mise` configs, and `pyproject.toml` before runtime. |
| [yamllint](https://yamllint.readthedocs.io/en/stable/) | YAML linter (`extends: relaxed`, `line-length: disable`) | Pre-commit (`\.ya?ml$`) | Catches indentation and syntax hazards in YAML configs (quote the `-d` argument inside `.pre-commit-config.yaml` or YAML treats the colon inside `{extends: relaxed}` as a nested mapping). |
| [oxlint](https://oxc.rs/docs/guide/usage/linter.html) | Rust JS/TS linter (Oxc project) | Pre-commit (`\.m?[jt]sx?$`) | Linted 9 JS files with 96 rules in **20 ms** (0 errors, 2 unused-parameter warnings); also flagged a `unicorn(prefer-string-starts-ends-with)` regex simplification in TS extensions. |
| [Biome](https://biomejs.dev/) | Rust JS/TS/JSON formatter & linter | On-demand | Available on `PATH` when a JS/TS repo wants formatting + linting in one binary. |
| [typos](https://github.com/crate-ci/typos) | Fast Rust source-code spellchecker | Pre-commit (code repos) | Zero noise on code repos. **Skipped on prose notes repos** after dry-running it flagged `PNGs` as `PN -> ON`. |
| [ShellCheck](https://www.shellcheck.net/) + [shfmt](https://github.com/mvdan/sh) + [bats](https://github.com/bats-core/bats-core) | Shell static analysis, formatting (`-i 4 -d`), and TAP testing | Pre-commit (`\.(sh\|bash)$`) | Catches unquoted expansions, bashisms, and verifies hook/script contracts cleanly. |
| [luacheck](https://github.com/lunarmodules/luacheck) + [LuaLS](https://luals.github.io/) + [StyLua](https://github.com/JohnnyMorganz/StyLua) | Lua linting, diagnostics, and formatting | Pre-commit (Lua configs) | Keeps terminal/editor Lua configs clean alongside unit tests. |
| [ast-grep](https://ast-grep.github.io/) | Structural AST search/rewrite (Rust) | On-demand | Structural code search and safe refactors across languages without brittle regexes. |
| [Semgrep](https://semgrep.dev/) | Multi-language SAST engine | On-demand | Too heavy for sub-second pre-commit hooks on personal repos; kept installed on `PATH` for explicit security audits. |
| [lychee](https://lychee.cli.rs/) + [rumdl](https://github.com/rvben/rumdl) | Rust link checker and Markdown linter | On-demand | `lychee --offline` caught a host-specific symlink (`~/.local/bin/...`) missing on another OS — great for manual doc sweeps, too host-dependent for blocking commits across machines. |

Hardening a workflow after `zizmor` reported `artipacked`, `excessive-permissions`, and `unpinned-uses` brought it to zero findings:

```bash
$ zizmor --offline --no-progress .github/workflows/ci.yml
 INFO zizmor: 🌈 zizmor v1.33.1
 INFO audit: zizmor: 🌈 completed .github/workflows/ci.yml
No findings to report. Good job! (2 suppressed)
```

One anti-over-engineering nuance: commit-SHA pinning (`uses: actions/checkout@11d5960... # v4`) is strictly for **remote GitHub Actions** running on GitHub's runners, not local tools. On simpler personal sync workflows where I didn't want to track SHA bumps, I added `persist-credentials: false` without wiring `zizmor` into their commit hooks.

## Cross-Workstation Sync: The Three-Layer Stack

Installing 27 CLIs on one laptop is useless if your Linux box or next machine drifts out of sync. Rather than writing a custom bash installer, I split workstation state into three non-overlapping layers:

| Layer | Tool | Owns | Config |
| :--- | :--- | :--- | :--- |
| **1. Dotfiles & triggers** | [chezmoi](https://www.chezmoi.io/) | Config files, templates, change-triggered hooks | Dotfiles repo |
| **2. Cross-OS dev CLIs** | [mise](https://mise.jdx.dev/) | All portable CLIs & static analyzers (`aqua:` binaries + `pypi:` via `uv` + Node) | `~/.config/mise/config.toml` |
| **3. Repo git gates** | [prek](https://prek.j178.dev/) | Local `pre-commit` (`repo: builtin` + `repo: local`) & `pre-push` checks | Per-repo `.pre-commit-config.yaml` |
| **OS-only packages** | `apt` / [Homebrew](https://brew.sh/) / `winget` | OS networking tools, macOS GUI casks, LuaRocks (`luacheck`, `busted`) | OS bootstrap scripts |

Checking `mise registry` confirmed that 22 of the static-analysis tools already ship as first-class short names (backed by the embedded Aqua registry or `pypi:` via `uv`), and the remaining 5 Python tools (`deptry`, `detect-secrets`, `pytest`, `tach`, `vulture`) work directly via `"pypi:<pkg>"`:

```toml
# ~/.config/mise/config.toml (excerpt)
[tools]
uv = "latest"
prek = "latest"
lefthook = "latest"

gitleaks = "latest"
trufflehog = "latest"
"pypi:detect-secrets" = "latest"

ruff = "latest"
ty = "latest"
"pypi:tach" = "latest"
"pypi:vulture" = "latest"
"pypi:deptry" = "latest"
"pypi:pytest" = "latest"

ast-grep = "latest"
semgrep = "latest"
actionlint = "latest"
zizmor = "latest"
taplo = "latest"
yamllint = "latest"
oxlint = "latest"
biome = "latest"
typos = "latest"
lychee = "latest"
rumdl = "latest"
shellcheck = "latest"
shfmt = "latest"
bats = "latest"
stylua = "latest"
lua-language-server = "latest"
```

A 10-line `chezmoi` `run_onchange_after_20-mise-install.sh.tmpl` hashes `dot_config/mise/config.toml` so `chezmoi apply` runs `mise install --yes` only when the tool manifest actually changes:

```bash
#!/usr/bin/env bash
# mise config hash: {{ include "dot_config/mise/config.toml" | sha256sum }}
set -euo pipefail

export PATH="$HOME/.local/bin:/opt/homebrew/bin:$PATH"
if ! command -v mise >/dev/null 2>&1; then
  echo "mise-sync: install mise, then run 'mise install'" >&2
  exit 0
fi

mise install --yes
```

Validating the manifest and template before committing confirmed all 37 declared tools resolved to real versions:

```bash
$ taplo check dot_config/mise/config.toml
 INFO taplo:lint_files:collect_files: found files total=1 excluded=0

$ chezmoi execute-template < run_onchange_after_20-mise-install.sh.tmpl | shellcheck -s bash -
# (exit 0, no output)
```

To expose `mise`-managed binaries to both interactive terminals and non-interactive agent subshells without shell-activation overhead, `~/.profile`, `~/.bashrc`, and `~/.zshrc` prepend `~/.local/share/mise/shims` when that directory exists.

## Why Not X?

- **Why not [aqua](https://aquaproj.github.io/) standalone?** `mise` embeds the Aqua registry natively *and* adds `pypi:` (`uv`-backed), `npm:`, `cargo:`, and language runtimes in one TOML file. Standalone `aqua` still leaves Python CLIs (`vulture`, `tach`, `deptry`, `semgrep`, `detect-secrets`) needing a second installer.
- **Why not a `Brewfile`?** Homebrew is great for macOS GUI casks and OS packages, weak on Linux machines that already use `apt` + `uv`, and unavailable on Windows.
- **Why not [Nix / Home Manager](https://nix-community.github.io/home-manager/) or [Devbox](https://www.jetify.com/devbox)?** Home Manager overlaps with `chezmoi` and carries steep cross-OS maintenance overhead; Devbox targets per-project isolated shells rather than a global `PATH` shared by coding agents across repos.
- **Why not a shared `.pre-commit-hooks.yaml` repo for the common hooks?** External `pre-commit` repositories require pinning and bumping `rev:` SHAs across every consumer repo whenever you tweak a hook. Using `prek`'s `repo: builtin` + lean `repo: local` entries eliminated remote pins without adding an extra abstraction layer.

## Not Checked

- Running `chezmoi apply` end-to-end on a fresh Linux host to time a cold `mise install --yes` across all 37 tools (verified resolution with `mise ls` and template syntax with `shellcheck` on macOS only).
- Wiring `deptry` inside individual Python subprojects that maintain their own `pyproject.toml` instead of the monorepo root.

## Source

- [prek](https://prek.j178.dev/) · [lefthook](https://github.com/evilmartians/lefthook)
- [mise](https://mise.jdx.dev/) · [chezmoi](https://www.chezmoi.io/) · [aqua](https://aquaproj.github.io/) · [Homebrew](https://brew.sh/) · [Home Manager](https://nix-community.github.io/home-manager/) · [Devbox](https://www.jetify.com/devbox)
- [gitleaks](https://github.com/gitleaks/gitleaks) · [trufflehog](https://github.com/trufflesecurity/trufflehog) · [detect-secrets](https://github.com/Yelp/detect-secrets)
- [uv](https://docs.astral.sh/uv/) · [Ruff](https://docs.astral.sh/ruff/) · [ty](https://docs.astral.sh/ty/) · [Tach](https://docs.gauge.sh/) · [pytest](https://docs.pytest.org/en/stable/) · [vulture](https://github.com/jendrikseipp/vulture) · [deptry](https://deptry.com/)
- [actionlint](https://github.com/rhysd/actionlint) · [zizmor](https://docs.zizmor.sh/) · [taplo](https://taplo.tamasfe.dev/) · [yamllint](https://yamllint.readthedocs.io/en/stable/)
- [oxlint](https://oxc.rs/docs/guide/usage/linter.html) · [Biome](https://biomejs.dev/) · [typos](https://github.com/crate-ci/typos) · [ast-grep](https://ast-grep.github.io/) · [Semgrep](https://semgrep.dev/)
- [ShellCheck](https://www.shellcheck.net/) · [shfmt](https://github.com/mvdan/sh) · [bats](https://github.com/bats-core/bats-core) · [luacheck](https://github.com/lunarmodules/luacheck) · [LuaLS](https://luals.github.io/) · [StyLua](https://github.com/JohnnyMorganz/StyLua)
- [lychee](https://lychee.cli.rs/) · [rumdl](https://github.com/rvben/rumdl)
