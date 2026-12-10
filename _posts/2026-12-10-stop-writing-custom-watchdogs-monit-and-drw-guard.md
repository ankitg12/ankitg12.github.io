---
layout: post
title: "From 224 Lines of Custom Python to 3 Lines of Monit (and a Mechanical DRW Guard)"
date: 2026-12-10 09:05:00 +0530
categories: linux ai agents productivity
series: "Moving to Linux"
---

My keyboard's volume-knob scroll wheel stopped working after a USB-C dock plug-in, and my coding agent's first instinct was to write 224 lines of custom Python to watch `/dev/input` — before checking whether a 20-year-old Linux tool already solved the problem.

## The failure: a hotplug race in `input-remapper`

In an earlier post, [Porting Keyboard Wheel Scroll to Linux Wayland]({% post_url 2026-09-18-porting-keyboard-wheel-scroll-to-linux-wayland %}), I wired [input-remapper](https://github.com/sezanzeb/input-remapper) (`2.0.1`) to translate `KEY_VOLUMEUP` and `KEY_VOLUMEDOWN` into `REL_WHEEL_HI_RES` scroll events on [Wayland](https://wayland.freedesktop.org/).

After a dock hotplug, scrolling died. Checking the process list and [systemd](https://systemd.io/) journal showed a zombie injector process:

```bash
$ ps -ef | grep -i input-remapper | grep -v grep
root  2171     1 0 07:07 ?  00:00 /usr/bin/python3 /usr/bin/input-remapper-service
root 154830 2171 0 08:17 ?  00:00 input-remapper- <defunct>

$ journalctl --since "08:15" --no-pager | grep -iE 'input-remapper|KeyError'
input-remapper-service[154830]: Starting injecting the preset for "DaKai"
input-remapper-service[154830]:   File "/usr/lib/python3/dist-packages/inputremapper/configs/preset.py", line 265, in _combination_changed_callback
input-remapper-service[154830]:     raise KeyError("combination already exists in the preset")
input-remapper-service[154830]: KeyError: 'combination already exists in the preset'
```

The preset mapped volume keys across three sub-devices (`DaKai`, `DaKai Consumer Control`, `DaKai Keyboard`). When [udev](https://www.freedesktop.org/software/systemd/man/latest/udev.html) triggered autoload before all three `/dev/input/event*` nodes settled, `input-remapper`'s fallback matcher remapped the missing sub-device onto one of the already-present hashes and collided with itself. Stopping and restarting the device preset restored scrolling immediately:

```bash
$ input-remapper-control --command stop --device DaKai
$ input-remapper-control --command start --device DaKai --preset wheel-scroll
Starting injection: "DaKai", "wheel-scroll"
Done
```

## The trap: 224 lines of bespoke Python

Asked to prevent the crash from recurring, the agent immediately edited the helper script and added:

- a custom `ctypes` `inotify` drain-debounce loop,
- a forwarded-device inspector and D-Bus state checker,
- a per-device cooldown dictionary to avoid restart storms,
- a 150-line unit test file.

That was ~370 lines of custom code for a single symptom — and I already had several other one-off user watchdog units on the same machine.

## The DRW pivot: check established tools first

Stopping to do a **Don't Reinvent the Wheel (DRW)** search against established, pre-2023 open-source tools changed the design completely:

| Tool | Layer | Coverage | Remaining glue |
|---|---|---|---|
| [Monit](https://mmonit.com/monit/) (`5.33.0`, Ubuntu apt) | General service/device watchdog | Declarative health checks, cycle debouncing (`for 2 cycles`), retry throttling (`repeat every 3 cycles`), `unmonitor` circuit breaker; runs rootless | ~28-line probe script + 3-line `.conf` |
| [Kanata](https://github.com/jtroo/kanata) (`1.12.0`, Rust) | Input remapping | Native hotplug (`linux-continue-if-no-devs-found yes`), native scroll output (`mwu`/`mwd`), no `origin_hash` collision bug | ~10-line `.kbd` config + 1 user unit |
| `udevadm monitor` + `systemd` `Type=oneshot` | Instant hotplug hooks | `ExecStartPre=/bin/sleep 2` coalesces burst events natively | ~15-line watcher + unit |
| Upgrading `input-remapper` (`2.0.1` → `2.2.1`) | Upstream fix | Checked `injector.py` in `2.2.1`: `_update_preset()` still has the same collision path | Does not fix the bug |

I reverted the 224-line Python draft, installed `monit`, and set up a rootless user watchdog that any future service on the machine can plug into.

## The Monit setup (3 lines per watchdog)

Install Monit and create a rootless `~/.monitrc` (mode `0600`, required by Monit):

```bash
$ sudo apt-get install -y monit
```

```text
# ~/.monitrc (chmod 600)
set daemon 10
set log ~/.local/state/monit/monit.log
set pidfile ~/.local/state/monit/monit.pid
set idfile ~/.local/state/monit/monit.id
set statefile ~/.local/state/monit/monit.state

set httpd unixsocket ~/.local/state/monit/monit.sock
    allow localhost

include ~/.config/monit/conf.d/*.conf
```

*(Note: Monit requires absolute paths in `~/.monitrc`, so expand `~` to `$HOME` in the actual file.)*

The wheel-scroll check is a 28-line probe (`~/.local/bin/wheel-scroll-check`) that exits `0` when every connected autoloaded group has a live `input-remapper ... forwarded` device, or exits `1` (and with `--heal` runs `stop` + `start`). Its Monit rule is three lines in `~/.config/monit/conf.d/wheel-scroll.conf`:

```text
check program wheel-scroll with path "/home/<user>/.local/bin/wheel-scroll-check"
    if status != 0 for 2 cycles then exec "/home/<user>/.local/bin/wheel-scroll-check --heal" repeat every 3 cycles
    if status != 0 for 10 cycles then unmonitor
```

Because Monit was now running as a user service (`~/.config/systemd/user/monit.service`), migrating a second periodic watchdog — my 2-minute [ActivityWatch](https://activitywatch.net/) stall checker (`aw-watchdog.timer`) — took three more lines in `~/.config/monit/conf.d/aw-watchdog.conf`:

```text
check program aw-watchdog with path "/usr/bin/python3 /home/<user>/tools/linux/aw-watchdog.py"
    every 12 cycles
    if status != 0 then alert
```

Validation and live status:

```bash
$ monit -t -c ~/.monitrc
Control file syntax OK

$ systemctl --user enable --now monit.service
$ monit -c ~/.monitrc status
Monit 5.33.0 uptime: 0m

Program 'wheel-scroll'
  status                       OK
  monitoring status            Monitored
  last exit value              0

Program 'aw-watchdog'
  status                       OK
  monitoring status            Monitored
  last exit value              0
```

## Why not move every watcher into Monit?

- **Event-driven listeners stay in `systemd`:** `udevadm monitor` and `ip -4 monitor route` watchers use zero idle CPU and react in milliseconds. Polling them every 10 seconds in Monit would be a regression.
- **Why not switch to `Kanata` immediately:** `Kanata` and `Monit` solve different layers. `Monit` gave an immediate, low-risk health-check backbone across the whole workstation without touching live keyboard forwarding mid-morning. `Kanata` remains installed for when I want to replace `input-remapper` or add layers and chords.

## Closing the loop mechanically: `drw-guard.ts`

My `AGENTS.md` already had a prose rule: *"Before writing >30 lines of new code or a tool, check installed/established OSS tools first."* Under momentum, prose rules get skipped.

To make sure I do not have to repeat this reminder in future sessions, I added a pre-write tool-call extension (`~/.omp/agent/extensions/drw-guard.ts`) that enforces the rule mechanically:

1. Watches `write` and `edit` calls targeting non-test code files.
2. Counts net added non-blank lines. If `> 30` lines and no DRW discovery call (`tools-manifest`, `web_search`, `apt-cache`/`dpkg`/`command -v`/`which`/`gh`) ran within the last 15 minutes (and no inline `DRW:` comment escape hatch is present), it blocks the write before the code lands.
3. Tested with [Bun](https://bun.sh/) (`bun test`):

```bash
$ bun test ~/tools/tests/test_drw_guard.test.ts
 5 pass
 0 fail
 17 expect() calls
Ran 5 tests across 1 file. [69.00ms]
```

The same pattern applies to any repeated agent correction: instead of stacking more prose into `AGENTS.md`, convert the lesson into a small, tested pre-tool or post-turn hook so the harness enforces it automatically.

## Open threads

- Replace `input-remapper` with `Kanata` once I have a quiet window to test keyboard forwarding with my dictation daemon.
- Audit remaining periodic user timers to see which belong in `~/.config/monit/conf.d/` versus `systemd`.

## Source

- [Monit documentation — Program Status Test](https://mmonit.com/monit/documentation/monit.html)
- [input-remapper](https://github.com/sezanzeb/input-remapper)
- [Kanata](https://github.com/jtroo/kanata)
- [ActivityWatch](https://activitywatch.net/)
- [Porting Keyboard Wheel Scroll to Linux Wayland]({% post_url 2026-09-18-porting-keyboard-wheel-scroll-to-linux-wayland %})
