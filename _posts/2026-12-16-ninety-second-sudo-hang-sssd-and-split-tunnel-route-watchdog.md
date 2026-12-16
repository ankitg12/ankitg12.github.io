---
layout: post
title: "Why sudo Hung for 90 Seconds on a Split-Tunnel VPN (and Clickable Desktop Watchdogs)"
date: 2026-12-16 22:30:00 +0530
categories: linux networking productivity
series: "Moving to Linux"
---

Running `sudo` on an [Ubuntu](https://ubuntu.com/) desktop joined to an enterprise directory hung for 90 seconds whenever the split-tunnel VPN dropped its route — long before printing a single prompt.

## The symptom and root cause

When a Linux workstation uses [SSSD](https://sssd.io/) (`sss`) in [nsswitch.conf](https://man7.org/linux/man-pages/man5/nsswitch.conf.5.html) and PAM for domain accounts, [sudo](https://www.sudo.ws/) resolves the calling user's group memberships and sudoers rules before prompting for authentication.

On a split-tunnel VPN, two failure states look identical to the desktop user (`NetworkManager` still shows Wi-Fi connected and public internet works), but break everything behind the tunnel:

1. **Missing VPN route:** the corporate CIDR (for example `10.0.0.0/8`) disappears from the routing table (`ip route get` falls back to the home router instead of the tunnel interface).
2. **Stale SSSD lookup:** because domain controllers sit behind that tunnel, every `sudo` invocation blocks waiting on SSSD's backend timeout (~90 seconds) before falling back to cached credentials.

Checking which interface owns an internal address reproduces the split-tunnel failure directly with [ip-route](https://man7.org/linux/man-pages/man8/ip-route.8.html):

```bash
$ ip -4 route get 10.20.30.40
10.20.30.40 via 192.168.1.1 dev wlan0 src 192.168.1.50 uid 1000
    cache
```

When the tunnel is healthy, the same probe resolves through the tunnel interface instead of `wlan0`.

## Replacing polling with an event-driven route watchdog

Instead of discovering a dropped tunnel the next time `sudo` stalls, a [systemd user service](https://wiki.archlinux.org/title/Systemd/User) can subscribe to kernel routing table changes via [ip-monitor](https://man7.org/linux/man-pages/man8/ip-monitor.8.html) (`ip -o monitor route`) and probe the route only when routes actually change:

```bash
$ ip -o monitor route
Deleted 10.0.0.0/8 dev tun0 scope link
```

Because `ip monitor route` blocks in the kernel via Netlink until a route event arrives, the watchdog consumes zero CPU while idle and reacts within seconds of a tunnel drop or Wi-Fi roam. Debouncing events for a few seconds prevents spurious alerts while routes settle after resume or reconnect.

## Making desktop alerts actually recoverable: `notify-send.sh` + `term-run`

A plain `notify-send` banner is passive: it tells you the route dropped, then disappears — leaving you to open a terminal, remember the recovery command, and run it manually.

Two small pieces turn passive alerts into one-click recovery on [GNOME](https://www.gnome.org/) over [D-Bus](https://www.freedesktop.org/wiki/Software/dbus/):

1. **[notify-send.sh](https://github.com/vlevit/notify-send.sh)** — a drop-in shell implementation of the [Desktop Notifications Specification](https://specifications.freedesktop.org/notification-spec/latest/) that adds two flags missing from standard `notify-send`:
   - `-R <id-file>`: stores the notification ID and replaces the existing banner in place instead of stacking duplicates (and `--close=<id>` clears it automatically as soon as the route recovers).
   - `-o "Label:command"` / `-d "command"`: attaches a click action and default click handler that execute a command when clicked.
2. **A thin terminal launcher (`term-run`)** — because a notification click runs detached from any terminal, interactive recovery commands (like a VPN restart script or a health report) need a visible terminal window. Wrapping [Ghostty](https://ghostty.org/) behind a small launcher gives every watchdog one consistent interface:

```bash
term-run --title "VPN Route Recovery" --hold on-error -- vpn-restart
```

| Flag | Behavior |
|---|---|
| `--hold never` | Close the terminal immediately when the command exits |
| `--hold on-error` | Keep the window open only on non-zero exit so errors stay readable |
| `--hold always` | Keep the window open until Enter, useful for diagnostic reports |

Wired together, the route watchdog sends a replaceable critical alert when the tunnel drops:

```bash
notify-send.sh \
  -R "$XDG_RUNTIME_DIR/route-watch.id" \
  -u critical \
  -a "route-watch" \
  -o "Restart VPN:term-run --title 'VPN Recovery' --hold on-error -- vpn-restart" \
  -d "term-run --title 'VPN Recovery' --hold on-error -- vpn-restart" \
  "Split-tunnel route missing" \
  "Click to restart the VPN in a terminal."
```

When the tunnel comes back up, the next `ip monitor route` event verifies the route and clears the banner:

```bash
notify-send.sh --close="$(cat "$XDG_RUNTIME_DIR/route-watch.id")"
```

The same primitive works cleanly for other user-level alerts — for example, a workstation health check (`--notify`) that opens its colored findings report in Ghostty on click, or a muted-microphone warning that opens GNOME Sound settings on click without ever auto-unmuting the mic.

## Why not the obvious alternatives?

| Alternative | Why it fell short |
|---|---|
| Cron / `systemd` timer polling `ip route` | Either reacts slowly (minute-scale interval) or wakes up continuously when nothing changed. `ip monitor route` is kernel event-driven. |
| Bare `notify-send` | No click-to-run action daemon or clean `-R <file>` replace-and-close workflow in Ubuntu's stock `libnotify-bin` wrapper without keeping a blocking process per alert. |
| Auto-restarting the VPN silently in the background | Re-authenticating a VPN can require interactive MFA/SSO or `sudo`; launching an interactive terminal on click keeps the human in the loop. |
| Launching `ghostty -e <cmd>` directly inside every alert | Every caller ends up re-implementing quoting, `--hold` behavior on failure, and terminal fallback. Putting that in one ~60-line `term-run` wrapper keeps every watchdog a one-liner. |

## Not checked

- Behavior on non-GNOME notification daemons (such as `dunst` or `mako`) for `-d` default click activation alongside `-o` action buttons.
- SSSD `offline_credentials_expiration` / `ldap_network_timeout` tuning on the system-wide `/etc/sssd/sssd.conf` (left untouched to avoid diverging from managed corporate configuration).

## Source

- [sudo](https://www.sudo.ws/)
- [SSSD](https://sssd.io/)
- [nsswitch.conf(5)](https://man7.org/linux/man-pages/man5/nsswitch.conf.5.html)
- [ip-route(8)](https://man7.org/linux/man-pages/man8/ip-route.8.html) and [ip-monitor(8)](https://man7.org/linux/man-pages/man8/ip-monitor.8.html)
- [systemd](https://systemd.io/) and [ArchWiki: systemd/User](https://wiki.archlinux.org/title/Systemd/User)
- [notify-send.sh](https://github.com/vlevit/notify-send.sh) and [Freedesktop Desktop Notifications Specification](https://specifications.freedesktop.org/notification-spec/latest/)
- [Ghostty](https://ghostty.org/)
- [GNOME](https://www.gnome.org/) and [D-Bus](https://www.freedesktop.org/wiki/Software/dbus/)
