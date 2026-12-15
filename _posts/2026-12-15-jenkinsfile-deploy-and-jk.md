---
layout: post
title: "A Zero-Dependency Jenkinsfile Deployer and Pairing It with jk"
date: 2026-12-15
categories: devops cli python jenkins
---

Updating an inline Jenkins Pipeline job from the terminal fails in three predictable ways: a stray `\s` inside a Groovy `'''...'''` block breaks the parser, a bashism inside `sh '''...'''` fails under `/bin/sh` (`dash`), or an unguarded `${PARAM}` aborts under `set -u` ten minutes into a run.

Most Jenkins CLIs focus on triggering builds and reading logs, not catching those three bugs before a job is modified. Pairing [`jk` (`avivsinai/jenkins-cli`)](https://github.com/avivsinai/jenkins-cli) for day-to-day inspection with a single-file Python script — [`jenkinsfile-deploy.py`](https://gist.github.com/ankitg12/bfcdea7e36bfc13d7b95ae8d9d2d811c) — covers both sides without Java or `jenkins-cli.jar`.

## What `jenkinsfile-deploy.py` does

It is one Python 3.9+ stdlib file (no external packages, no `jenkins-cli.jar`) that runs four checks before touching a job:

1. **Groovy `'''...'''` escape lint (offline):** flags invalid single-backslash escapes (`\s`, `\S`, `\d`) inside triple-single-quoted strings.
2. **Embedded shell syntax check (offline):** unescapes every `sh '''...'''` block, runs `sh -n` (or `bash -n` when line 1 has a `bash` shebang), and rejects `set -o pipefail` without a `bash` shebang.
3. **Static `set -u` parameter lint (offline):** parses `parameters { ... }` and flags unguarded `${PARAM}` references inside `set -u` shell blocks.
4. **Controller Declarative validation + in-place deploy (REST + CSRF crumb):** posts to `/pipeline-model-converter/validate`, then updates `CpsFlowDefinition` in-place via `/scriptText` (preserving build history, triggers, and properties), syncs Declarative `parameters { ... }` onto `ParametersDefinitionProperty`, and verifies the stored script's SHA-256.

```console
$ curl -fsSL https://gist.githubusercontent.com/ankitg12/bfcdea7e36bfc13d7b95ae8d9d2d811c/raw/jenkinsfile-deploy.py \
    -o ~/.local/bin/jenkinsfile-deploy && chmod +x ~/.local/bin/jenkinsfile-deploy

$ jenkinsfile-deploy Jenkinsfile.my-job --lint-only
=== [1/4] Local static checks (Jenkinsfile.my-job) ===
OK: local lint passed (1 sh block(s), 0 declared param(s))

$ jenkinsfile-deploy Jenkinsfile.my-job --dry-run --url https://jenkins.example.com
=== [1/4] Local static checks (Jenkinsfile.my-job) ===
OK: local lint passed (1 sh block(s), 0 declared param(s))
=== [2/4] Controller declarative-linter ===
Jenkinsfile successfully validated.
=== DRY RUN complete (no changes applied to my-job) ===
```

## Pairing it with `jk`

For reading builds, logs, parameters, and artifacts, [`jk`](https://github.com/avivsinai/jenkins-cli) gives a `gh`-style Go CLI with OS keyring auth, cursor-paginated `jk run ls`, `--jq` filtering, `jk log --grep`, and `jk artifact download -p '*.log'`.

Two UX gaps showed up immediately in daily use, and both are now filed upstream:
- **Defaulting `<buildNumber>` to `lastBuild`** on `jk run view <job>` and `jk log <job>` ([#236](https://github.com/avivsinai/jenkins-cli/issues/236)) so checking the latest run does not require a prior `jk run ls` call.
- **A truncation footer on `jk log --tail N`** when earlier lines were elided ([#237](https://github.com/avivsinai/jenkins-cli/issues/237)), suppressed under `--plain` / `--json`.

## Prior work

Several tools already cover parts of this space:

| Tool | What it does well | Gap for inline `Jenkinsfile` deploy |
|---|---|---|
| [Jenkins `declarative-linter`](https://www.jenkins.io/doc/book/pipeline/development/) | Official controller-side Declarative Pipeline validator (`/pipeline-model-converter/validate`) | Does not lint embedded `sh` blocks or deploy `CpsFlowDefinition` |
| [`jenkinsci/jenkins-lint`](https://github.com/jenkinsci/jenkins-lint) | Official Jenkins offline + `--remote` Jenkinsfile linter (Groovy, Declarative structure, security) | Linter only; no in-place deploy or parameter sync |
| [`npm-groovy-lint`](https://github.com/nvuillam/npm-groovy-lint) | Groovy / Jenkinsfile lint and auto-fix via CodeNarc | Requires Node + Java; does not check embedded `sh` blocks or deploy |
| [`jenkins-zh/jenkins-cli` (`jcli`)](https://github.com/jenkins-zh/jenkins-cli) | Older Go Jenkins CLI for jobs, plugins, and builds | No offline `sh`/`set -u` Jenkinsfile linter or SHA-verified inline deploy |
| [`jenkins-jack`](https://github.com/tabeyti/jenkins-jack) | VS Code extension for executing Pipeline scripts and Groovy console | Editor-bound; not a standalone CLI for terminal or CI |
| [`avivsinai/jenkins-cli` (`jk`)](https://github.com/avivsinai/jenkins-cli) | Modern Go CLI for runs, logs, params, artifacts, tests, and `--jq` | Read/trigger focused; no inline `CpsFlowDefinition` lint+deploy workflow |

`jenkinsfile-deploy.py` stays small by only doing the one thing those tools leave out: offline Groovy-escape + embedded-shell + `set -u` linting, followed by a SHA-verified REST deploy.

## Why a Gist instead of a repository

A 490-line stdlib script has no build step and no dependencies. Publishing it as a [single-file Gist](https://gist.github.com/ankitg12/bfcdea7e36bfc13d7b95ae8d9d2d811c) avoids packaging and release boilerplate while keeping install to one `curl` command. A dedicated repo only earns its keep if `pre-commit` hook support (which requires a tagged git repository) or `uvx` distribution is needed later.

## Source

- [`jenkinsfile-deploy.py` (GitHub Gist)](https://gist.github.com/ankitg12/bfcdea7e36bfc13d7b95ae8d9d2d811c)
- [`avivsinai/jenkins-cli` (`jk`)](https://github.com/avivsinai/jenkins-cli) — issues [#236](https://github.com/avivsinai/jenkins-cli/issues/236) and [#237](https://github.com/avivsinai/jenkins-cli/issues/237)
- [Jenkins Pipeline Development Tools](https://www.jenkins.io/doc/book/pipeline/development/)
- [`jenkinsci/jenkins-lint`](https://github.com/jenkinsci/jenkins-lint)
- [`nvuillam/npm-groovy-lint`](https://github.com/nvuillam/npm-groovy-lint)
- [`jenkins-zh/jenkins-cli` (`jcli`)](https://github.com/jenkins-zh/jenkins-cli)
- [`tabeyti/jenkins-jack`](https://github.com/tabeyti/jenkins-jack)
