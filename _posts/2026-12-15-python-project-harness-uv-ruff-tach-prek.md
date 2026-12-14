---
layout: post
title: "A Fast, Zero-Drift Python Project Harness: uv, Ruff, Tach, Copier, and prek"
date: 2026-12-15
categories: python tooling engineering
---

Small Python CLIs and monorepo utilities rot in the exact same way: one file grows a 25-branch function, two modules quietly import each other in a circle, and every commit either skips checks or waits on slow hook environments.

Instead of writing prose style guides that nobody enforces, I standardized my Python projects around five small, composable tools that turn architecture and hygiene into sub-second mechanical gates: [uv](https://docs.astral.sh/uv/), [Ruff](https://docs.astral.sh/ruff/), [Tach](https://docs.gauge.sh/), [Copier](https://copier.readthedocs.io/), and [prek](https://prek.j178.dev/).

## The Stack at a Glance

| Layer | Tool | What It Enforces | Typical Runtime |
| --- | --- | --- | --- |
| Environment & lockfile | [uv](https://docs.astral.sh/uv/) | Reproducible `.venv` + `uv.lock`, zero host-Python drift | ~0.5–2s sync |
| Lint & complexity | [Ruff](https://docs.astral.sh/ruff/) | Style, imports, bugbear, and McCabe `C901 <= 15` with zero per-file ignores | ~20ms |
| Module boundaries | [Tach](https://docs.gauge.sh/) | Strictly acyclic layered DAG (`tach check --exact`) + affected-only tests (`tach test`) | ~50ms check |
| Git hooks | [prek](https://prek.j178.dev/) | Rust drop-in for `pre-commit`; native Rust `pre-commit-hooks`, zero hook venvs | ~0.56s warm |
| Project scaffolding | [Copier](https://copier.readthedocs.io/) | One-command template (`project-init`) for new subprojects | ~1.7s incl. `uv sync` |

## 1. Zero-Ignore Complexity Limits with Ruff

Adding `C901` (McCabe cyclomatic complexity) to `ruff.toml` with a ceiling of `15` stops functions from turning into unmaintainable 200-line dispatchers. The key rule: **zero per-file `C901` ignores on production code**. If a function crosses 15, split out a table-driven dispatcher or argument parser right away.

```toml
# ruff.toml
line-length = 120
target-version = "py311"

[lint]
select = ["E", "F", "W", "I", "B", "C901", "UP"]
ignore = ["E501"]

[lint.mccabe]
max-complexity = 15
```

```bash
$ uv run ruff check
```
```text
All checks passed!
```

## 2. Acyclic Layer Boundaries and Affected-Only Tests with Tach

Linting catches local complexity, not architectural drift. [Tach](https://docs.gauge.sh/) enforces an explicit, strictly acyclic dependency graph in `tach.toml` with `exact = true` (every declared dependency must be real, and every real import must be declared).

```toml
# tach.toml
exact = true
source_roots = ["."]

[[modules]]
path = "paths"
depends_on = []

[[modules]]
path = "registry"
depends_on = ["paths"]

[[modules]]
path = "cli"
depends_on = ["paths", "registry"]
```

```bash
$ uv run tach check --exact
```
```text
✅ All modules validated!
```

Once `tach.toml` is accurate, you get affected-only test runs for free via `tach test`:

```bash
$ uv run tach test --base HEAD -- -q
```
```text
[Tach] Skipped 31 tests (2 files) - unaffected by current changes.
```

Breaking an existing cycle usually takes one of three small patterns:
- **Leaf extraction:** move shared config/path helpers into a zero-dependency leaf module (`paths`).
- **Dependency injection:** pass a probe or callback from the CLI layer instead of letting core modules import providers.
- **Delete facade callbacks:** have CLI submodules import their owning modules directly instead of reaching back through a top-level entrypoint module.

## 3. Auto-Discovering Monorepo Pre-Commit with `prek`

In a monorepo with multiple Python subprojects, copy-pasting two hooks per directory in `.pre-commit-config.yaml` does not scale. Instead, one 35-line script (`scripts/check_subprojects.sh`) maps staged file paths up to their enclosing `tach.toml` directory and runs `uv run ruff check && uv run tach check --exact` inside each touched subproject.

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
      - id: detect-private-key
  - repo: local
    hooks:
      - id: gitleaks
        name: gitleaks (staged secrets scan)
        entry: gitleaks protect --staged --redact --no-banner
        language: system
        pass_filenames: false
        stages: [pre-commit]
      - id: check-tach-subprojects
        name: ruff + tach check --exact (touched tach.toml subprojects)
        entry: ./scripts/check_subprojects.sh
        language: system
        files: ^[^/]+/.*(\.py|tach\.toml|ruff\.toml)$
        pass_filenames: true
        stages: [pre-commit]
```

Switching the hook runner from Python `pre-commit` to [prek](https://prek.j178.dev/) (`uv tool install prek && prek install --overwrite`) keeps the exact same `.pre-commit-config.yaml` while running all five `pre-commit-hooks` natively in Rust with zero hook virtual environments. Using the local [gitleaks](https://github.com/gitleaks/gitleaks) binary (`language: system`, ~58ms) also avoids downloading a Go toolchain behind corporate proxies.

```bash
$ prek run --files subproj_a/tach.toml subproj_b/tach.toml
```
```text
trim trailing whitespace.................................................Passed
fix end of files.........................................................Passed
check yaml...........................................(no files to check)Skipped
check for added large files..............................................Passed
detect private key.......................................................Passed
gitleaks (staged secrets scan)...........................................Passed
ruff + tach check --exact (touched tach.toml subprojects)................Passed
```

On the same 3-file warm run across 9 hooks, `prek` finished in **0.56s** vs **0.77s** for `pre-commit`, and cold runs avoid downloading Python or Go hook environments entirely.

## 4. One-Command Scaffolding with Copier

To avoid re-creating `pyproject.toml`, `ruff.toml`, `tach.toml`, and `.pre-commit-config.yaml` by hand, a thin 30-line wrapper (`project-init`) calls `uvx copier copy` against a local [Copier](https://copier.readthedocs.io/) template and runs `uv sync`:

```bash
$ project-init ./demo-proj --defaults -d project_name=demo-proj -d language=python
```
```text
Copying from template version 0.0.0
    create  pyproject.toml
    create  ruff.toml
    create  tach.toml
    create  .pre-commit-config.yaml
    create  ARCHITECTURE.md
    create  CLAUDE.md
[project-init] running uv sync in ./demo-proj ...
```

From zero to a locked environment passing `uv run ruff check` and `uv run tach check --exact` takes under 2 seconds.

## Why Not X?

- **Why not a custom Python scaffolder instead of Copier?** Writing a bespoke template engine means maintaining variable prompting, conditional file rendering, and update merges forever. `uvx copier copy` does all of it out of the box behind a 30-line shell wrapper.
- **Why not `import-linter` instead of Tach?** `tach` is written in Rust, validates `exact = true` in ~50ms, and ships `tach test` for affected-only `pytest` runs from the same dependency graph.
- **Why not keep Python `pre-commit`?** `prek` reads the exact same `.pre-commit-config.yaml`, needs zero config migration, runs standard `pre-commit-hooks` natively in Rust, and supports monorepo workspaces.

## Later

- Add a `--adopt` mode to the Copier template (`_skip_if_exists`) to onboard legacy subprojects without touching existing docs.
- Pin every CLI entrypoint in the monorepo to its own `.venv/bin/python` (with a host `python3` fallback) so `PATH` invocations never drift from `uv.lock`.

## Source

- [uv documentation](https://docs.astral.sh/uv/)
- [Ruff documentation](https://docs.astral.sh/ruff/)
- [Tach documentation](https://docs.gauge.sh/)
- [Copier documentation](https://copier.readthedocs.io/)
- [prek documentation](https://prek.j178.dev/)
- [gitleaks](https://github.com/gitleaks/gitleaks)
