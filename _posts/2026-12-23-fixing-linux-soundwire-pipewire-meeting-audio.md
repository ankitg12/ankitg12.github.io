---
layout: post
title: "Fixing Linux SoundWire & PipeWire Audio Failures on a Docked Laptop"
date: 2026-12-23
categories: linux audio pipewire productivity
series: "Moving to Linux"
---

My laptop speakers went silent right before a 3:00 PM meeting on Ubuntu 24.04, even though GNOME Sound settings showed the audio stack running and nothing looked crashed. Rebooting did not make the problem stay away either—over the course of a month, the same "no sound" symptom turned out to be **three distinct root causes** stacked on top of each other across [ALSA](https://www.alsa-project.org/), [SoundWire](https://www.kernel.org/doc/html/latest/driver-api/soundwire/index.html), [PipeWire](https://pipewire.org/), [WirePlumber](https://pipewire.pages.freedesktop.org/wireplumber/), and [GDM](https://wiki.gnome.org/Projects/GDM).

Once I separated the three failure modes, every fix turned out to be small, declarative, and rootless.

## Failure 1: A USB-C dock with no jack-sense hijacks output

A docked laptop exposes more ALSA cards than you actually use:

- The laptop's internal AMD SoundWire card (`alsa_card.pci-0000_c5_00.5-platform-amd_sdw`)
- The laptop GPU's HDMI/DisplayPort audio controller (`alsa_card.pci-0000_c5_00.1`)
- The USB-C dock's built-in 3.5 mm USB audio codec (`alsa_card.usb-Generic_USB_Audio_201604140001-00`)

The dock's USB audio jack reports `availability: unknown` even when nothing is plugged in. Earlier I tried lowering `priority.session` on `alsa_output.usb.*` in WirePlumber. That failed whenever the SoundWire speaker momentarily dropped: WirePlumber fell back to the dock's empty jack and persisted that choice into `~/.local/state/wireplumber/default-nodes`, which overrides `priority.session` on future boots.

The clean fix in WirePlumber 0.4 (`~/.config/wireplumber/main.lua.d/51-laptop-speaker-default.lua`) is disabling the two unwanted cards natively with `["device.disabled"] = true`, while keeping session priorities for arbitrary other USB docks and leaving real USB or Bluetooth headsets selectable:

```lua
-- Disable internal GPU HDMI/DP audio (covers every HDMI/DP monitor across desks)
-- and the USB-C dock's phantom 3.5 mm audio codec.
table.insert(alsa_monitor.rules, {
  matches = {
    { { "device.name", "equals", "alsa_card.usb-Generic_USB_Audio_201604140001-00" } },
    { { "device.name", "equals", "alsa_card.pci-0000_c5_00.1" } },
  },
  apply_properties = {
    ["device.disabled"] = true,
  },
})

-- Keep internal laptop speakers above arbitrary other USB docks/monitors.
table.insert(alsa_monitor.rules, {
  matches = {
    { { "node.name", "matches", "alsa_output.pci-0000_c5_00.5-platform-amd_sdw.*Speaker.*" } },
  },
  apply_properties = {
    ["priority.session"] = 2500,
    ["priority.driver"] = 2500,
  },
})

table.insert(alsa_monitor.rules, {
  matches = {
    { { "node.name", "matches", "alsa_output.usb.*" } },
  },
  apply_properties = {
    ["priority.session"] = 300,
  },
})
```

Because `alsa_card.pci-0000_c5_00.1` is the laptop's own GPU HDMI/DP audio controller (`lspci -s c5:00.1`), disabling it blocks *all* HDMI and DisplayPort monitors at home, in the office, or in conference rooms without per-monitor rules. After restarting WirePlumber:

```bash
$ pactl list short cards
355	alsa_card.pci-0000_c5_00.5-platform-amd_sdw	alsa

$ pactl list short sinks
364	alsa_output.pci-0000_c5_00.5-platform-amd_sdw.HiFi__Speaker__sink	PipeWire	s16le 2ch 48000Hz	RUNNING
365	alsa_output.pci-0000_c5_00.5-platform-amd_sdw.HiFi__Headphones__sink	PipeWire	s16le 2ch 48000Hz	SUSPENDED
```

## Failure 2: GDM vs. `loginctl enable-linger` races for `/dev/snd/*` at boot

If you enable `loginctl enable-linger` so tmux sessions and background services survive logout, your user `pipewire` and `wireplumber` start at boot in the **exact same second** as the `gdm` greeter user. GDM holds `/dev/snd/*` open until roughly 25 seconds after graphical login, so the user's WirePlumber hits `Device or resource busy` when probing SoundWire and comes up with no `HiFi` profile (known upstream as [Debian Bug #1153029](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1153029)).

If you have root access on the laptop, masking GDM's PipeWire/WirePlumber user units under `/var/lib/gdm3/.config/systemd/user/` removes the race completely. On a managed workstation where `sudoers` forbids editing `/var/lib/gdm3/`, a tiny user-level recovery service (`After=graphical-session.target`) checks whether the SoundWire `HiFi` profile is missing while `alsaucm -c hw:amdsoundwire list _verbs` exposes `HiFi`, and runs one `systemctl --user restart wireplumber.service` once GDM releases the device.

## Failure 3: Post-suspend `rt722-sdca` drops the `Speaker` sink while `HiFi` stays active

Even after solving dock hijacking and the boot race, waking from `s2idle` suspend produced a sneakier failure:

```text
kernel: rt722-sdca sdw:0:0:025d:0722:01: rt722_sdca_interrupt_callback the pending delayed_work was cancelled
```

On resume, `pactl list cards` still reported `Active Profile: HiFi`, yet `HiFi__Speaker__sink` had disappeared from `pactl list short sinks`, leaving only the unavailable `Headphones` sink. Because WirePlumber believed `HiFi` was already active, nothing re-probed it.

The surgical recovery takes under a second without restarting WirePlumber (and therefore without breaking Chromium or Electron microphone streams):

```bash
pactl set-card-profile alsa_card.pci-0000_c5_00.5-platform-amd_sdw off \
  && sleep 0.5 \
  && pactl set-card-profile alsa_card.pci-0000_c5_00.5-platform-amd_sdw HiFi
```

## Automating wake recovery without root: a reusable user `resume.target`

Systemd intentionally does not expose `sleep.target` or `suspend.target` to `systemd --user` instances, and managed laptops often restrict `/lib/systemd/system-sleep/`. However, [systemd-logind](https://www.freedesktop.org/software/systemd/man/latest/org.freedesktop.login1.html) broadcasts `PrepareForSleep(false)` on the system D-Bus to every logged-in user on wake.

Instead of embedding a D-Bus loop inside an audio script, I split out a reusable two-unit primitive under `~/.config/systemd/user/`:

```ini
# ~/.config/systemd/user/resume.target
[Unit]
Description=User session resumed from suspend
```

```ini
# ~/.config/systemd/user/logind-resume-bridge.service
[Unit]
Description=Bridge systemd-logind PrepareForSleep(false) to user resume.target
After=graphical-session.target
PartOf=graphical-session.target

[Service]
Type=simple
ExecStart=/bin/sh -c 'gdbus monitor --system --dest org.freedesktop.login1 --object-path /org/freedesktop/login1 | while IFS= read -r line; do case "$line" in *"PrepareForSleep (false,)"*) systemctl --user --no-block restart resume.target ;; esac; done'
Restart=on-failure
RestartSec=5

[Install]
WantedBy=graphical-session.target
```

Calling `restart resume.target` (rather than `start`) ensures every `Type=oneshot` unit with `WantedBy=resume.target` runs on **every** wake, not just the first one. Now the SoundWire wake recovery is a pure declarative unit:

```ini
# ~/.config/systemd/user/soundwire-resume-recover.service
[Unit]
Description=Recover SoundWire Speaker sink after suspend/resume
After=resume.target pipewire-pulse.service wireplumber.service

[Service]
Type=oneshot
ExecStartPre=/bin/sleep 3
ExecStart=/home/user/tools/scripts/soundwire-profile-recover

[Install]
WantedBy=resume.target
```

Testing it live is just `systemctl --user restart resume.target` twice and verifying `ExecMainStartTimestamp` advances on both runs.

## Catching silent regressions with Monit and clickable notifications

Finally, I added a 50 ms silent `--preflight` mode to my existing `speaker-check` script (which normally runs an acoustic 1 kHz loopback test to catch below-driver amp lockups). It verifies that the laptop `Speaker` sink and `Mic` source exist, the default sink is not `auto_null` (`Dummy Output`), and checks mute/volume levels—firing a clickable [notify-send.sh](https://github.com/vlevit/notify-send.sh) desktop alert with **Sound settings** and **Recover SoundWire** actions (warn-only; it never auto-unmutes the microphone).

Wiring the hardware-only check into my existing rootless [Monit](https://mmonit.com/monit/) daemon took three lines in `~/.config/monit/conf.d/audio-health.conf`:

```text
check program audio-health with path "/home/user/tools/speaker-check --preflight --hardware-only --notify"
  every 6 cycles
  if status != 0 then alert
```

Because `--hardware-only` ignores intentional speaker/mic muting, it stays completely silent during normal work and alerts within 60 seconds if audio hardware or routing ever silently drops.

## Takeaways

- **Disable phantom audio cards instead of fighting session priorities.** WirePlumber's persistent `default-nodes` state overrides `priority.session` on the first transient drop.
- **Separate boot races from suspend bugs.** GDM + `Linger=yes` fails at `/dev/snd/*` open (`EBUSY`); `rt722-sdca` fails after `s2idle` with `HiFi` still marked active but `Speaker` gone.
- **Build one user `resume.target` bridge instead of per-tool wake daemons.** Using `gdbus monitor` + `systemctl --user --no-block restart resume.target` keeps every post-resume fix a tiny declarative `WantedBy=resume.target` oneshot unit, with zero `sudo` required.
