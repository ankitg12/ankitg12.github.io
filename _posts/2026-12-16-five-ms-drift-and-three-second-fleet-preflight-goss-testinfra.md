---
layout: post
title: "5ms Drift Checks and 3.7s Fleet Preflight: Deleting 350 Lines of Python for Goss and pytest-testinfra"
date: 2026-12-16 23:30:00 +0530
categories: linux tooling engineering
---

I was twenty minutes into writing a custom JSON baseline differ and a `ThreadPoolExecutor` SSH runner for Linux lab nodes when I stopped and asked a question I have had to re-learn twice this month: why am I writing 350 lines of Python for problems that have ten-year-old single-purpose tools?

Earlier in the day I had finished hardening my workstation health script — catching the [90-second `sudo` hang on a split-tunnel VPN]({% post_url 2026-12-16-ninety-second-sudo-hang-sssd-and-split-tunnel-route-watchdog %}) and [silent battery-cap false OKs]({% post_url 2026-12-16-dell-battery-cap-zram-and-silent-false-oks-on-linux %}). Two natural next steps showed up immediately:

1. **Silent drift detection on my own workstation** — catch if a package upgrade quietly puts `sss` back into `/etc/nsswitch.conf`, breaks `zram` swap, or leaves a failed systemd unit behind.
2. **Parallel preflight checks across remote SSH lab nodes** — catch dirty or kernel-tainted hosts *before* launching a multi-hour network or RDMA validation run.

My first instinct was to extend the Python script with `--save-baseline`, `--diff-baseline`, and a multi-threaded SSH probe parser. I actually wrote the draft — ~350 lines across two new modules — before stopping, running `git checkout --`, and checking what [Lindy]({% post_url 2026-12-10-stop-writing-custom-watchdogs-monit-and-drw-guard %}) tools already owned those exact jobs.

## What replaced the 350 lines

| Job | Custom draft (deleted) | Established tool (kept) | Wrapper size | Runtime |
| --- | --- | --- | --- | --- |
| Local invariant drift baseline | ~150 LOC JSON snapshot + differ | [Goss](https://github.com/goss-org/goss) ([v0.4.10](https://github.com/goss-org/goss/releases/tag/v0.4.10), Go, 2015) | 25 LOC check + YAML export | **0.005s** (10 checks) |
| Parallel SSH testbed preflight | ~200 LOC `ThreadPoolExecutor` + section parser | [pytest-testinfra](https://github.com/pytest-dev/pytest-testinfra) (2015) + [pytest-xdist](https://github.com/pytest-dev/pytest-xdist) via [uv](https://docs.astral.sh/uv/) | ~90 LOC bash + 70 LOC pytest | **3.77s** (2 hosts, 10 checks) |

Both tools are pre-2023, actively maintained, and do zero-daemon execution.

## Part 1: 5-millisecond workstation drift with Goss

[Goss](https://github.com/goss-org/goss) is a single static Go binary that validates declarative YAML assertions against files, commands, packages, and services in milliseconds. Instead of inventing a baseline JSON schema and diff format, my `machine-doctor` script emits a `goss.yaml` directly from its own config thresholds (`~/.config/machine-doctor/goss.yaml`):

```yaml
command:
  systemd-failed-units:
    exec: "systemctl --failed --no-legend --no-pager | wc -l"
    exit-status: 0
    stdout:
      - "/^0$/"
  systemd-user-failed-units:
    exec: "systemctl --user --failed --no-legend --no-pager | wc -l"
    exit-status: 0
    stdout:
      - "/^0$/"
  root-disk-below-fail-threshold:
    exec: 'test $(df -P / | awk "NR==2 {gsub(/%/, \"\", \$5); print \$5}") -lt 85'
    exit-status: 0
  inotify-max-user-watches:
    exec: 'test $(cat /proc/sys/fs/inotify/max_user_watches) -ge 524288'
    exit-status: 0
  swap-active:
    exec: 'test $(wc -l < /proc/swaps) -gt 1'
    exit-status: 0
file:
  /etc/nsswitch.conf:
    exists: true
    contents:
      - "!/^sudoers:.*\\bsss\\b/"
```

Running it locally takes five milliseconds:

```bash
$ goss -g ~/.config/machine-doctor/goss.yaml validate --format documentation
```

```text
File: /etc/nsswitch.conf: exists: matches expectation: true
File: /etc/nsswitch.conf: contains: matches expectation: ["!/^sudoers:.*\\bsss\\b/"]
...
Total Duration: 0.005s
Count: 8, Failed: 0, Skipped: 0
```

Once Goss was wired into `machine-doctor` (which already runs daily via a systemd user timer with clickable desktop alerts), a second simplification fell out immediately: **make Goss the single source of truth for read-only invariants.** When `goss.yaml` is present, `machine-doctor` runs `goss validate --format tap` first and skips the redundant Python checks for `systemd.system`, `systemd.user`, `memory.swap`, and `kernel.inotify`. Python stays strictly responsible for checks that need richer logic (GNOME suspend settings, journal MiB usage, battery NVRAM firmware attributes) and desktop notifications.

```bash
$ machine-doctor --all
```

```text
Summary: 0 fail, 0 warn, 7 ok
  [OK] goss.baseline: Goss baseline clean (10 checks)
  [OK] power.suspend: AC=1800s (30m), battery=900s (15m)
  [OK] power.battery_cap: BAT0 charge mode=Custom (dell-wmi-sysman NVRAM verified 80%)
  [OK] daemons.indexers: active indexers: recollindex.service
  [OK] storage.root: / is 23% full (673.1 GiB free)
  [OK] storage.journal: journal using 644 MiB
  [OK] timers.resume_retry: persistent network timers have retry policy
```

## Part 2: 3.7-second parallel SSH preflight with pytest-testinfra

For remote testbed hosts, I needed parallel SSH checks before a validation suite starts: no failed systemd units, root disk under 90%, no recent OOM kills or PCIe AER errors in `dmesg`, at least one non-loopback NIC link `UP`, no leftover traffic generators (`iperf3`, `ib_write_bw`, `netperf`), and optional RDMA link + `ulimit -l` memlock checks.

[pytest-testinfra](https://testinfra.readthedocs.io/en/latest/) already speaks native `ssh://` (respecting `~/.ssh/config` and `ControlMaster` multiplexing), and [pytest-xdist](https://github.com/pytest-dev/pytest-xdist) parallelizes across hosts with `-n N`. Running both through [uv](https://docs.astral.sh/uv/) means zero virtualenv maintenance and built-in [JUnit XML](https://docs.pytest.org/en/stable/how-to/output.html) output for CI or QA artifacts.

Each check is a plain 5-line pytest function grouped by marker (`base`, `clean`, `rdma`):

```python
import pytest


@pytest.mark.base
def test_dmesg_no_oom_or_pcie_aer(host) -> None:
    res = host.run(
        "dmesg -T 2>/dev/null | grep -iE 'Out of memory:|Killed process|PCIe Bus Error|AER:' | tail -n 5 || true"
    )
    faults = [ln.strip() for ln in res.stdout.splitlines() if ln.strip()]
    assert not faults, "Recent kernel faults in dmesg:\n" + "\n".join(faults)


@pytest.mark.clean
def test_no_stale_traffic_generators(host) -> None:
    res = host.run("pgrep -a -x 'iperf3|ib_write_bw|ib_read_bw|netperf|sockperf' || true")
    procs = [ln.strip() for ln in res.stdout.splitlines() if ln.strip()]
    assert not procs, "Active/stale traffic generators running:\n" + "\n".join(procs)
```

A thin bash wrapper resolves hostnames (explicit args or from a lab inventory CLI's `--json` output), maps `--profile base|clean|rdma|all` to `-m` marker expressions, and hands off to `uv run`:

```bash
exec uv run --with pytest --with pytest-testinfra --with pytest-xdist \
  pytest -n "$WORKERS" --hosts="$HOST_CSV" \
  "${MARKER_ARGS[@]}" "${JUNIT_ARGS[@]}" \
  "$SUITE" -v "${EXTRA[@]}"
```

The very first live run against two lab nodes paid for the whole bridge in under four seconds:

```bash
$ testbed-preflight <node-a> <node-b> -q --tb=line
```

```text
2 workers [10 items]
........FF
FAILED test_testbed_preflight.py::test_dmesg_no_oom_or_pcie_aer[ssh://<node-b>] - AssertionError: Recent kernel faults in dmesg:
  Out of memory: Killed process 207206 (rdma-bench) total-vm:151311952kB ...
FAILED test_testbed_preflight.py::test_no_stale_traffic_generators[ssh://<node-a>] - AssertionError: Active/stale traffic generators running:
  1687 /usr/bin/iperf3 --server --interval 0
2 failed, 8 passed in 3.77s
```

One host had recent 151 GiB kernel OOM kills in `dmesg`; the other had a lingering `iperf3 --server` left behind by an earlier run. Neither would have stopped a test runner from starting — both would have quietly poisoned a benchmark run.

Adding `--profile rdma --junit /tmp/preflight.xml` runs all 7 checks per host (including active RDMA link state and `ulimit -l` memlock headroom) in 7.3 seconds and emits standard JUnit XML for downstream tooling.

## Why not Ansible or InSpec?

- **Ansible:** Great for mutating state across fleets, heavy for read-only preflight assertions. Booting Ansible inventory + modules for five read-only checks adds startup latency and YAML indirection compared to `pytest-testinfra`'s direct SSH execution.
- **Chef InSpec:** Ruby runtime dependency and heavier packaging footprint; Goss is one static binary and `pytest-testinfra` rides on Python + `uv` I already have everywhere.
- **Custom Python:** Easy to write in an hour, painful to maintain forever. Every feature you eventually want — `-k` filtering, markers, parallel workers, `--junitxml`, SSH config handling — already exists in pytest.

## Later

- **Opt-in stale-process remediation (`--clean-stale`):** Surface the offending PIDs cleanly and offer a guarded cleanup step for lingering `iperf3` servers instead of manual SSH.
- **Remote Goss over SSH for static baselines:** For nodes that allow dropping a static binary (or piping `goss -g - validate`), pairing Goss for config invariants with `pytest-testinfra` for dynamic preflight keeps both layers declarative.

## Source

- [Goss](https://github.com/goss-org/goss) ([v0.4.10 release](https://github.com/goss-org/goss/releases/tag/v0.4.10)) — fast single-binary YAML server validation
- [pytest-testinfra](https://github.com/pytest-dev/pytest-testinfra) ([docs](https://testinfra.readthedocs.io/en/latest/)) — pytest plugin for testing infrastructure over SSH
- [pytest-xdist](https://github.com/pytest-dev/pytest-xdist) — parallel worker execution for pytest
- [uv](https://docs.astral.sh/uv/) — ephemeral `--with` dependency execution without managing venvs
