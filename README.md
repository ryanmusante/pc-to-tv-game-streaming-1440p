# Steam Link on Apple TV — 1440p Remote Play Setup Guide

Stream from a CachyOS PC to a Sony BRAVIA using Steam Link on an Apple TV 4K and an ASUS RT-BE92U. The guide walks through pairing, setting up a 16:9 game on an ultrawide host and reading stream evidence from a live session. Its first trial requests **2560 × 1440 at 60 fps in SDR with a 40 Mbit/s cap**. Record each available stream measurement with its original label. The worksheet identifies the observations needed to verify this target.

**Revision R21 · December 6, 2026 · 17 US Letter pages.** [Open the setup guide](Steam_Link_Apple_TV_1440p.pdf)

## Start here

- **First setup.** Follow the seven steps on page 4. Wire the host to the router where possible. Use the main 5 GHz LAN for the third-generation Apple TV. The A2843 variant can also use Ethernet.
- **Already connected.** Start on page 3. Check the requested resolution and cap in Steam Link, the labeled stream size and client frame rate where reported, and the HDMI format in tvOS or on the Sony input. Record host capture separately.
- **Tuning picture quality or stutter.** Run the repeatable scene on page 11 and print or copy the session record on page 12. Keep the conventional HEVC or H.264 result as a reference when evaluating another setting.
- **Investigating the host.** Use pages 14–15 to look up the direct IPv4 route to the Apple TV and compare it with available live peer or Steam log evidence. Run the read-only commands in fish 3.5 or later on the CachyOS host.

## Guide contents

| Pages | Section | What you can do |
| --- | --- | --- |
| 1–3 | Signal path, contents and baseline | Follow a frame from the game to the Sony input. Find the evidence for the game, stream and display settings. |
| 4–5 | First connection and equipment | Install Steam Link and pair a supported controller and the host. Identify five Apple TV 4K model numbers and the network options for each. Compare the current equipment with the dated installation record. |
| 6–7 | Home LAN and Steam host | Inspect the predicted direct route with Ethernet and Wi-Fi both available. Check local discovery, hardware encoding, aspect ratio and capture mode. |
| 8–9 | Apple TV, Sony and Steam Link | Choose a compatible SDR HDMI format and the Sony model’s low-latency setting. Apply the app preset, cap, frame limit and performance graph. Inspect tvOS-specific release notes. |
| 10 | Codecs and Pyrowave | Compare H.264 and HEVC at the same cap. Check AV1 and Pyrowave claims against the Apple TV generation. Set up a separate wired Pyrowave experiment on eligible hardware. |
| 11–12 | Trials and acceptance | Work through the baseline and conditional trials. Record the time window, requested settings, observed delivery, frame and packet loss with units, control feel and rollback setting on one page. |
| 13 | Troubleshooting | Investigate ten symptoms, including discovery failures, capture problems, network spikes, blank HDMI output and controller lag. |
| 14–15 | Host diagnostics | Inspect the session and VA-API profiles, the interface selected by the IPv4 route lookup, UDP and TCP sockets, and native or Flatpak streaming logs. |
| 16–17 | Sources and license | Open 28 numbered technical references. Find the edition, attribution, project and license in the standalone PDF. |

## Installation and evidence

The owner’s reference system uses a Beelink GTR9 Pro with a Ryzen AI Max+ 395 and Radeon 8060S, a 3440 × 1440 BenQ PD3420Q, an ASUS RT-BE92U, a third-generation Apple TV 4K and a Sony BRAVIA. The earlier host Wi-Fi observation and router firmware reading are dated on page 5. Read the installed Apple TV variant, app and firmware builds, Sony model and current link before interpreting a trial.

The source list identifies manufacturer specifications, Valve developer statements, dated release notes and command documentation. S27 is a historical community log example. Match field names to the installed Steam build. The 40 Mbit/s cap, test durations and acceptance procedure are engineering starting points. This edition includes no hardware session measurements. Page 12 has space for the observations needed to establish a passing configuration on a specific installation.

The diagnostic blocks use `ip` and `ss` from `iproute2`, `lspci` from `pciutils`, and `rg` from `ripgrep`. The optional Wi-Fi check uses `iw`. The optional VA-API check uses `vainfo` from `libva-utils`. Output may identify local devices, SSIDs and addresses.

## Reading and verification

Download the PDF and open it in a viewer with internal-link support. Use the linked contents on page 2, the bookmark panel, section references or S-number citations. Each S-number opens a bibliography entry. Select its web address to read the source. Page 12 is a printable worksheet with separate spaces for host capture, client delivery and loss measurements. The diagrams and tables are vector content, and the fonts are embedded.

The final PDF is tagged, uses English (en-US) and passed the veraPDF 1.30.4 automated PDF/UA-1 profile. All 17 pages were rendered for visual review. The four diagnostic blocks extracted from the PDF passed syntax checks in fish 3.5.1, 3.6.0 and 4.9.3. Route, link-speed, socket and log-selection behavior was exercised with local test data.

To verify the PDF after extracting the archive, run this command in the directory containing the four files. GNU Coreutils prints the PDF filename followed by `OK` when it matches this release.

```fish
printf '%s  %s\n' '0ab32bae0fbfe57afdf3d7672ae35d7f46dddf93f820236c5d4ea449ce0de931' 'Steam_Link_Apple_TV_1440p.pdf' | sha256sum --check
```

## Files in this edition

| File | Purpose |
| --- | --- |
| [Steam_Link_Apple_TV_1440p.pdf](Steam_Link_Apple_TV_1440p.pdf) | R21 guide and printable session record, 163,341 bytes. |
| [README.md](README.md) | Reading guide, scope, file inventory and verification. |
| [CHANGELOG.md](CHANGELOG.md) | Release history and changes since R20. |
| [LICENSE](LICENSE) | Creative Commons Attribution 4.0 International legal text. |

## Attribution and license

Original text, tables, figures and layout © 2026 Ryan Musante, licensed under Creative Commons Attribution 4.0 International. When sharing or adapting the guide, credit the author, link the project and license, and identify changes. [Project](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

The embedded IBM Plex Sans and IBM Plex Mono font subsets are licensed under the SIL Open Font License 1.1. Product names and trademarks belong to their owners. Third-party documentation and interface labels retain their respective terms. This is an independent guide. [IBM Plex license](https://raw.githubusercontent.com/IBM/plex/master/LICENSE.txt)
