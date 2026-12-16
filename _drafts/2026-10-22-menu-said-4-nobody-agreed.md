---
layout: post
title: "Badge Said Four: Two Update Planes and a Dead Primary Key on macOS"
date: 2026-10-22
categories: macos cli
---

The Apple menu showed **App Store… 4 updates**. `softwareupdate -l` returned clean. `mas outdated` listed one app. Same machine, same minute, three different answers. They disagree because macOS has two disjoint update planes, and the CLI I used keys on a primary key Apple already migrated.

## The two planes

macOS does not have one updater. It has two, with different servers, different local state, and different tools:

1. **System plane** — macOS patches, Safari, firmware, config data. Server: Apple SUS. Local state: `/Library/Preferences/com.apple.SoftwareUpdate.plist`. CLI: `softwareupdate -l`. It never looks inside `/Applications` for App Store apps.
2. **Commerce plane** — App Store apps. Server: App Store / lookup API. Local state: per-app MAS receipts (`App.app/Contents/_MASReceipt/receipt`) plus purchase history tied to your Apple ID. GUI: App Store.app Updates page. CLI: [`mas`](https://github.com/mas-cli/mas) (`brew install mas`).

The Apple-menu badge is a union of unrelated signals — Settings badges Apple Account auth, App Store badges commerce count. They render side by side and look like one "updates" number. They are not.

On this box (macOS 27.0.1, 26A434, MacBookAir10,1):

```bash
$ softwareupdate -l
No new software available.
```

That only proves the system plane is current. It says nothing about WhatsApp or iWork.

## What mas actually does

`mas` is an open-source CLI for the commerce plane. Four subcommands matter here:

```bash
mas list      # apps installed from the App Store (reads local MAS receipts)
mas outdated  # version compare: local CFBundleShortVersionString vs store lookup
mas info <id> # store metadata for one Adam ID (name, version, min OS)
mas upgrade   # download + install
```

Output on this box:

```bash
$ mas list
409183694  Keynote  (13.1)              # receipt points here; store says gone
409203825  Numbers  (13.1)
409201541  Pages    (13.1)
6450684725 NWEA Secure Testing Browser (6.0.34)
310633997  WhatsApp (26.15.72)

$ mas outdated
310633997  WhatsApp  (26.15.72 -> 26.41.74)   # only row where the join succeeds

$ mas info 409183694
Error: No apps found in the App Store for ADAM ID 409183694

$ mas search "Keynote" | head -2
361285480  Keynote: Design Presentations  (15.4)   # same app, new ID
```

Installed 13.1 vs store 15.4 on a dead key: `mas outdated` compares `CFBundleShortVersionString` against per-ID lookup, so dead IDs drop rows without error. WhatsApp is the only row where local version matches a live store record.

## Where the other three went: new listing, new bundle ID, new Adam ID

Here the story gets interesting, because Apple did not just bump a version. It re-listed the apps.

**Jan 28, 2026 — Creator Studio ships iWork 15.1 as new Mac listings.** With the Creator Studio subscription launch (announced [Jan 13, 2026](https://www.apple.com/newsroom/2026/01/introducing-apple-creator-studio-an-inspiring-collection-of-creative-apps/)), Apple published new Mac versions of Keynote, Pages, Numbers carrying the iOS bundle identifiers (`com.apple.Keynote`, sans the `iWork` part) instead of the classic Mac ones (`com.apple.iWork.Keynote`). On iOS the update went to the existing listings; on Mac Apple published entirely separate listings — new icons, new display names ("Keynote: Design Presentations"), same `.app` names with "Creator Studio" suffixed on disk so both copies could sit in `/Applications` side by side. Sources: [MacRumors, Jan 28 2026](https://www.macrumors.com/2026/01/28/apple-updates-keynote-numbers-pages/) (Mac 14.5 = tombstone notice; new 15.1 editions; links already on new IDs), [Apple Support, Feb 5 2026](https://support.apple.com/en-us/126151) ("15.1 on Mac are available as new apps rather than as updates"), [Gruber/9to5Mac, Apr 14 2026](https://daringfireball.net/linked/2026/04/14/pages-numbers-keynote-old-versions-mac-app-store).

**Apr 13–26, 2026 — old listings delisted.** Apple removed the pre-Creator-Studio Mac apps from the store (reported [Apr 13](https://www.macworld.com/article/3112986/apple-removes-old-pages-numbers-and-keynote-apps-from-mac-app-store.html); Wayback CDX shows the old-ID URLs returning 301 tombstone renames through March 2026, first 404s Apr 21–26). Lookup API today confirms it in both IN and US storefronts — not region-specific. Original report: [9to5Mac, Apr 13 2026](https://9to5mac.com/2026/04/13/apple-removes-old-pages-keynote-numbers-apps-for-macos/).

```bash
# old Mac listings: dead in every storefront tested
$ for id in 409183694 409203825 409201541; do
    for c in IN US; do
      echo "== $id / $c =="
      curl -sS "https://itunes.apple.com/lookup?id=$id&country=$c"
    done
  done
{"resultCount":0,"results":[]}   # all six return this

# new Mac listings: live, same answer IN and US
$ curl -sS "https://itunes.apple.com/lookup?id=361285480&country=US" \
  | python3 -c "import json,sys; d=json.load(sys.stdin)['results'][0]; \
    print({k:d.get(k) for k in ['trackName','bundleId','version','currentVersionReleaseDate','releaseDate']})"
{'trackName': 'Keynote: Design Presentations', 'bundleId': 'com.apple.Keynote',
 'version': '15.4', 'currentVersionReleaseDate': '2026-09-29T17:01:04Z',
 'releaseDate': '2010-04-01T20:40:42Z'}   # 2010 lineage on a 2026 Mac record
```

Same for Pages (`409203825` → `361309726`) and Numbers (`409201541` → `361304891`): `resultCount: 0` on all three old IDs, full metadata on all three new ones, identical in IN and US. Note the `releaseDate: 2010-04-01` — the store record carries the original iPad-launch lineage even though the Mac listing is new.

Bundle IDs, on disk:

```bash
$ mdls -name kMDItemCFBundleIdentifier /Applications/Keynote.app \
       /Applications/Numbers.app /Applications/Pages.app
com.apple.iWork.Keynote    # classic Mac lineage (this box, pre-reinstall)
com.apple.iWork.Numbers
com.apple.iWork.Pages
# Creator Studio Mac builds use com.apple.Keynote etc. (Gruber, ibid.) —
# reinstalling from the new listings flips the bundle ID on disk.
```

Update All (2026-10-22) confirmed the composition exactly: the Updates page showed Keynote 14.5, Numbers 14.5, Pages 14.5, WhatsApp Messenger — all Today. Note iWork landed on 14.5 (the old line's final tombstone build), not 15.4 — the purchase-history path served the old lineage's last build, not the new Creator Studio listings. My installed copies had been 13.1 under the old `com.apple.iWork.*` bundle IDs with receipts pointing at the dead Adam IDs; WhatsApp moved 26.15.72 → 26.40.77 in the same pass. [INFERENCE, since confirmed] 1 + 3 = the badge's 4. (NWEA Secure Testing Browser is noise: store 6.0 vs installed 6.0.34, not an update.)

Fix for scripting: never pin the old `40918xxxx` IDs. The live IDs are `361285480` / `361309726` / `361304891`; reinstalling from the store re-links the receipt to the new bundle ID and Adam ID.

## What the Updates page itself reveals

The screenshot of the finished Updates page is evidence in its own right, three details worth naming:

1. **iWork release notes are identical boilerplate.** Keynote, Numbers, Pages 14.5 all read "This update contains bug fixes and performance improvements." — word for word. That is the tombstone line: a final keep-alive build with no feature content, pushed so the old lineage ends on a signed, installable note. Compare the WhatsApp entry, which carries a real changelog line.
2. **Display names didn't migrate.** The page shows "Keynote 14.5", not "Keynote: Design Presentations". The Creator Studio rebrand (new display names, new listings) lives only on the new Adam IDs; the old lineage kept its classic names to the end. A script matching on display name would never notice the fork — another reason Adam ID is the only reliable key.
3. **"Updated Recently", not "Available".** By the time of the screenshot all four rows read Today + Open. The badge had already cleared. The page is a receipt log here, not a pending queue — which is exactly why the badge (a pending-count signal) and this page (a history view) can disagree in the same minute.

## mas upgrade failed: Code=4 is an auth wall, not a download error

```bash
$ mas upgrade 310633997
Error: Failed to update app for ADAM ID 310633997
Error Domain=ISErrorDomain Code=4 "Unknown Error."
```

`mas list` / `outdated` / `info` are anonymous lookups — they work signed out. `upgrade` writes through commerce and needs a valid store session. On this box the session was stale (the System Settings badge the same morning was the same root cause: Apple Account re-login).

Relevant change: mas v7 removed `signin` (only `signout` remains in `mas --help`). There is no CLI path back to authenticated — sign in inside App Store.app, hit Update All, then retry the CLI. GUI auth is the only auth.


## Why mas still says WhatsApp is outdated: phased release vs lookup

After Update All, `mas outdated` still reports `26.40.77 -> 26.41.74` while the Updates page shows Today + Open and the badge is gone. Both true:

```bash
$ mas outdated
310633997  WhatsApp  (26.40.77 -> 26.41.74)

$ grep -A1 CFBundleShortVersionString /Applications/WhatsApp.app/Contents/Info.plist
<key>CFBundleShortVersionString</key>
<string>26.40.77</string>

# receipt agrees (26.40.77 = hex 32362E34302E3737 in the ASN.1 payload)
$ openssl asn1parse -inform DER \
    -in /Applications/WhatsApp.app/Contents/_MASReceipt/receipt \
  | grep -o "32362E34302E3737" | sort | uniq -c
      1 32362E34302E3737

# store serves the newer build (released Oct 19 — three days prior, not rollout lag)
$ curl -sS "https://itunes.apple.com/lookup?id=310633997&country=IN" \
  | python3 -c "import json,sys; d=json.load(sys.stdin)['results'][0]; \
    print(d.get('version'), d.get('currentVersionReleaseDate'))"
26.41.74 2026-10-19T12:59:43Z
```

The appstoreagent log gives the mechanism:

```bash
$ log show --last 3h \
    --predicate 'process == "appstoreagent" AND eventMessage CONTAINS "310633997"' \
  | grep -E "SoftwareMap.*WhatsApp|Importing AppStore|storeExternalVersionID" | head -6
# pre-update:  (net.whatsapp.WhatsApp, 26.15.72, 310633997:884467323)
# import:      [UPDDFD1A2F1/...] Importing AppStore Interactive Update ... evid:892310999
# post-update: storeExternalVersionID = 884467323 ... update available = YES
```

So `884467323` = 26.15.72, `892310999` = 26.40.77, and 26.41.74 carries a third external version ID the daemon was never offered. Same ASDApp lines carry `storeCohort = 10|date=...&sf=143467...`: the commerce backend serves per-cohort builds (phased release), while the lookup API returns the global latest.

So `mas outdated` (local version vs global lookup) sees an update the commerce backend (per-cohort) will not serve yet. The Updates page reads the commerce state — nothing pending, badge clear. `mas` reads the lookup state — one row pending. Neither is wrong; they query different Apple servers with different rollout horizons. Expect `mas outdated` to clear when the cohort flips, with no action needed.
## Diagnostic order

When the badge and the CLIs disagree, check each plane at its own layer, in this order:

```bash
sw_vers                                   # which train am I on
softwareupdate -l                         # system plane only
mas list && mas outdated                  # commerce plane, by receipt ID
mas info <id>                             # does the ID still resolve?
mas search "<name>"                       # same app under a new ID?
open macappstore://showUpdatesPage        # ground truth for the badge
```

Badge counts are the OR of several subsystems. `softwareupdate`, `mas`, and the Updates page each read one of them. Start from the receipt and the ID, not the number in the menu.

## Source

- [mas-cli/mas](https://github.com/mas-cli/mas) — Mac App Store CLI (7.0.0 via Homebrew here)
- Observed on macOS 27.0.1 (26A434), MacBookAir10,1
- iWork IDs observed: dead `409183694`/`409203825`/`409201541`, live `361285480`/`361309726`/`361304891`
