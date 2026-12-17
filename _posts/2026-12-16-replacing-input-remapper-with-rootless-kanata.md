---
layout: post
title: "Replacing input-remapper with Rootless Kanata (and the ydotool Grab Bug)"
date: 2026-12-16
categories: linux wayland productivity
series: "Moving to Linux"
---

My volume-knob scroll wheel stopped working again after a USB dock double-bounce, even though its health check reported `exit 0` and [Monit](https://mmonit.com/monit/) showed the service green.

Three months ago, I [ported my Windows AutoHotkey volume-knob scroll remap to Linux Wayland]({% post_url 2026-09-18-porting-keyboard-wheel-scroll-to-linux-wayland %}) using [input-remapper](https://github.com/sezanzeb/input-remapper). On Windows, [AutoHotkey](https://github.com/AutoHotkey/AutoHotkey) hooks the OS-merged keyboard stream (`SetWindowsHookEx(WH_KEYBOARD_LL)`) and never notices a USB hub re-enumerating a keyboard. Under [Wayland](https://wayland.freedesktop.org/), compositors block user-space global input hooks, so remappers sit at the kernel [evdev](https://www.kernel.org/doc/html/latest/input/input.html) → [uinput](https://docs.kernel.org/input/uinput.html) boundary. That kernel layer is solid; `input-remapper` 2.0.1 was the fragile part.

## Why input-remapper kept breaking

Inspecting the [systemd](https://systemd.io/) journal for `input-remapper-daemon.service` after a USB dock bounce showed the exact failure sequence:

```bash
$ journalctl -u input-remapper-daemon.service --since "2026-12-14 00:00:00" --no-pager -n 120
Dec 15 11:21:16 workstation input-remapper-daemon[2597]: Request to autoload for "Sino Wealth USB Keyboard"
Dec 15 11:21:16 workstation input-remapper-daemon[2597]: Loading preset from "~/.config/input-remapper-2/presets/Sino Wealth USB Keyboard/wheel-scroll.json"
Dec 15 11:21:16 workstation input-remapper-daemon[2597]: Starting injecting the preset for "Sino Wealth USB Keyboard"
Dec 15 11:21:17 workstation input-remapper-daemon[2597]: Request to autoload for "Sino Wealth USB Keyboard"
Dec 15 11:21:17 workstation input-remapper-daemon[2597]: Not autoloading the same preset "wheel-scroll" again for group "Sino Wealth USB Keyboard"
Dec 15 11:21:20 workstation input-remapper-daemon[2597]: Request to autoload for "Sino Wealth USB Keyboard"
Dec 15 11:21:20 workstation input-remapper-daemon[2597]: Not autoloading the same preset "wheel-scroll" again for group "Sino Wealth USB Keyboard"
Dec 15 11:21:27 workstation input-remapper-daemon[2597]: /dev/input/event48 fd broke
Dec 15 11:21:27 workstation input-remapper-daemon[2597]: /dev/input/event46 fd broke
```

Three behaviors in `input-remapper` 2.0.1 (`daemon.py` and `injection/injector.py`) combined to break scrolling silently:

1. **15-second `AutoloadHistory` cooldown (`daemon.py:130`):** When the USB hub re-enumerated the keyboard onto new nodes (`/dev/input/event20` and `/dev/input/event22`) one second later, `input-remapper` refused to autoload the same preset again.
2. **10-second stale device-list cache (`daemon.py:249`):** `groups.refresh()` cached device discovery for 10 seconds during hotplug churn.
3. **Zombie forwarded `uinput` node (`injector.py:187`):** When `event46` and `event48` died (`fd broke`), the injector process stayed alive waiting on `_msg_listener()`. Its virtual `"input-remapper Sino Wealth USB Keyboard forwarded"` node remained registered, fooling a name-based health check into returning `0` while the real keyboard nodes sat ungrabbed:

```bash
$ python3 -c 'import evdev
for p in ("/dev/input/event20", "/dev/input/event22"):
    d = evdev.InputDevice(p)
    d.grab(); d.ungrab(); print(p, "WAS NOT GRABBED (free!)")'
/dev/input/event20 WAS NOT GRABBED (free!)
/dev/input/event22 WAS NOT GRABBED (free!)
```

I first rebuilt the watchdog around real `EVIOCGRAB` probes, forced `stop` + `start` healing, an `inotifywait` `/dev/input` hotplug watcher, and a hardened Monit check. That worked — and immediately raised the obvious question: why run three watchdogs to keep a Python + [D-Bus](https://www.freedesktop.org/wiki/Software/dbus/) GUI daemon alive for a two-key remap?

## Comparing Linux evdev remappers

| Tool | Runtime | Hotplug | Tunable high-res scroll (`960`) | Verdict |
|---|---|---|---|---|
| [input-remapper](https://github.com/sezanzeb/input-remapper) 2.0.1 | Python + D-Bus | Per-device JSON presets, 15s cooldown | Yes | Retired |
| [keyd](https://github.com/rvaiya/keyd) v2.6.0 | C daemon | Native wildcard (`[ids] *`) | Fixed step (felt slower) | Tested, skipped |
| [interception-tools](https://gitlab.com/interception/linux/tools) 0.6.8 | C `udevmon` pipeline | `udev` per-device | Yes, with custom ~40-line C filter | Skipped |
| [xremap](https://github.com/xremap/xremap) | Rust daemon | Native | Cannot emit mouse scroll from keys | Ruled out |
| [Kanata](https://github.com/jtroo/kanata) v1.12.0 | Single Rust binary | Native `evdev` hotplug | Yes (`(mwheel-down 50 960)`) | Adopted |

`keyd` v2.6.0 ran rootless and felt clean, but its fixed scroll step was slower than the `960` high-resolution wheel distance (`8 × 120` ticks per detent) I was used to. [Kanata](https://github.com/jtroo/kanata) matched the exact scroll speed with a 12-line config and no custom C code.

## Migrating to rootless Kanata

Because my user is already in the `input` and `uinput` groups, Kanata runs as a rootless `systemd --user` service — no `sudo`, no D-Bus, and no per-device presets.

Config (`~/.config/kanata/wheel-scroll.kbd`):

```lisp
(defcfg
  process-unmapped-keys yes
  linux-continue-if-no-devs-found yes
  linux-dev-names-exclude (
    "ydotoold virtual device"
    "input-remapper keyboard + mouse"
  )
)

(defsrc
  volu vold
)

(deflayer base
  (mwheel-down 50 960)
  (mwheel-up 50 960)
)
```

User service (`~/.config/systemd/user/kanata-wheel-scroll.service`):

```ini
[Unit]
Description=Kanata volume-knob to scroll-wheel remapper
After=graphical-session.target

[Service]
Type=simple
ExecStart=%h/.local/bin/kanata --nodelay -c %h/.config/kanata/wheel-scroll.kbd
Restart=on-failure
RestartSec=2

[Install]
WantedBy=default.target
```

Validate, enable, and retire the old stack:

```bash
$ ~/.local/bin/kanata --check -c ~/.config/kanata/wheel-scroll.kbd
10:23:18.5615 [INFO] kanata v1.12.0 starting
10:23:18.5615 [INFO] validating config only and exiting
10:23:18.5617 [INFO] process unmapped keys: true
10:23:18.5618 [INFO] config file is valid

$ systemctl --user daemon-reload
$ systemctl --user enable --now kanata-wheel-scroll.service
$ systemctl --user disable --now wheel-scroll.service
```

I also cleared `"autoload": {}` in `~/.config/input-remapper-2/config.json` and removed the Monit `wheel-scroll.conf` check so nothing competes for keyboard grabs.

### Side effect 1: reattaching dictation hotkeys

Kanata creates a new virtual keyboard (`NAME="kanata"`). My push-to-talk daemon ([Voxtype](https://github.com/peteonrails/voxtype), listening on Numpad `Ins` / `KEY_KP0`) and [triggerhappy](https://github.com/wertarbyte/triggerhappy) (`thd`, listening on Right Control) did not auto-open it because my `udevadm` hotplug watcher only matched `input-remapper` forwarded keyboards. Adding `NAME="kanata"` to the watcher and running `systemctl --user try-restart voxtype.service voxtype-right-control.service` on hotplug reattached both:

```bash
$ fuser -v /dev/input/event25
                     USER        PID ACCESS COMMAND
/dev/input/event25:  user       4455 F.... gnome-shell
                     user    3044728 F.... voxtype
                     user    3044730 f.... thd
```

## Addendum: the unintended consequence next morning

The next morning, dictation broke in a weirder way: Voxtype transcribed my speech accurately in its logs, yet the text injected into the terminal came out as random garbled characters.

Voxtype types text via [ydotool](https://github.com/ReimuNotMoe/ydotool), which emits synthetic keystrokes through `/dev/input/event19` (`"ydotoold virtual device"`). Checking Kanata's startup log and open file descriptors showed why the output was scrambled:

```bash
$ journalctl --user -u kanata-wheel-scroll --no-pager | grep ydotoold
Dec 15 12:49:10 workstation kanata[3041072]: 12:49:10.2361 [INFO] registering /dev/input/event19: "ydotoold virtual device"

$ lsof -p $(pgrep -x kanata) | grep event19
kanata  3041072 user   12u      CHR              13,83      0t0     1315 /dev/input/event19
```

Without an exclusion list, Kanata skips its own virtual device (`"kanata"`), not other `uinput` devices. It placed an exclusive `EVIOCGRAB` on `ydotoold virtual device`, routing every rapid synthetic key-press/release burst from `ydotool` through Kanata's `process-unmapped-keys` key-matrix tick loop.

Adding `linux-dev-names-exclude` (shown in the config above) and restarting `kanata-wheel-scroll.service` fixed it immediately:

```bash
$ systemctl --user restart kanata-wheel-scroll.service
$ journalctl --user -u kanata-wheel-scroll -n 20 --no-pager | grep excluded
Dec 16 10:23:19 workstation kanata[3160729]: 10:23:19.1900 [INFO] device [/dev/input/event30:input-remapper keyboard + mouse] is excluded
Dec 16 10:23:19 workstation kanata[3160729]: 10:23:19.1980 [INFO] device [/dev/input/event19:ydotoold virtual device] is excluded
```

`voxtype-hotplug-watch` automatically restarted `voxtype.service` on the new Kanata virtual keyboard, and dictation came back clean on the first try.

## Update (2026-12-17): rootless `udev` hotplug race after resume

The next morning after docking from suspend, the volume knob stopped scrolling again while `kanata-wheel-scroll.service` stayed `active`. Comparing Kanata's journal against `stat` on the keyboard's `event*` nodes showed the exact race to the millisecond:

```bash
$ journalctl --user -u kanata-wheel-scroll.service --since "2026-12-17 07:35:00" --no-pager -n 5
Dec 17 07:35:45 workstation kanata[439399]: 07:35:45.1213 [INFO] watch found file changes, looking for new devices
Dec 17 07:35:45 workstation kanata[439399]: 07:35:45.1213 [INFO] sleeping for a moment to let devices become ready
Dec 17 07:35:45 workstation kanata[439399]: 07:35:45.3214 [INFO] looking for devices in /dev/input
Dec 17 07:35:45 workstation kanata[439399]: 07:35:45.6872 [INFO] watch found file changes, looking for new devices
Dec 17 07:35:45 workstation kanata[439399]: 07:35:45.8873 [INFO] looking for devices in /dev/input

$ stat -c '%n mode=%a owner=%U:%G birth=%w change=%z' /dev/input/event20 /dev/input/event22
/dev/input/event20 mode=660 owner=root:input birth=2026-12-17 07:35:45.120387388 +0530 change=2026-12-17 07:35:46.376407578 +0530
/dev/input/event22 mode=660 owner=root:input birth=2026-12-17 07:35:45.220388995 +0530 change=2026-12-17 07:35:46.287406148 +0530
```

The kernel created `event20` and `event22` as `root:root 0600` at `07:35:45.120`, and `udev` took 1.16 seconds to apply `root:input 0660` (`change=07:35:46.376`). Because rootless Kanata watches `/dev/input` with `IN_CREATE` and sleeps only its default 200 ms (`--wait-device-ms 200`), both scans ran before `udev` finished, hit `EACCES`, and never retried because `chmod`/`chown` emits `IN_ATTRIB`, not `IN_CREATE`. This is tracked upstream as [jtroo/kanata#2255](https://github.com/jtroo/kanata/issues/2255).

The fix needed no external watchdog:

1. Added `--no-wait --wait-device-ms 2500` to `kanata-wheel-scroll.service` so Kanata waits past the 1.16 s `udev` settle window.
2. Upgraded Kanata from `v1.12.0` to `main` (`1.13.0-prerelease-2`), which includes [PR #2267](https://github.com/jtroo/kanata/pull/2267) — moving device rediscovery onto a dedicated `kanata-devscan` thread so the 2.5 s hotplug wait never stalls typing on other keyboards.
3. Added an `Alt`+knob layer (`(multi lalt (layer-while-held alt-knob))`) to `wheel-scroll.kbd` so the bare knob scrolls while `Alt`+knob restores real system volume.

```bash
$ ps -L -p "$(systemctl --user show -p MainPID --value kanata-wheel-scroll.service)" -o pid,tid,comm
    PID     TID COMMAND
1266557 1266557 kanata
1266557 1266559 kanata
1266557 1266560 kanata
1266557 1266589 kanata-devscan
```

## Why not keep input-remapper or use keyd?

- **Why not `input-remapper`:** Even after adding `EVIOCGRAB` verification and an `inotifywait` watcher, keeping three moving parts alive to work around a 15-second autoload cooldown and zombie injectors is accidental complexity.
- **Why not `keyd`:** `keyd` v2.6.0 is a clean C daemon and worked rootless, but its fixed scroll step felt too slow compared to `960` high-res ticks.
- **Why not `interception-tools`:** Writing and maintaining a custom C filter binary buys nothing over a 12-line declarative Kanata config.

## Not checked

- Long-term behavior across kernel upgrades or Bluetooth keyboard sleep/wake cycles beyond USB dock hotplug.
- Whether `kanata`'s `linux-dev-names-include` (allowlisting only physical keyboards) is safer than `linux-dev-names-exclude` if another virtual `uinput` injector is added later.

## Source

- [Porting AutoHotkey to Wayland: The Mechanics of Turning a Volume Knob into a Scroll Wheel]({% post_url 2026-09-18-porting-keyboard-wheel-scroll-to-linux-wayland %})
- [Kanata](https://github.com/jtroo/kanata)
- [keyd](https://github.com/rvaiya/keyd)
- [interception-tools](https://gitlab.com/interception/linux/tools)
- [input-remapper](https://github.com/sezanzeb/input-remapper)
- [xremap](https://github.com/xremap/xremap)
- [ydotool](https://github.com/ReimuNotMoe/ydotool)
- [Voxtype](https://github.com/peteonrails/voxtype)
- [triggerhappy](https://github.com/wertarbyte/triggerhappy)
- [Linux Kernel uinput Documentation](https://docs.kernel.org/input/uinput.html)
- [jtroo/kanata#2255 — Linux hotplug misses a device when udev grants group access after the rediscovery scan](https://github.com/jtroo/kanata/issues/2255)
- [jtroo/kanata#2267 — fix(linux): rediscover devices off the key-reading loop](https://github.com/jtroo/kanata/pull/2267)
