---
layout: post
title: "100ms Pings to My Own Router: Three Fixes and One Red Herring on MediaTek MT7925 Wi-Fi"
date: 2026-11-29
categories: linux debugging networking
series: "Moving to Linux"
---

My laptop dropped 10% of pings to its own home router, with round-trip times jumping to 100 ms on the first burst after joining the network. This happened on [Ubuntu 24.04.5 LTS](https://releases.ubuntu.com/24.04/) running [Linux](https://www.kernel.org/) `6.17.0-1033-oem` with a MediaTek MT7925 Wi-Fi 7 card (`14c3:7925`, [mt76](https://github.com/openwrt/mt76) `mt7925e` driver).

Checking the link with [iw](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html) turned up four suspicious symptoms at once: `txpower 3.00 dBm`, Wi-Fi power save enabled, a `-72` to `-76 dBm` 5 GHz link with nearly 50% TX retries, and PCIe Active State Power Management enabled on `mt7925e`. One of those four was a red herring. The other three were real, and each produced a measurable change.

## Baseline measurements

Check hardware, power-save state, and active link:

```bash
lspci -nnk | grep -A3 -iE 'network|wifi|wireless'
iw dev wlp195s0 get power_save
iw dev wlp195s0 link
```

```text
c3:00.0 Network controller [0280]: MEDIATEK Corp. Device [14c3:7925]
	Kernel driver in use: mt7925e
Power save: on
Connected to <bssid-5g> (on wlp195s0)
	SSID: <home-ssid>
	freq: 5240.0
	signal: -68 dBm
	rx bitrate: 13.0 MBit/s VHT-MCS 0 VHT-NSS 2
	tx bitrate: 40.5 MBit/s VHT-MCS 2 40MHz VHT-NSS 1
```

Ping the home router (`192.168.29.1`):

```bash
ping -c 10 -i 0.2 192.168.29.1
```

```text
64 bytes from 192.168.29.1: icmp_seq=1 ttl=64 time=39.1 ms
64 bytes from 192.168.29.1: icmp_seq=2 ttl=64 time=100 ms
64 bytes from 192.168.29.1: icmp_seq=3 ttl=64 time=86.4 ms
64 bytes from 192.168.29.1: icmp_seq=5 ttl=64 time=17.4 ms
64 bytes from 192.168.29.1: icmp_seq=6 ttl=64 time=6.65 ms
...
64 bytes from 192.168.29.1: icmp_seq=10 ttl=64 time=2.21 ms

10 packets transmitted, 9 received, 10% packet loss, time 1813ms
rtt min/avg/max/mdev = 2.209/29.640/100.260/35.877 ms
```

Once packets kept the radio awake, latency settled to `2.2–7.1 ms`, which is the classic Wi-Fi power-save wake-up signature. Station counters still showed heavy churn on 5 GHz:

```bash
iw dev wlp195s0 station dump | grep -E 'tx packets|tx retries|tx failed|rx drop|signal|avg ack'
```

```text
	tx packets:	4227
	tx retries:	1892
	tx failed:	0
	rx drop misc:	69
	signal:  	-76 [-82, -77] dBm
	signal avg:	-76 [-81, -77] dBm
	avg ack signal:	-81 dBm
```

Single HTTPS fetch timing with [curl](https://curl.se/):

```bash
curl -s -o /dev/null \
  -w 'code=%{http_code} dns=%{time_namelookup}s conn=%{time_connect}s tls=%{time_appconnect}s total=%{time_total}s speed=%{speed_download}B/s\n' \
  -m 10 https://github.com
```

```text
code=200 dns=0.038516s conn=0.038809s tls=0.203093s total=1.000521s speed=537089B/s
```

## The red herring: `txpower 3.00 dBm`

`iw dev` reported `3.00 dBm` on the interface:

```bash
iw dev
```

```text
	Interface wlp195s0
		type managed
		channel 48 (5240 MHz), width: 80 MHz, center1: 5210 MHz
		txpower 3.00 dBm
```

Taken literally, 3 dBm (2 mW) vs. 20 dBm (100 mW) would explain everything. Checking the regulatory domain and kernel log contradicted that reading:

```bash
iw reg get
journalctl -k --since "24 hours ago" --no-pager | grep -iE 'Limiting TX power'
```

```text
country IN: DFS-JP
	(5150 - 5250 @ 80), (N/A, 30), (N/A), AUTO-BW
...
kernel: wlp195s0: Limiting TX power to 30 (30 - 0) dBm as advertised by <bssid-5g>
```

Upstream `mt76` issues ([openwrt/mt76#783](https://github.com/openwrt/mt76/issues/783) and [openwrt/mt76#1076](https://github.com/openwrt/mt76/issues/1076)) document that `mt7921`/`mt7925` report `txpower 3.00 dBm` as an inaccurate driver-reported value even when transmitting at normal power. Rather than chasing `iw set txpower`, I moved on to the three factors with direct evidence in the logs.

## Fix 1: disable Wi-Fi power save

Inspect the Ubuntu [NetworkManager](https://networkmanager.dev/) default and the connection profile with [nmcli](https://networkmanager.dev/docs/api/latest/nmcli.html):

```bash
cat /etc/NetworkManager/conf.d/default-wifi-powersave-on.conf
nmcli -f 802-11-wireless.powersave connection show "<home-ssid>"
```

```text
[connection]
wifi.powersave = 3

802-11-wireless.powersave:              0 (default)
```

Because the connection used `0 (default)`, it inherited `3` (enabled). Turn it off on the profile, reconnect, and re-measure:

```bash
nmcli connection modify "<home-ssid>" 802-11-wireless.powersave 2
nmcli connection up "<home-ssid>"
sleep 3
iw dev wlp195s0 get power_save
ping -c 10 -i 0.2 192.168.29.1
iw dev wlp195s0 station dump | grep -E 'tx packets|tx retries|tx failed|signal|bitrate'
```

```text
Power save: off

10 packets transmitted, 10 received, 0% packet loss, time 1808ms
rtt min/avg/max/mdev = 2.514/5.297/7.971/1.758 ms

	tx packets:	566
	tx retries:	329
	tx failed:	0
	signal:  	-77 [-81, -78] dBm
	signal avg:	-76 [-80, -77] dBm
	tx bitrate:	81.0 MBit/s VHT-MCS 4 40MHz VHT-NSS 1
	rx bitrate:	234.0 MBit/s VHT-MCS 5 80MHz VHT-NSS 1
```

On the same 5 GHz BSSID (`-77 dBm`), gateway ping went from `10%` loss and `100.3 ms` max to `0%` loss (`2.51 / 5.30 / 7.97 ms`), and RX bitrate rose from `13.0 MBit/s` (baseline idle) to `234.0 MBit/s`.

To apply this globally across all Wi-Fi profiles, set `wifi.powersave = 2` in `/etc/NetworkManager/conf.d/default-wifi-powersave-on.conf` and restart NetworkManager:

```bash
sudo chmod 666 /etc/NetworkManager/conf.d/default-wifi-powersave-on.conf
printf "[connection]\nwifi.powersave = 2\n" > /etc/NetworkManager/conf.d/default-wifi-powersave-on.conf
sudo chmod 644 /etc/NetworkManager/conf.d/default-wifi-powersave-on.conf
sudo systemctl restart NetworkManager
```

## Fix 2: lock the connection to the stronger 2.4 GHz BSSID

Even with power save off, 5 GHz stayed at `-76` to `-77 dBm` with `329/566` (`58.1%`) TX retries. Listing nearby BSSIDs for the same SSID showed a much stronger 2.4 GHz radio:

```bash
nmcli -f SSID,BSSID,CHAN,FREQ,SIGNAL,RATE dev wifi list | grep -E 'SSID|<home-ssid>'
```

```text
SSID         BSSID       CHAN  FREQ      SIGNAL  RATE
<home-ssid>  <bssid-2g>  6     2437 MHz  70      270 Mbit/s
<home-ssid>  <bssid-5g>  48    5240 MHz  44      270 Mbit/s
```

Checking [journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) for the kernel and [wpa_supplicant](https://w1.fi/wpa_supplicant/) explained why the card had landed on the weaker band:

```bash
journalctl -k --since "24 hours ago" --no-pager | grep -E 'wlp195s0: (send auth|authentication|authenticate)'
```

```text
wlp195s0: send auth to <bssid-2g> (try 1/3..3/3)
wlp195s0: authentication with <bssid-2g> timed out
wlp195s0: authenticate with <bssid-5g> ... associated
```

The radio tried 2.4 GHz first, timed out during authentication, placed the 2.4 GHz BSSID on `wpa_supplicant`'s 10-second ignore list, and fell back to 5 GHz.

Lock the profile to 2.4 GHz, reconnect, and re-measure:

```bash
nmcli connection modify "<home-ssid>" 802-11-wireless.band bg
nmcli connection up "<home-ssid>"
sleep 3
iw dev wlp195s0 link | grep -E 'Connected|freq|signal'
ping -c 20 -i 0.2 192.168.29.1
curl -s -o /dev/null \
  -w 'code=%{http_code} dns=%{time_namelookup}s conn=%{time_connect}s tls=%{time_appconnect}s total=%{time_total}s speed=%{speed_download}B/s\n' \
  -m 10 https://github.com
iw dev wlp195s0 station dump | grep -E 'tx packets|tx retries|tx failed|rx drop|signal|bitrate|connected time'
```

```text
Connected to <bssid-2g> (on wlp195s0)
	freq: 2437.0
	signal: -56 dBm

20 packets transmitted, 20 received, 0% packet loss, time 3814ms
rtt min/avg/max/mdev = 1.589/4.235/8.423/2.124 ms

code=200 dns=0.036331s conn=0.036805s tls=0.177306s total=0.790742s speed=679575B/s

	tx packets:	1273
	tx retries:	1064
	tx failed:	0
	rx drop misc:	0
	signal:  	-61 [-62, -67] dBm
	signal avg:	-60 [-61, -66] dBm
	tx bitrate:	52.0 MBit/s MCS 11
	rx bitrate:	216.0 MBit/s MCS 13 40MHz
	connected time:	25 seconds
```

Signal jumped from `-76 dBm` to `-60 dBm` (`+16 dB`), `rx drop misc` dropped from `69` to `0`, gateway ping avg dropped to `4.24 ms`, and `curl` to `github.com` improved from `1.00 s` (`537 KB/s`) to `0.79 s` (`680 KB/s`). One surprise remained: TX retries on 2.4 GHz were still high (`1064/1273`, `83.6%`, with `0` TX failures).

## Fix 3: disable `mt7925e` PCIe ASPM

With signal strong (`-60 dBm`) and power save off, the remaining suspect was [PCIe ASPM](https://wiki.archlinux.org/title/Power_management) on `mt7925e` (a recurring variable in [Linux Kernel Bugzilla #219429](https://bugzilla.kernel.org/show_bug.cgi?id=219429)). Check the current module parameter:

```bash
cat /sys/module/mt7925e/parameters/disable_aspm
```

```text
N
```

Add `options mt7925e disable_aspm=1` via [modprobe.d](https://man7.org/linux/man-pages/man5/modprobe.d.5.html) in `/etc/modprobe.d/modprobe.conf`, verify parsing with `modprobe -c`, and reboot so `mt7925e` picks it up at PCI probe:

```bash
sudo chmod 666 /etc/modprobe.d/modprobe.conf
printf "options mt7925e disable_aspm=1\n" > /etc/modprobe.d/modprobe.conf
sudo chmod 644 /etc/modprobe.d/modprobe.conf
modprobe -c | grep mt7925e
```

```text
options mt7925e disable_aspm=1
alias pci:v000014C3d00000717sv*sd*bc*sc*i* mt7925e
alias pci:v000014C3d00007925sv*sd*bc*sc*i* mt7925e
```

After reboot, verify both parameters and rerun the same three measurements:

```bash
cat /sys/module/mt7925e/parameters/disable_aspm
iw dev wlp195s0 get power_save
ping -c 20 -i 0.2 192.168.29.1
curl -s -o /dev/null \
  -w 'code=%{http_code} dns=%{time_namelookup}s conn=%{time_connect}s tls=%{time_appconnect}s total=%{time_total}s speed=%{speed_download}B/s\n' \
  -m 10 https://github.com
iw dev wlp195s0 station dump | grep -E 'rx packets|tx packets|tx retries|tx failed|rx drop|signal|bitrate|connected time'
```

```text
Y
Power save: off

20 packets transmitted, 20 received, 0% packet loss, time 3815ms
rtt min/avg/max/mdev = 1.311/3.639/8.670/2.217 ms

code=200 dns=0.046095s conn=0.046546s tls=0.217739s total=0.651858s speed=824395B/s

	rx packets:	28843
	tx packets:	33021
	tx retries:	13945
	tx failed:	0
	rx drop misc:	0
	signal:  	-64 [-65, -69] dBm
	signal avg:	-63 [-64, -70] dBm
	tx bitrate:	52.0 MBit/s MCS 11
	rx bitrate:	108.0 MBit/s MCS 11 40MHz
	connected time:	105 seconds
```

Across `33,021` transmitted packets (`105` seconds connected), TX retries dropped by half (`83.6%` to `42.2%`, `0` failed, `0` `rx drop misc`), gateway ping avg dropped to `3.64 ms`, and `github.com` HTTPS dropped to `0.65 s` (`824 KB/s`).

## Before and after

| Stage | Band / Ch | Signal | Power save | `disable_aspm` | Gateway ping (min / avg / max, loss) | `github.com` HTTPS | TX retries / pkts | `rx drop misc` |
|---|---|---|---|---|---|---|---|---|
| Baseline | 5 GHz / 48 | `-72` to `-76 dBm` | `on` | `N` | `2.21 / 29.64 / 100.26 ms` (`10%`) | `1.00 s` (`537 KB/s`) | `1892 / 4227` (`44.8%`) | `69` |
| Power save off | 5 GHz / 48 | `-76 dBm` | `off` | `N` | `2.51 / 5.30 / 7.97 ms` (`0%`) | — | `329 / 566` (`58.1%`) | `0` |
| + 2.4 GHz lock | 2.4 GHz / 6 | `-60 dBm` | `off` | `N` | `1.59 / 4.24 / 8.42 ms` (`0%`) | `0.79 s` (`680 KB/s`) | `1064 / 1273` (`83.6%`) | `0` |
| + `disable_aspm=1` | 2.4 GHz / 6 | `-63 dBm` | `off` | `Y` | `1.31 / 3.64 / 8.67 ms` (`0%`) | `0.65 s` (`824 KB/s`) | `13945 / 33021` (`42.2%`) | `0` |

## Not checked

- **5 GHz after `disable_aspm=1`**: I kept `802-11-wireless.band bg` after reboot and did not re-benchmark 5 GHz with ASPM disabled. Revert to automatic band selection with:
  ```bash
  nmcli connection modify "<home-ssid>" 802-11-wireless.band ""
  nmcli connection up "<home-ssid>"
  ```
- **Remaining 42% TX retries on channel 6**: `nmcli dev wifi list` showed seven neighboring APs sharing channel 6 while this link ran 40 MHz wide. Narrowing the router to 20 MHz on 2.4 GHz was not tested.
- **Sustained local throughput**: Measurements used ICMP ping to the gateway, `iw station dump` counters, and single HTTPS fetches via `curl`, not `iperf3` against a LAN host.

## Source

- [openwrt/mt76](https://github.com/openwrt/mt76) — MediaTek wireless driver repository
- [openwrt/mt76#783](https://github.com/openwrt/mt76/issues/783) and [openwrt/mt76#1076](https://github.com/openwrt/mt76/issues/1076) — `txpower 3.00 dBm` reporting artifact on `mt7921`/`mt7925`
- [Linux Kernel Bugzilla #219429](https://bugzilla.kernel.org/show_bug.cgi?id=219429) — `mt7925e` performance in low-signal conditions
- [NetworkManager `nmcli` reference](https://networkmanager.dev/docs/api/latest/nmcli.html)
- [Linux wireless `iw` documentation](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)
