# Steam Link on Apple TV — 1440p Remote Play Setup Guide

<nav aria-label="Guide sections" markdown="1">

**[Open the 20-page PDF/UA-1 guide](Steam_Link_Apple_TV_1440p.pdf)** · [Setup](#set-up-this-installation) · [Diagnostics](#copy-the-diagnostic-commands) · [Trial results](#trial-results) · [Verify](#verify-the-edition) · [Changelog](CHANGELOG.md) · [License (CC BY 4.0)](LICENSE)

</nav>

Ryan Musante · **Revision R23** · Verified 25 December 2026 · 20 pages · US Letter · `PDF 1.7` PDF/UA-1 (ISO 14289-1)

Stream a game from a CachyOS PC to a Sony BRAVIA through an ASUS RT-BE92U and an Apple TV 4K. The baseline trial requests **2560 × 1440 at 60 fps in SDR with a 40 Mbit/s cap**. The guide shows how to verify the delivered stream, test one variable at a time and roll back cleanly on regression.

A Sony input banner reading `3840 × 2160` at `60 Hz` describes only the final HDMI link—the Apple TV produces that same 4K60 signal when upscaling a 1080p or 1440p stream. To verify 1440p60 delivery, record the labeled stream or decoder dimensions and the client frame delivery rate during play.

Choose the first applicable verdict using the [rules on page 12](Steam_Link_Apple_TV_1440p.pdf#page=12):

1. **Needs tuning** if a measured value misses the target or recurring faults affect play, even when another reading is missing.
2. **Not measured** if either required reading is missing and no shortfall or recurring fault is established.
3. **Pass** when both readings meet `2560 × 1440` and `60 fps`, delivery has no persistent drops or cyan network-time spikes, controls respond promptly and audio stays in sync.

A smooth 1080p60 stream still misses a 1440p60 target. Score a verified 1080p60 fallback or 59.94 fps trial separately.

## Choose a starting point

| Task | Pages | What to do |
| --- | --- | --- |
| Check the signal path | [1–3](Steam_Link_Apple_TV_1440p.pdf#page=1) | Separate game render, host capture, requested stream (`16:9`), delivered frames and `4K60` HDMI format. |
| Pair for the first time | [4–5](Steam_Link_Apple_TV_1440p.pdf#page=4) | Identify your Apple TV (`A1842`–`A3593`), pair a controller and approve only a PIN you initiated. |
| Prepare the network and PC | [6–7](Steam_Link_Apple_TV_1440p.pdf#page=6) | Wire the GTR9 Pro, check `ry-install` `nftables` discovery rules, Wayland PipeWire capture and 16:9 framing. |
| Configure the TV and client | [8–9](Steam_Link_Apple_TV_1440p.pdf#page=8) | Enable 4K SDR 60 Hz, Sony HDMI **Enhanced format** and **Game** mode, then confirm the saved 40 Mbit/s cap. |
| Compare codecs | [10](Steam_Link_Apple_TV_1440p.pdf#page=10) | Compare HEVC and H.264 at equal caps. Keep the dual-wired 100–500 Mbit/s Pyrowave experiment separate. |
| Compare runs | [11–12](Steam_Link_Apple_TV_1440p.pdf#page=11) | Repeat a saved three-minute scene (A/B/A) and apply the 13-point rubric on page 12. |
| Diagnose a symptom | [13](Steam_Link_Apple_TV_1440p.pdf#page=13) | Match one reversible test to discovery, Wayland `dmabuf: 0`, display, network or controller symptoms. |
| Check the host | [14–15](Steam_Link_Apple_TV_1440p.pdf#page=14) | Run the copyable `fish` blocks for `uinput`, VA-API, IPv4 route, sockets and logs. |
| Check a claim | [16–17](Steam_Link_Apple_TV_1440p.pdf#page=16) | Open the 30 verified sources (`S01`–`S30`), including December 2026 tvOS 27.3.1, Steam Client and `fish 4.10.0` releases. |
| Find missing edges | [18](Steam_Link_Apple_TV_1440p.pdf#page=18) | Check Apple’s overscan frame first, then compare 184-pixel letterbox, 440-pixel crop and stretch math on `3440 × 1440`. |
| Trace a delay | [19](Steam_Link_Apple_TV_1440p.pdf#page=19) | Separate controller/TV latency from audio lag and dual-speaker echo with a single menu step. |
| Decide between two caps | [20](Steam_Link_Apple_TV_1440p.pdf#page=20) | Follow a worked `40` vs. `35 Mbit/s` A/B/A trial sequence, including a run with missing client fps. |

**Download the PDF before using its internal navigation.** GitHub’s in-browser preview ignores internal PDF page links and bookmarks; open [`Steam_Link_Apple_TV_1440p.pdf`](Steam_Link_Apple_TV_1440p.pdf) in a local PDF viewer for clickable cover shortcuts, table-of-contents rows, `S01`–`S30` citations and 43 bookmarks.

## Set up this installation

The reference hardware pairs a **Beelink GTR9 Pro** (`AMD Ryzen AI Max+ 395`, `Radeon 8060S` `gfx1151`, dual 10 GbE) and a **BenQ PD3420Q** (`3440 × 1440`, 60 Hz) on CachyOS with an **ASUS RT-BE92U**, a third-generation **Apple TV 4K** and a **Sony BRAVIA**. Check every installed build before starting a comparison.

| Check before the first run | What to record (verified 25 December 2026) |
| --- | --- |
| [Apple TV model](https://support.apple.com/en-us/101605) | Open **Settings › General › About**. `A2737` (3rd gen, 64 GB) is Wi-Fi 6 only; `A2843` (3rd gen, 128 GB) adds Gigabit Ethernet; neither supports 6 GHz. `A3593` (4th gen, Oct 2026) adds Wi-Fi 7 (6 GHz), A19 and hardware AV1 ([specs](https://support.apple.com/en-us/149359)). |
| [tvOS release](https://support.apple.com/en-us/100100) | Apple published **[tvOS 27.3.1](https://support.apple.com/en-us/150289)** on December 21, 2026 (replacing 27.3 from December 14) for 2nd-gen and newer Apple TV 4K models. First-generation `A1842` remains on **tvOS 26.6.1** (October 26, 2026). |
| [Steam Link for Apple TV](https://apps.apple.com/us/app/steam-link/id1246969117?platform=tv) | The US App Store lists **1.4.5** (October 29, 2026). The Compatibility panel requires **tvOS 15.0 or later** despite legacy *tvOS 11* text in the description. |
| [Desktop Steam Client](https://steamcommunity.com/games/593110/announcements/detail/678517573151623453) | Record the timestamp under **Help › About Steam**. Valve’s **December 16, 2026** stable update cut Remote Play connect times and improved 16:9 *Match Client* sizing; **December 22, 2026** ([notes](https://steamcommunity.com/games/593110/announcements/detail/760708993051002419)) fixed Linux Flatpak Vulkan crashes. |
| [ASUS RT-BE92U firmware](https://www.asus.com/us/supportonly/rt-be92u/helpdesk_bios/) | Read the installed build in Asuswrt. **`3.0.0.6.102_40497`** (published October 12, 2026; recorded October 24) remains current. Keep Traditional QoS *off* on `_40497` and hold firmware fixed across runs. |

**Pairing, firewall and privacy.** A paired client can reach the host desktop. Approve only a PIN you requested, close private windows, keep guest isolation enabled and redact IPs, MACs, SSIDs, paths and PINs before sharing diagnostics ([Valve Remote Play FAQ](https://help.steampowered.com/en/faqs/view/0689-74B8-92AC-10F2)). On a GTR9 Pro deployed with [`ry-install`](https://github.com/ryanmusante/ry-install) (`v7.312.0`), `/etc/nftables.conf` defaults to inbound `drop` (blocking unsolicited `UDP 27036` discovery broadcasts and direct inbound `UDP 27031–27036` / `TCP 27036–27037` traffic) and `ipv6.disable=1` is set on the kernel command line; add LAN subnet rules in the generator of both `ry-install` and [`ry-verify`](https://github.com/ryanmusante/ry-verify) rather than hand-editing `/etc/nftables.conf`.

### Confirm which connection is in use

Keep the CachyOS PC wired for the [client link comparison on page 6](Steam_Link_Apple_TV_1440p.pdf#page=6). On a third-generation Apple TV, only `A2843` can run both wireless and wired trials (`A2737` has no Ethernet port).

1. Open **Settings › Network** on Apple TV and verify its active interface, band and IPv4 address in the [ASUS client list](https://www.asus.com/us/support/faq/1005513/), ignoring offline DHCP leases.
2. For Wi-Fi, unplug the Apple TV’s Ethernet cable and confirm 5 GHz association. For Ethernet, plug in the cable—[Apple TV switches to Ethernet automatically](https://support.apple.com/en-us/102346).
3. After each switch, update `$atv` once (`set -g atv <new_IPv4>`) before running the [route](#route-and-link-speed) and [socket](#sockets-during-the-test) checks, and start a fresh counter window.

## Run the first comparison

These are controlled trial procedures; the guide contains no empirical benchmark claims from the owner’s room.

1. **Fix the display output.** Select **4K SDR at 60 Hz** in tvOS, verify **HDMI Signal Format › Enhanced format** on the Sony HDMI port, and engage **Content type › Game** or **Picture mode › Game** per [Sony’s model matrix](https://www.sony.com/electronics/support/articles/00160270).
2. **Set the receiving app.** Select **Beautiful** if offered, then manually enter **2560 × 1440**, **60 fps** and **40 Mbit/s**, and reopen settings to confirm the cap saved ([Valve’s 1.4.2 thread](https://steamcommunity.com/app/353380/discussions/7/585062631125205318/) notes Automatic resolution matching stops at 1080p).
3. **Record the session.** Start with HEVC (Pyrowave off) and repeat the same three-minute scene twice, recording received stream dimensions and client fps. Keep dynamic capture resolution *off* on the host (which also avoids rapid VA-API resize context faults on `gfx1151`).
4. **Change one setting (A/B/A).** For network-spike hitches, test `35 Mbit/s`; if `40 Mbit/s` is clean and foliage/text benefits, test `50 Mbit/s`. Re-run the baseline before adopting any change ([controlled trials](Steam_Link_Apple_TV_1440p.pdf#page=11)).

### Isolate a display or network fault

The [framing calculations on page 18](Steam_Link_Apple_TV_1440p.pdf#page=18) apply when one `3440 × 1440` desktop is packed into `2560 × 1440`. When the BenQ PD3420Q uses [Picture-by-Picture with two inputs](https://www.benq.com/en-us/support/downloads-faq/faq/pre-sales/technologies/setup-for-split-screen-on-an-ultra-wide-monitor.html), it exposes native `2560 × 1440` (`16:9`) and `880 × 1440` (`5:9`) outputs—eliminating the 184-pixel letterbox bars whenever Steam captures the `2560 × 1440` display.

| Symptom | Next reversible check |
| --- | --- |
| Host missing from Steam Link | Verify LAN `UDP 27031–27036` / `TCP 27036–27037` allowance on `ry-install` `nftables` hosts, and ensure Asuswrt `_40497` IoT *Set AP Isolated* has not cut wired-to-Wi-Fi LAN bridging. |
| Part of the score or map is missing | Check **Settings › Video and Audio › Calibration › Zoom and Overscan** on Apple TV ([calibration guide](https://support.apple.com/guide/tv/calibrate-video-and-audio-atvb228b7711/tvos)) before adjusting Sony screen-fit or host fullscreen mode. |
| Sound trails the picture or echoes | Test with Sony TV speakers alone first; use [Wireless Audio Sync](https://support.apple.com/guide/tv/calibrate-video-and-audio-atvb228b7711/tvos) only to align simultaneous HDMI and AirPlay speakers, not input latency. |
| TV blanks briefly on mode switch | Normal with [Match Content](https://support.apple.com/en-us/102277); for mid-game dropouts or sparkles, run tvOS’s two-minute [Check HDMI Connection](https://support.apple.com/en-us/102339) test. |
| Hitches align with cyan network spikes | Follow [Valve’s network FAQ](https://help.steampowered.com/en/faqs/view/3E3D-BE6B-787D-A5D2): wire the host first, then step down the cap by `5 Mbit/s` while avoiding RT-BE92U `_40497` Traditional QoS panics. |
| Frame drops with a quiet network graph | Check `streaming_log.txt` for KDE Wayland `dmabuf: 0` software RGB-to-YUV fallback or `SteamRT3` `libx264` fallback, and compare `59.94 fps` if the TV reports `59.94 Hz` (~17 s frame-cadence drift). |
| HDR or Pyrowave is unavailable | [Valve’s 1.4.5 thread](https://steamcommunity.com/app/353380/discussions/7/573805072991074189/) confirms tvOS lacks Steam Link’s HDR output path. Test [Pyrowave](https://steamcommunity.com/groups/homestream/discussions/0/564794422009744473) (`100–500 Mbit/s`) only over dual Gigabit Ethernet on `A2843`. |

## Read-only host checks

Run the blocks below in `fish` 3.6+ (verified through `fish 4.10.0`) as the signed-in Steam desktop user—never launch with `sudo`. On CachyOS, ensure optional diagnostic packages are installed with `sudo pacman -S --needed iproute2 pciutils ripgrep iw libva-utils steam-devices`.

If a Bluetooth controller works in tvOS menus but streamed games ignore it, confirm `uinput` is loaded in the kernel and accessible via `steam-devices` (`TAG+="uaccess"`, never world-writable `0666`), and keep [`keychron-udev`](https://github.com/ryanmusante/keychron-udev) / [`joystick-ignore-check`](https://github.com/ryanmusante/joystick-ignore-check) ignore rules active for magnetic-switch keyboards (`0x3434`):

```fish
test -d /sys/module/uinput; and echo 'uinput kernel module loaded'
for node in /dev/uinput /dev/input/uinput
    if test -r "$node"; and test -w "$node"
        printf '%s is readable and writable by this login\n' "$node"
    else
        printf '%s is absent or lacks read/write access\n' "$node"
    end
end
```

## Copy the diagnostic commands

Run the four read-only blocks in order within one `fish` session; `$atv` is defined once in the route block and reused automatically by the socket block.

### Host graphics and session

```fish
uname -r
set -q XDG_SESSION_TYPE; and printf 'Session: %s\n' "$XDG_SESSION_TYPE"; or echo 'Session: unset'
lspci -nnk | rg -i -A3 'VGA compatible|3D controller|Display controller'
if command -q vainfo
    vainfo 2>&1 | rg -i 'driver version|EncSlice|error|failed'
end
```

### Route and link speed

```fish
set -g atv 192.168.50.25 # Replace once with the Apple TV IPv4 address.
set -l route_line 'Route unavailable'
if command -q ip
    ip -br -4 addr
    ip -4 route show default
    set -l raw_route (ip -o -4 route get "$atv" 2>/dev/null)
    test (count $raw_route) -gt 0; and set route_line "$raw_route[1]"
end
printf '%s\n' "$route_line"
set -l nic (printf '%s\n' "$route_line" | string match -rg '\bdev\s+(\S+)' | head -n 1)
if test -n "$nic" -a "$nic" != lo
    if test -d "/sys/class/net/$nic/phy80211"
        if command -q iw
            iw dev "$nic" info
            iw dev "$nic" link
        end
    else
        rg -x '[1-9][0-9]*' "/sys/class/net/$nic/speed" 2>/dev/null
        or echo 'Speed unavailable'
    end
end
```

### Sockets during the test

```fish
set -q atv; or set -l atv 192.168.50.25
ss -H -uanp '( sport >= :27031 and sport <= :27036 )'
ss -H -tanp '( sport = :27036 or sport = :27037 )'
ss -H -ntup "dst $atv"
```

### Streaming logs after the test

```fish
set -l roots ~/.local/share/Steam ~/.steam/root ~/.steam/steam
set -l flat ~/.var/app/com.valvesoftware.Steam
set -a roots "$flat/data/Steam" "$flat/.local/share/Steam"
set -l logs
if test (count $roots) -gt 0
    set logs (path filter -rfZ -- $roots/logs/streaming_log.txt \
        | path resolve -zZ | path sort -zuZ | string split0)
end
if test (count $logs) -eq 0
    echo 'No readable streaming_log.txt in the usual Steam folders.'
end
for log in $logs
    printf 'LOG %s\n' (string escape -- "$log")
    rg -in -e 'sessionstats|connect|relay|transport|resolution|fps' \
        -e 'framerate|frame.?loss|packet.?loss|drop|bitrate|error' \
        -e 'encod|decod|capture|pyrowave|av1|hevc|avc|h[.]?26[45]|dmabuf|vaapi|libx264' \
        -- "$log" | tail -n 60
end
```

For a custom Steam data root (such as a mount listed in `libraryfolders.vdf`), append it to `roots`. The [`fish path` commands](https://fishshell.com/docs/current/cmds/path.html) (`fish 3.5+` [path specification](https://fishshell.com/docs/3.5/cmds/path.html); script gated on `fish 3.6+` and verified through `fish 4.10.0`) canonicalize symlinks and remove duplicates before printing the last 60 matching lines per log.

### Interpret the network readings

The [`ip-route(8)` lookup](https://man7.org/linux/man-pages/man8/ip-route.8.html) predicts the PC’s outbound interface (`dev`) and local IPv4 (`src`); reported link speed (`1000`, `2500` or `10000` Mbit/s) describes only the PC’s link, while the Apple TV may still be on 5 GHz Wi-Fi. During play, compare `src` with [`ss(8)` peer rows](https://man7.org/linux/man-pages/man8/ss.8.html); unconnected UDP sockets (`sendto()`) show no fixed peer, so confirm `direct` vs. `relay` transport in `streaming_log.txt`.

When measuring total interface bytes across a 180-second run via `ip -s link show dev "$nic"` ([Linux interface statistics](https://docs.kernel.org/networking/statistics.html)), a rise from `400,000,000` to `1,345,000,000` TX bytes equals **42 Mbit/s** (`math '8 * (1345000000 - 400000000) / (180 * 1000000)'`). Because interface TX bytes include game audio and unrelated host traffic, keep them separate from Steam Link’s reported video bitrate.

## Trial results

Apply the [13-point rubric on page 12](Steam_Link_Apple_TV_1440p.pdf#page=12) using the client’s exact labels and units:

| Example from a 1440p60 trial | Outcome | Reason |
| --- | --- | --- |
| The Sony TV reports `4K60`; Steam Link receives `1080p60`. | **Needs tuning** | Stream resolution missed the `2560 × 1440` target. |
| The client reports `2560 × 1440`; client fps is unrecorded and no fault is visible. | **Not measured** | Frame delivery rate remains unconfirmed. |
| The client sustains `2560 × 1440` at `60 fps` across repeats with crisp controls, synced audio and no recurring spikes. | **Pass** | Both required readings and the play test meet the target. |

## Verify the edition

Run this command in the repository directory. GNU Coreutils prints three `OK` lines for the sibling files (`README.md` embeds their digests rather than self-hashing; full-repo commit pins appear in [`ryanmusante.github.io`](https://ryanmusante.github.io/#steam-link-on-apple-tv-4k)):

```fish
command grep -E '^[0-9a-f]{64}  ' README.md | command sha256sum --check
```

```text
50cd8b622c73e9c024cd659401d54edd2263051407db0be3cf89a8f3c3e1c107  Steam_Link_Apple_TV_1440p.pdf
4dfff65cda64c26d0a3a01b141876af0187b72ca690624ae2b5c33e764f3a895  CHANGELOG.md
9ba9550ad48438d0836ddab3da480b3b69ffa0aac7b7878b5a0039e7ab429411  LICENSE
```

The linearized `PDF 1.7` PDF/UA-1 guide (`WeasyPrint 70.0`) uses US Letter pages, embedded IBM Plex Sans and IBM Plex Mono subsets, 43 bookmarks, decimal `/PageLabels` (`1`–`20`), `20/20` `/Tabs /S` page settings, `<th scope="col">` headers on every `<Table>`, WCAG 2.2 AA/AAA text and `>= 3.0:1` non-text border contrast, and accessible `/Contents` descriptions on all 220 `/Link` annotations. All embedded `fish` diagnostic blocks passed `fish --no-config --no-execute` syntax verification (supporting `fish 3.6+` through `4.10.0`). Page 20’s cap comparison uses hypothetical readings; live physical room measurements and assistive screen-reader traversal remain user-verified per installation.

| File | Purpose |
| --- | --- |
| [`Steam_Link_Apple_TV_1440p.pdf`](Steam_Link_Apple_TV_1440p.pdf) | 20-page R23 PDF/UA-1 setup guide, 13-point rubric, `S01`–`S30` sources and three worked field examples |
| [`README.md`](README.md) | Quick start, CachyOS/`ry-install` notes, copyable `fish` blocks and SHA-256 verification |
| [`CHANGELOG.md`](CHANGELOG.md) | Keep a Changelog 1.1.0 revision history and archived R19–R22.1 PDF digests |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 International legal code |

## Companion projects

Part of the 25-repository [`ryanmusante`](https://github.com/ryanmusante) engineering collection indexed at [`ryanmusante.github.io`](https://ryanmusante.github.io/#steam-link-on-apple-tv-4k):

- **Beelink GTR9 Pro & CachyOS workstation:** [`ry-install`](https://github.com/ryanmusante/ry-install) · [`ry-verify`](https://github.com/ryanmusante/ry-verify) · [`ry-dashboard`](https://github.com/ryanmusante/ry-dashboard) · [`cachyos-gtr9-iso`](https://github.com/ryanmusante/cachyos-gtr9-iso) · [`cachyos-kvm-configuration`](https://github.com/ryanmusante/cachyos-kvm-configuration) · [`cachyos-tuning-audit`](https://github.com/ryanmusante/cachyos-tuning-audit) · [`gtr9-pro-bios-reference`](https://github.com/ryanmusante/gtr9-pro-bios-reference) · [`gtr9-postboot-log-analysis`](https://github.com/ryanmusante/gtr9-postboot-log-analysis)
- **ASUS RT-BE92U networking:** [`rt-be92u-ssh-audit`](https://github.com/ryanmusante/rt-be92u-ssh-audit) · [`rt-be92u-wifi-expansion-report`](https://github.com/ryanmusante/rt-be92u-wifi-expansion-report)
- **Apple TV 4K, Linux gaming & input:** [`retroarch-appletv4k`](https://github.com/ryanmusante/retroarch-appletv4k) · [`retroarch-configs`](https://github.com/ryanmusante/retroarch-configs) · [`zero-hour-reforged-linux-guide`](https://github.com/ryanmusante/zero-hour-reforged-linux-guide) · [`vox-populi-linux-guide`](https://github.com/ryanmusante/vox-populi-linux-guide) · [`keychron-udev`](https://github.com/ryanmusante/keychron-udev) · [`joystick-ignore-check`](https://github.com/ryanmusante/joystick-ignore-check)

## Attribution

All original prose, tables, figures, layout and inline `fish` command examples © 2026 Ryan Musante, licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). When sharing or adapting the guide, credit the author, link [`ryanmusante/pc-to-tv-game-streaming-1440p`](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p) and identify changes.

Embedded IBM Plex Sans and IBM Plex Mono font subsets use the [SIL Open Font License 1.1](https://raw.githubusercontent.com/IBM/plex/master/LICENSE.txt). Product names, trademarks, interface labels and third-party documentation remain subject to their respective owners’ terms. This project is independent of Valve, Apple, ASUS, Sony, AMD, Beelink and BenQ.
