---
layout: post
title: "Antigravity CLI on Chromebook Crostini: PipeWire 0.3.65, Sommelier Clipboards, and /record"
date: 2026-12-14 09:40:00 +0530
categories: chromebook linux tools
series: "Chromebook"
---

Running [Antigravity CLI (`agy`)](https://antigravity.google/) v1.5.30 inside [Debian 12 (bookworm)](https://wiki.debian.org/DebianBookworm) on Chromebook Crostini hit three platform papercuts back to back: `/voice` dropped after about four seconds, pasting a ChromeOS screenshot failed with a timeout, and triggering `/record` required pressing `Search + Overview` because ChromeOS reserves the top row for media keys. All three are small Crostini boundary mismatches and each has a clean local fix.

Environment verified on:

```bash
$ grep PRETTY_NAME /etc/os-release
PRETTY_NAME="Debian GNU/Linux 12 (bookworm)"

$ uname -r
6.6.147-09723-g76038b445ba2

$ agy --version
1.5.30

$ /usr/bin/pw-record --version
pw-record
Compiled with libpipewire 0.3.65
Linked with libpipewire 0.3.65
```

## 1. PipeWire 0.3.65 rejects `--raw` and kills `/voice`

Running `/voice` in `agy` started recording and then dropped roughly four seconds later. Checking the audio subprocess error showed why:

```text
pw-record: unrecognized option '--raw'
```

`agy` invokes `pw-record` (and `pw-play`) with `--raw` to stream raw PCM over stdio. Newer [PipeWire](https://pipewire.org/) releases support `--raw` in [`pw-cat` / `pw-record` / `pw-play`](https://docs.pipewire.org/page_man_pw-cat_1.html), but Debian 12 ships PipeWire `0.3.65`, where writing to `-` already streams raw PCM and `--raw` is rejected as an unknown flag.

Putting a 17-line wrapper ahead of `/usr/bin` in `~/.local/bin/pw-record` (and the identical wrapper for `~/.local/bin/pw-play`, swapping `/usr/bin/pw-play`) fixes it and auto-deactivates if PipeWire is ever upgraded:

```bash
#!/usr/bin/env bash
# Shim for older PipeWire (e.g. 0.3.65 on Debian 12 / Crostini) that lacks
# --raw on pw-record (where '-' already streams raw PCM).
# Passes all args unchanged when /usr/bin/pw-record supports --raw.

real=/usr/bin/pw-record
if "$real" --help 2>&1 | grep -q -- '--raw'; then
  exec "$real" "$@"
fi

args=()
for arg in "$@"; do
  if [[ "$arg" != "--raw" ]]; then
    args+=("$arg")
  fi
done
exec "$real" "${args[@]}"
```

Make both executable and confirm `~/.local/bin` wins on `PATH`:

```bash
$ chmod +x ~/.local/bin/pw-record ~/.local/bin/pw-play
$ which pw-record pw-play
~/.local/bin/pw-record
~/.local/bin/pw-play
```

After adding the shims, `agy mic-serve` streamed 16 kHz s16 mono PCM continuously and `/voice` / `/record` stopped dropping.

## 2. Sommelier withholds Wayland clipboard offers from unfocused clients

Pasting a ChromeOS screenshot into `agy` inside ChromeOS Terminal failed every time. Inspecting `agy`'s logs showed a two-stage failure separated by 0.3 ms:

```text
Wayland failed: signal: killed
X11 fallback failed: context deadline exceeded
```

The culprit is the same proxy compositor from an earlier post on [Sommelier and Crostini blurry text]({% post_url 2026-11-03-sommelier-crostini-blurry-text %}). [Sommelier](https://chromium.googlesource.com/chromiumos/platform2/+/main/vm_tools/sommelier/README.md) bridges guest Wayland/X11 clients to the ChromeOS host over [crosvm's virtio-wayland device](https://crosvm.dev/book/devices/wayland.html). For clipboard security, Wayland only delivers clipboard offers to a focused Wayland surface. Inside ChromeOS Terminal (`vsh`/`hterm`), there is no focused Linux Wayland window:

1. `agy` runs [`wl-paste`](https://github.com/bugaevc/wl-clipboard) first. Because Sommelier withholds the offer, `/usr/bin/wl-paste` hangs until `agy`'s shared clipboard timeout kills it (`signal: killed`).
2. `agy` then falls back to [`xclip`](https://github.com/astrand/xclip), which immediately dies with `context deadline exceeded` — and even with a fresh timeout, X11 selection reads fail with `Error: target TARGETS not available` without a focused Linux X11 surface.

Meanwhile, ChromeOS already writes every screenshot directly into the shared folder `/mnt/chromeos/MyFiles/Downloads/Screenshot*.png`.

A `~/.local/bin/wl-paste` shim fixes the timeout starvation and bridges ChromeOS screenshots cleanly:

```bash
#!/usr/bin/env bash
set -euo pipefail

REAL=/usr/bin/wl-paste
TIMEOUT_SEC="${CROSTINI_WL_PASTE_TIMEOUT:-0.4}"
MAX_AGE="${CROSTINI_CLIP_MAX_AGE:-120}"
SHOT_DIR="/mnt/chromeos/MyFiles/Downloads"

# 1. Try real wl-paste quickly so native Linux GUI clipboards still work.
tmp_out=$(mktemp)
trap 'rm -f "$tmp_out"' EXIT
if timeout "$TIMEOUT_SEC" "$REAL" "$@" >"$tmp_out" 2>/dev/null; then
  cat "$tmp_out"
  exit 0
fi

# 2. Only fall back to recent ChromeOS screenshots for image/list-types probes.
mode=""
want_type=""
prev=""
for arg in "$@"; do
  case "$arg" in
    --list-types|-l) mode="list" ;;
    --type=*) want_type="${arg#--type=}"; mode="read" ;;
    --type|-t) prev="type" ;;
    *)
      if [[ "$prev" == "type" ]]; then
        want_type="$arg"
        mode="read"
        prev=""
      fi
      ;;
  esac
done

[[ -n "$mode" && -d "$SHOT_DIR" ]] || exit 1
if [[ "$mode" == "read" && "$want_type" != "image/png" ]]; then
  exit 1
fi

latest=$(python3 - "$SHOT_DIR" "$MAX_AGE" <<'PY'
import glob, os, sys, time
d, max_age = sys.argv[1], float(sys.argv[2])
now = time.time()
cands = []
for p in glob.glob(os.path.join(d, "Screenshot*.png")):
    try:
        m = os.path.getmtime(p)
        if now - m <= max_age:
            cands.append((m, p))
    except OSError:
        pass
if cands:
    cands.sort(reverse=True)
    print(cands[0][1])
PY
)

[[ -n "$latest" ]] || exit 1

if [[ "$mode" == "list" ]]; then
  printf 'image/png\n'
  exit 0
fi

exec cat "$latest"
```

Verify both the MIME probe and the PNG byte stream after taking a ChromeOS screenshot:

```bash
$ chmod +x ~/.local/bin/wl-paste
$ wl-paste --list-types
image/png

$ wl-paste --type image/png | file -
/dev/stdin: PNG image data, ...
```

Key design details:

- Native Linux GUI clipboards still succeed inside `0.4s` (`CROSTINI_WL_PASTE_TIMEOUT`).
- If `Downloads` has no screenshot taken in the last 120 seconds (`CROSTINI_CLIP_MAX_AGE`), the shim exits non-zero quickly instead of hanging or pasting an hour-old screenshot.
- Text pastes (`--type text/plain`) never get hijacked by a screenshot.

## 3. One-chord `/record` without sacrificing ChromeOS media keys

`agy` binds `voice.start_dictation` to `f5` by default. On a Chromebook, the 5th top-row key is Overview unless you enable *Treat top-row keys as function keys* in ChromeOS Settings — which breaks one-tap volume and brightness controls.

| Candidate | Problem on ChromeOS / `hterm` / `agy` |
|---|---|
| `f5` only | Needs `Search + Overview` unless top-row media keys are disabled |
| `alt+m` | Collides with `agy`'s `prompt.submit_alternate` |
| `alt+v` | Collides with paste bindings |
| `ctrl+/` | Terminals translate it to `ctrl+_` (undo) |
| `ctrl+space` | Intercepted by ChromeOS to switch keyboard layouts |
| `alt+;` | Conflict-free across ChromeOS, `hterm`, and `agy`; sits on the right-hand home row |

Adding `~/.gemini/antigravity-cli/keybindings.json` keeps `f5` working alongside `alt+;`:

```json
{
  "voice.start_dictation": ["alt+;", "f5"]
}
```

One tap of `alt+;` starts dictation; a second tap (or `Enter`) inserts the transcript.

## Why not backport PipeWire or switch terminals

- **Why not install a newer PipeWire from backports/testing?** Crostini's `cros-pipe-config` wires `PCM Source` and `PCM Sink` to the ChromeOS host audio bridge. Replacing Debian 12's PipeWire stack risks breaking host audio routing, whereas the 17-line `pw-record` / `pw-play` wrappers touch zero system packages and pass everything straight through once `/usr/bin/pw-record --help` advertises `--raw`.
- **Why not run `agy` inside a native Linux Wayland terminal for clipboard focus?** A Linux GUI terminal only gets Wayland clipboard focus when it is the active Wayland window; the `0.4s` `wl-paste` shim keeps ChromeOS Terminal working for screenshot pastes while still delegating to real `wl-paste` first whenever a Linux GUI clipboard is active.

## Not checked

- Debian 13 (trixie) Crostini containers, where PipeWire natively supports `--raw` and the `pw-record` / `pw-play` shims should become transparent pass-throughs.
- Copying non-screenshot images from ChromeOS apps (like a browser right-click *Copy image*) that are not saved under `/mnt/chromeos/MyFiles/Downloads/Screenshot*.png`.

## Source

- Prior post: [My Terminal Went Hazy: Sommelier's Two Density Channels and Blurry Text in Crostini]({% post_url 2026-11-03-sommelier-crostini-blurry-text %})
- [Sommelier README (`chromiumos/platform2`)](https://chromium.googlesource.com/chromiumos/platform2/+/main/vm_tools/sommelier/README.md)
- [crosvm Wayland device documentation](https://crosvm.dev/book/devices/wayland.html)
- [PipeWire](https://pipewire.org/) and [`pw-cat` / `pw-record` / `pw-play` manual](https://docs.pipewire.org/page_man_pw-cat_1.html)
- [`wl-clipboard`](https://github.com/bugaevc/wl-clipboard) and [`xclip`](https://github.com/astrand/xclip)
- [Debian 12 (bookworm)](https://wiki.debian.org/DebianBookworm)
- [Antigravity CLI (`agy`)](https://antigravity.google/)
