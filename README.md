# Steam Link on Apple TV — 1440p Remote Play Setup Guide

**[Open the 20-page guide](Steam_Link_Apple_TV_1440p.pdf)** · [Setup](#set-up-this-installation) · [Diagnostics](#copy-the-diagnostic-commands) · [Trial results](#trial-results) · [Changelog](CHANGELOG.md) · [License](LICENSE)

Revision R22 · US Letter · Guide text dated 16 December 2026 · Reading order revised 17 December 2026

Stream a game from a CachyOS PC to a Sony BRAVIA through an ASUS RT-BE92U and an Apple TV 4K. The first trial requests **2560 × 1440 at 60 fps in SDR with a 40 Mbit/s cap**. The guide shows how to verify the delivered stream, test one change at a time and restore the last stable setting.

A Sony input banner reading 3840 × 2160 at 60 Hz describes the HDMI signal. The Apple TV can produce that signal from a 1080p or 1440p stream. To verify 1440p60, record the labeled stream or decoder dimensions and the client frame delivery rate during play.

Choose the first applicable outcome using the [rules on page 12](Steam_Link_Apple_TV_1440p.pdf#page=12).

1. **Needs tuning** if a measured value misses the target or recurring faults affect play, even when another reading is missing.
2. **Not measured** if either required reading is missing and no shortfall or recurring fault is established.
3. **Pass** when both readings meet the target, delivery has no persistent drops or network-time spikes, controls respond well and audio stays in sync.

A smooth 1080p60 stream still misses a 1440p60 target. Assess a verified 1080p fallback separately.

## Choose a starting point

| Task | Pages | What to do |
| --- | --- | --- |
| Check the signal path | [1–3](Steam_Link_Apple_TV_1440p.pdf#page=1) | Separate the game render, host capture, requested stream, delivered frames and HDMI format. |
| Pair for the first time | [4–5](Steam_Link_Apple_TV_1440p.pdf#page=4) | Identify the Apple TV, pair a controller and authorize only a request you initiated. The equipment table covers five model numbers. |
| Prepare the network and PC | [6–7](Steam_Link_Apple_TV_1440p.pdf#page=6) | Wire the host where possible. Check discovery, the active interface, host encoding, controller access and 16:9 framing on an ultrawide desktop. |
| Configure the TV and client | [8–9](Steam_Link_Apple_TV_1440p.pdf#page=8) | Choose the HDMI format and the Sony model’s low-latency setting. Set the Steam Link preset first, then confirm the saved cap, resolution and frame limit. |
| Compare codecs | [10](Steam_Link_Apple_TV_1440p.pdf#page=10) | Test HEVC and H.264 at the same cap. Keep the optional wired Pyrowave experiment separate. |
| Compare runs | [11–12](Steam_Link_Apple_TV_1440p.pdf#page=11) | Repeat a saved scene using the same timing and units. Apply the criteria on page 12 to decide which setting to keep. |
| Diagnose a symptom | [13](Steam_Link_Apple_TV_1440p.pdf#page=13) | Choose a reversible test for discovery, display, frame delivery, network or controller problems. |
| Check the host | [14–15](Steam_Link_Apple_TV_1440p.pdf#page=14) | Compare the IPv4 route with visible Steam peers and search the native or Flatpak streaming logs. |
| Check a claim | [16–17](Steam_Link_Apple_TV_1440p.pdf#page=16) | Open the 28 numbered sources, project, revision history and license. S27 is a historical community example. |
| Find missing edges | [18](Steam_Link_Apple_TV_1440p.pdf#page=18) | Check the Apple TV reference image first. Compare the expected bars, crop and stretching on the ultrawide host. |
| Trace a delay | [19](Steam_Link_Apple_TV_1440p.pdf#page=19) | Compare a controller action with its visual and audio cues. Listen to one output at a time. |
| Decide between two caps | [20](Steam_Link_Apple_TV_1440p.pdf#page=20) | Follow a worked 40 versus 35 Mbit/s comparison, including a run with missing client fps. |

Download the PDF to use its links in a compatible reader. The cover shortcuts open the contents, quick start, controlled trials and trial results. Use the bookmarks to find a worked example.

## Set up this installation

The recorded configuration uses a Beelink GTR9 Pro with a Ryzen AI Max+ 395 and Radeon 8060S, a BenQ PD3420Q at 3440 × 1440, the RT-BE92U, a third-generation Apple TV 4K and a Sony BRAVIA. The Wi-Fi and firmware observations on page 5 describe the owner’s earlier setup. Check each installed version before testing.

| Check before the first run | What to record |
|---|---|
| [Apple TV model](https://support.apple.com/en-us/101605) | Open **Settings › General › About**. A2737 is Wi-Fi only. A2843 also has Gigabit Ethernet. Use the main 5 GHz network for a wireless trial on either. Neither supports 6 GHz. |
| [tvOS release](https://support.apple.com/en-us/100100) | Record the installed build. Apple lists tvOS 27.3 on December 14, 2026 for second-generation and later Apple TV 4K models. The first-generation entry is tvOS 26.6.1 on October 26, 2026. |
| [Steam Link for Apple TV](https://apps.apple.com/us/app/steam-link/id1246969117?platform=tv) | The US store lists 1.4.5 on October 29. The Compatibility panel requires tvOS 15 or later despite the description’s older tvOS 11 wording. Check the version installed on the Apple TV. |
| [ASUS RT-BE92U firmware](https://www.asus.com/us/supportonly/rt-be92u/helpdesk_bios/) | Read the installed build in Asuswrt. The owner recorded `3.0.0.6.102_40497` on October 24, 2026. ASUS published it October 12. Keep firmware fixed throughout a comparison. |

**Pairing and privacy.** A paired client can reach the host desktop. Only approve a PIN you requested. Close private windows, keep guest isolation enabled and remove identifiers and PINs from screenshots or logs before sharing. See [Valve’s Remote Play FAQ](https://help.steampowered.com/en/faqs/view/0689-74B8-92AC-10F2).

### Confirm which connection is in use

Keep the PC wired for this [client comparison on page 6](Steam_Link_Apple_TV_1440p.pdf#page=6). On a third-generation Apple TV, only the A2843 can run both trials. The A2737 has no Ethernet port.

1. Open **Settings › Network** on Apple TV. In the [ASUS client list](https://www.asus.com/us/support/faq/1005513/), find the online Apple TV and confirm its connection type and current IPv4 address. Ignore offline entries.
2. For the wireless run, disconnect the Apple TV’s Ethernet cable and wait for Wi-Fi to reconnect. Confirm the band. For the wired run, connect the cable and check the client list again. [Apple TV selects Ethernet automatically](https://support.apple.com/en-us/102346) when connected.
3. After each switch, use the current address in both the [route](#route-and-link-speed) and [socket](#sockets-during-the-test) checks. Restart the test and record a fresh set of counters. A socket query for the old address can miss a working connection.

## Run the first comparison

These are suggested trials. The guide includes no measurements from the installation.

1. **Fix the output.** Select 4K SDR at 60 Hz on a compatible HDMI input. Check [Sony’s model list](https://www.sony.com/electronics/support/articles/00160270) for **Content type › Game** or **Picture mode › Game**. Skip A/V sync if the control is absent.
2. **Set the receiving app.** Choose Beautiful if available, then enter 2560 × 1440, 60 fps and 40 Mbit/s. Reopen the settings to confirm the cap. [Valve’s 1.4.2 notes](https://steamcommunity.com/app/353380/discussions/7/585062631125205318/) describe automatic resolution matching only up to 1080p.
3. **Record the session.** Start with HEVC or H.264 and leave Pyrowave off. Repeat the same scene twice for three minutes each. Record the actual stream or decoder dimensions and client fps. Use a separate record for a 1080p fallback or 59.94 fps trial.
4. **Change one setting.** For recurring hitches, try 35 Mbit/s. If the baseline is clean and detail needs improvement, try 50 Mbit/s. Repeat the original run before choosing. Restore the last stable cap if performance worsens. See [controlled trials](Steam_Link_Apple_TV_1440p.pdf#page=11).

### Isolate a display or network fault

The [framing examples on page 18](Steam_Link_Apple_TV_1440p.pdf#page=18) assume one 3440 × 1440 desktop. If the BenQ already uses [Picture-by-Picture with two inputs](https://www.benq.com/en-us/support/downloads-faq/faq/pre-sales/technologies/setup-for-split-screen-on-an-ultra-wide-monitor.html), the PC can see separate 2560 × 1440 and 880 × 1440 displays. Check which one Steam captures. The 2560 × 1440 area is already 16:9, so the example’s 184-pixel bars do not apply to that area alone.

| Symptom | Next check |
|---|---|
| Part of the score or map is missing | Open **Settings › Video and Audio › Calibration › Zoom and Overscan** on Apple TV. If [Apple’s reference image](https://support.apple.com/guide/tv/calibrate-video-and-audio-atvb228b7711/tvos) fits, compare the host and streamed picture at all four corners before adjusting the Sony. |
| The sound seems late | Repeat one menu action using only the TV speakers. If the delay appears only with two sets of speakers, [Wireless Audio Sync](https://support.apple.com/guide/tv/calibrate-video-and-audio-atvb228b7711/tvos) can align HDMI and wireless playback. Test controller response separately. |
| TV briefly goes black when a format changes | [Apple’s Match Content guidance](https://support.apple.com/en-us/102277) describes this transition. For repeated signal loss or sparkles during play, run the two-minute [Check HDMI Connection test](https://support.apple.com/en-us/102339) under **Settings › Video and Audio** on a 4K TV. |
| Hitches coincide with spikes in the cyan network-time line | Follow [Valve’s network guidance](https://help.steampowered.com/en/faqs/view/3E3D-BE6B-787D-A5D2). Wire only the host first. If already wired, lower the cap for one run. Leave the game, scene and codec fixed. |
| Hitches recur at regular intervals without network spikes | If the Sony reports 59.94 Hz, compare the [59.94 fps limit](https://apps.apple.com/us/app/steam-link/id1246969117?platform=tv) with 60 fps. At those exact rates, the frame counts diverge by one about every 17 seconds. That timing alone cannot identify the fault. |
| HDR or Pyrowave is unavailable | [Valve’s 1.4.5 thread](https://steamcommunity.com/app/353380/discussions/7/573805072991074189/) explains the tvOS HDR limitation. Keep the baseline in SDR. For [Pyrowave](https://steamcommunity.com/groups/homestream/discussions/0/564794422009744473), use a separate test with Gigabit Ethernet at both ends and a supported client. Its 100–500 Mbit/s manual range excludes the 40 Mbit/s baseline. |

## Read-only host checks

Run the commands on pages 14–15 in fish 3.5 or later as the signed-in Steam user. The commands use `ip` and `ss` from `iproute2`, `lspci` from `pciutils` and `rg` from `ripgrep`. The wireless check uses `iw` if installed. The optional video check uses `vainfo` from `libva-utils`.

If the controller works in tvOS but fails in a streamed game, check whether your login can read and write a Linux input device used by Steam. This check opens no device and changes no permissions.

```fish
for node in /dev/uinput /dev/input/uinput
    if test -r "$node"; and test -w "$node"
        printf '%s is readable and writable by this login\n' "$node"
    else
        printf '%s is absent or lacks read/write access\n' "$node"
    end
end
```

Either accessible path can satisfy this check. A sandboxed Steam process can have different access. Do not grant every user write access to an input device.

## Copy the diagnostic commands

Use the four blocks in order. Replace the example IPv4 address twice, in the route and socket blocks. Keep the logs private. The commands read local state and do not change Steam, firewall or router settings.

### Host graphics and session

~~~fish
uname -r
printf 'Session: %s\n' "$XDG_SESSION_TYPE"
lspci -nnk | rg -i -A3 'VGA compatible|3D controller|Display controller'
if command -q vainfo
    vainfo 2>&1 | rg -i 'driver version|EncSlice|error|failed'
end
~~~

### Route and link speed

~~~fish
set -l atv 192.168.50.25 # Replace with the Apple TV IPv4 address.
ip -br -4 addr
ip -4 route show default
set -l route_line (ip -o -4 route get $atv || echo 'Route unavailable')
printf '%s\n' $route_line
set -l nic (printf '%s\n' $route_line | string match -rg '\bdev\s+(\S+)')
if test -n "$nic"
    if test -d /sys/class/net/$nic/phy80211
        if command -q iw
            iw dev $nic info
            iw dev $nic link
        end
    else
        rg -x '[1-9][0-9]*' /sys/class/net/$nic/speed 2>/dev/null
        or echo 'Speed unavailable'
    end
end
~~~

### Sockets during the test

~~~fish
ss -H -uanp 'sport >= :27031 and sport <= :27036'
ss -H -tanp 'sport = :27036 or sport = :27037'
set -l atv 192.168.50.25 # Replace with the Apple TV IPv4 address.
ss -H -ntup dst $atv
~~~

### Streaming logs after the test

~~~fish
set -l roots ~/.local/share/Steam ~/.steam/root ~/.steam/steam
set -l flat ~/.var/app/com.valvesoftware.Steam
set -a roots $flat/data/Steam $flat/.local/share/Steam
set -l logs (path filter -rfZ -- $roots/logs/streaming_log.txt \
    | path resolve -zZ | path sort -zuZ | string split0)
if test (count $logs) -eq 0
    echo 'No readable streaming_log.txt in the usual Steam folders.'
end
for log in $logs
    printf 'LOG %s\n' (string escape -- "$log")
    rg -in -e 'sessionstats|connect|relay|transport|resolution|fps' \
        -e 'framerate|frame.?loss|packet.?loss|drop|bitrate|error' \
        -e 'encod|decod|capture|pyrowave|av1|hevc|avc|h[.]?26[45]' \
        -- "$log" | tail -n 60
end
~~~

If the log is missing, locate the active Steam client’s data folder. Add that folder to `roots` before the log search. The [fish path commands](https://fishshell.com/docs/3.5/cmds/path.html) resolve aliases and remove duplicate paths. The script checks `logs/streaming_log.txt` under each root and prints the last 60 matching lines per file. Check timestamps against the run. A game library on another drive can have a different location from the client logs.

### Interpret the network readings

If you see `Route unavailable`, check the address in **Settings › Network** and run the lookup from the host’s normal login. An access error or an empty socket report leaves the connection type unconfirmed. Keep the firewall in place and check which interface the router lists for each device.

The [route lookup](https://man7.org/linux/man-pages/man8/ip-route.8.html) predicts the interface for a direct IPv4 connection. Read `dev` for the PC interface and `src` for its local address. The link speed belongs to the PC. The Apple TV can still be on Wi-Fi when the PC reports 1000 Mbit/s. A missing speed value leaves that speed unknown.

During play, compare `src` with the local address in a Steam row from the [peer query](https://man7.org/linux/man-pages/man8/ss.8.html). A match supports a direct connection but cannot identify which packets carry video. An empty result is inconclusive. Unconnected UDP sockets have no fixed peer, and Steam may use IPv6 or a relay.

**If measured traffic exceeds the cap**, check what the counter covers. When the route and peer agree and `$nic` holds the interface name, run `ip -s link show dev "$nic"` in the same fish session at the start and end of a timed run. Use the [Linux TX byte counter](https://docs.kernel.org/networking/statistics.html) for that interface. Discard the comparison if the route changes or the counter resets. If a command reports a permission or netlink error, mark that reading unavailable.

For example, a rise from 400,000,000 to 1,345,000,000 bytes over 180 seconds gives **42 Mbit/s**. Verify with `math '8 * (1345000000 - 400000000) / (180 * 1000000)'` in fish. The interface also carries audio and other traffic. That reading alone cannot show whether Steam exceeded a 40 Mbit/s video cap. Keep it separate from the app’s labeled bitrate and loss figures.

## Trial results

The [interpretation guide on page 12](Steam_Link_Apple_TV_1440p.pdf#page=12) explains which readings establish performance. Use the exact labels and units shown by the client. A network counter, a capture rate and an HDMI banner describe different parts of the signal path.

| Example from a 1440p60 trial | Outcome | Reason |
| --- | --- | --- |
| The TV reports 4K60. Steam Link receives 1080p60. | Needs tuning | The stream missed the resolution target. |
| The client reports 2560 × 1440. No client frame rate is available and no fault is apparent. | Not measured | Frame delivery remains unconfirmed. |
| The client sustains 2560 × 1440 at 60 fps with responsive controls and synchronized audio, without repeated drops or spikes. | Pass | Both readings and the play test meet the target. |

These examples are hypothetical. A separate 59.94 fps trial needs its own target. [Page 20](Steam_Link_Apple_TV_1440p.pdf#page=20) shows how repeating a scene can distinguish a persistent fault from an isolated hitch.

## Verify the edition

Run this command in the directory containing all four files. GNU Coreutils prints three `OK` results when the PDF, changelog and license match. Check the repository and revision before trusting a copy.

```fish
grep --extended-regexp '^[0-9a-f]{64}  ' README.md | sha256sum --check
```

```text
d646f4e68de411c272173712ff33609e7593b13a77f14b8363e79d7485f644d7  Steam_Link_Apple_TV_1440p.pdf
e2a33c471136dd388258608f9c2ec73e4d6dc5e036bbd3d6c6bcbd6db0d0a972  CHANGELOG.md
9ba9550ad48438d0836ddab3da480b3b69ffa0aac7b7878b5a0039e7ab429411  LICENSE
```

The tagged PDF uses US Letter pages and embedded fonts. The four diagnostic blocks passed syntax checks in fish 3.6.0, 4.0.2 and 4.9.3. Tests covered a denied route query, an absent log and a sample log with duplicate paths and more than 60 matches. The comparison on page 20 uses hypothetical readings. Live Steam traffic and screen-reader behavior remain untested.

| File | Purpose |
| --- | --- |
| [Steam_Link_Apple_TV_1440p.pdf](Steam_Link_Apple_TV_1440p.pdf) | R22 guide, trial results and three field examples |
| [README.md](README.md) | Setup, diagnostics and verification |
| [CHANGELOG.md](CHANGELOG.md) | Revision history and PDF digests |
| [LICENSE](LICENSE) | Creative Commons Attribution 4.0 International legal text |

## Attribution

Original text, tables, figures and layout © 2026 Ryan Musante. When sharing or adapting the guide, credit the author, link the [project](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p) and [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/), and identify changes.

The embedded IBM Plex Sans and IBM Plex Mono subsets use the [SIL Open Font License 1.1](https://raw.githubusercontent.com/IBM/plex/master/LICENSE.txt). Product names, trademarks, interface labels and third-party documentation remain subject to their owners’ terms. This guide is independent of the manufacturers and publishers.
