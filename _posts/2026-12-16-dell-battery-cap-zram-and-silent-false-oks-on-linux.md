---
layout: post
title: "Dell Battery Caps, zram Without /etc Writes, and Stopping False-OK Health Checks on Linux"
date: 2026-12-16 23:05:00 +0530
categories: linux hardware productivity
series: "Moving to Linux"
---

Docked Linux laptops quietly accumulate three paper cuts: a battery parked at 100% all day, disk swap firing when compressed RAM would absorb bursts, and health-check scripts that report green even when a kernel interface returned `EIO`. Fixing all three on an Ubuntu workstation running Linux 6.17 surfaced a subtle firmware trap worth writing down.

## 1. When `BAT0/charge_control_end_threshold` returns `EIO`

On many Dell laptops, the standard [Linux power_supply sysfs ABI](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-class-power) exposes three battery charge attributes under `/sys/class/power_supply/BAT0/`:

```bash
$ cat /sys/class/power_supply/BAT0/charge_types
Trickle Fast Standard [Adaptive] Custom
```

Switching `charge_types` to `Custom` succeeds immediately. Yet on newer Dell Pro hardware (Linux 6.17), reading or writing the adjacent threshold files fails with `Input/output error`:

```bash
$ cat /sys/class/power_supply/BAT0/charge_control_end_threshold
cat: /sys/class/power_supply/BAT0/charge_control_end_threshold: Input/output error
```

If a workstation doctor checks only `charge_types == Custom` when `charge_control_end_threshold` is unreadable, it prints `[OK]` — even though the BIOS default under `Custom` is still **50% start / 90% stop**, not 80%.

The working interface on modern Dell firmware is [dell-wmi-sysman](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-class-firmware-attributes) under `/sys/class/firmware-attributes/dell-wmi-sysman/attributes/`:

- `PrimaryBattChargeCfg/current_value` (`Adaptive`, `Standard`, `Express`, `PrimAcUse`, `Custom`)
- `CustomChargeStart/current_value` (range `50–95`, default `50`)
- `CustomChargeStop/current_value` (range `55–100`, default `90`)

Before writing, verify that BIOS Admin password authentication is not locking writes:

```bash
$ cat /sys/class/firmware-attributes/dell-wmi-sysman/authentication/Admin/is_enabled
0
```

Writing `Custom`, `75`, and `80` to those three `current_value` attributes updates BIOS NVRAM directly — persisting across reboots with no extra userspace daemon or reboot into firmware setup:

```text
BEFORE: PrimaryBattChargeCfg=Custom CustomChargeStart=50 CustomChargeStop=90
AFTER:  PrimaryBattChargeCfg=Custom CustomChargeStart=75 CustomChargeStop=80
```

Because those `current_value` files are `0600 root:root`, any unprivileged health check should **never** infer `[OK]` from `charge_types = [Custom]` alone when `dell-wmi-sysman` is present: either read `CustomChargeStop` directly (when permitted), require an explicit verified cap in user config, or warn that the firmware threshold is unverified.

## 2. Enabling `zram` without writing `/etc/systemd/zram-generator.conf`

On locked-down corporate Ubuntu installations, `sudoers` often permits `apt-get install` and `systemctl`, while blocking arbitrary writes under `/etc/`. That rules out manual `/etc/systemd/zram-generator.conf` edits for [systemd-zram-generator](https://github.com/systemd/zram-generator).

Ubuntu's packaged [`zram-config`](https://packages.ubuntu.com/noble/zram-config) sidesteps `/etc/` configuration entirely: installing it enables `zram-config.service`, and starting the service brings up a priority-5 compressed RAM swap device immediately:

```bash
$ sudo apt-get install -y zram-config
$ sudo systemctl start zram-config.service
$ swapon --show
NAME       TYPE       SIZE   USED PRIO
/swap.img  file         8G 819.8M   -2
/dev/zram0 partition 15.3G     0B    5
```

Because priority `5` outranks `/swap.img` (`-2`), transient memory spikes compress in RAM first instead of churning NVMe swap.

## 3. Sharing one config between desktop checks and Goss

Once a workstation health script grows beyond a single machine, hardcoding thresholds in Python turns noisy fast: corporate management agents leave benign failed system units, a 1 TiB SSD does not need aggressive 5 GiB cache warnings, and headless Linux servers do not have batteries or GNOME suspend timers.

Moving host policy into a small `config.toml` (`[profile]`, `[systemd].ignore_units`, `[storage]`, `[power].verified_battery_cap_pct`) solved two things at once:

1. **Zero false positives without muting real regressions:** ignored units still print transparently (`0 failed units (4 ignored)`), while any *new* failed unit trips immediately.
2. **One policy, two runners:** workstation-specific checks (`gsettings`, battery sysfs, clickable desktop notifications via `notify-send.sh`) stay in the local tool, while exporting the same thresholds as [Goss](https://github.com/goss-org/goss) YAML lets headless Linux boxes validate the same invariants remotely over SSH:

```bash
machine-doctor --export-goss | ssh <host> goss -g - validate
```

## Takeaways

- Treat `EIO` from `/sys/class/power_supply/BAT0/charge_control_*_threshold` on Dell laptops as a cue to inspect `/sys/class/firmware-attributes/dell-wmi-sysman/attributes/` — never assume `charge_types = [Custom]` means 80%.
- When `sudoers` permits `apt-get` and `systemctl` but not `/etc/` edits, `zram-config` activates compressed RAM swap cleanly out of the box.
- Never let a health check downgrade an unreadable firmware attribute into `[OK]`; force either live verification or an explicit recorded contract.
