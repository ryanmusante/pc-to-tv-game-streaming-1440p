# Steam Link on Apple TV — 1440p Remote Play Setup Guide

A setup guide for wireless 1440p Steam Remote Play from a CachyOS host, through an ASUS RT-BE92U router, to an Apple TV 4K and a Sony BRAVIA TV. It sets a baseline stream of 2560 × 1440 at 60 fps in SDR with a 40 Mbit/s cap and HEVC, falling back to H.264, and then covers router, host Steam, Apple TV, Sony TV and Steam Link app settings, codecs including Pyrowave, a test procedure, an acceptance record, troubleshooting and read-only host diagnostics in fish. It is written for one installation, adds an Apple TV model reference and Sony model groups for related hardware, and is checked against 21 published sources rather than hardware measurements.

[**Open the PDF**](Steam_Link_Apple_TV_1440p.pdf) · 14 pages · 350 KiB · US Letter · Revision R19, December 3, 2026

## At a glance

| Field | Value |
| --- | --- |
| Edition | Revision R19 (supersedes R18) |
| Date | December 3, 2026 (2026-12-03) |
| Pages | 14 |
| File | [Steam_Link_Apple_TV_1440p.pdf](Steam_Link_Apple_TV_1440p.pdf), 358,686 bytes |
| Format | PDF 1.7, tagged; declares PDF/UA-1 and passes the veraPDF 1.30.4 automated PDF/UA-1 checks |
| Language | English (en-US) |
| Author | Ryan Musante |
| License | [CC BY 4.0](LICENSE) for the author's text, tables, original figures and layout; third-party material is excluded (see [License](#license)) |

## What's inside

| Part | Pages | Summary |
| --- | --- | --- |
| Cover | 1 | Signal path from host to TV, target stream values and the revision block |
| Contents | 2 | Guide map with a one-line purpose for each section |
| How to read this guide | 2 | The basis marks used throughout: S-number source, Record, Judgment and MEASURE |
| At a glance | 3 | Starting baseline, the verification rule (a setting counts only when the Steam Link performance overlay shows it, not the menu value) and the facts that prevent false conclusions |
| 1 Quick start | 4 | Seven steps in order, from identifying the devices to filling in the acceptance record, and a definition of done |
| 2 Equipment and identification | 5 | What is on record, what still has to be read off the devices, and how to tell the Apple TV models apart |
| 3 Network and router | 6 | Router baseline that favors stable, repeatable conditions over the highest reported link rate; router capabilities; Remote Play ports and reachability |
| 4 CachyOS host: Steam | 7 | Remote Play host options in desktop Steam, game resolution and aspect ratio, capture, HDR and test discipline |
| 5 Apple TV output and Sony TV | 8 | Apple TV video settings and Sony BRAVIA game settings as layers separate from the stream, and what the TV cannot tell you |
| 6 Steam Link app on the Apple TV | 9–10 | Client settings in the Steam Link app, with version notes from 1.3.25 to 1.4.5 |
| 7 Codecs and Pyrowave | 10 | H.264, HEVC, AV1 and Pyrowave support by Apple TV generation; a conventional stream comes before experimental modes |
| 8 Test procedure | 11 | Trials A–F on one repeatable scene with the detailed performance graph on, one variable per trial |
| 9 Acceptance record | 11–12 | Checklist of 11 items to fill in with observed values, and the Pass, Needs tuning and Not measured outcomes |
| 10 Troubleshooting | 12 | Symptoms treated as hypotheses, each with a likely layer and a reversible test, and an escalation order |
| 11 Host diagnostics (fish) | 13 | Read-only commands (fish 3.5 or later) for system, session and GPU encode profiles, host links, the route to the Apple TV, Remote Play sockets and the Steam streaming log |
| 12 Sources | 14 | 21 sources with addresses, all checked December 3, 2026, and the document control note |

The PDF groups the sections into Before you start (At a glance), Set up (§1–7), Test and troubleshoot (§8–10) and Reference (§11–12).

## Scope

- Setup (on record in §2.1, to be confirmed as current): a Beelink GTR9 Pro host (Ryzen AI Max+ 395, Radeon 8060S) running CachyOS and desktop Steam, a BenQ PD3420Q host display (3440 × 1440, 21:9, 60 Hz), an ASUS RT-BE92U Wi-Fi 7 router on stock ASUS firmware, an Apple TV 4K (3rd generation) on tvOS 27 with the Steam Link app, and a Sony BRAVIA TV.
- Baseline: host on Ethernet to the router (last recorded on 6 GHz Wi-Fi); hardware encoding on in desktop Steam; Apple TV on 5 GHz on the main LAN SSID, or Ethernet if the model has a port; Apple TV output 4K SDR 60 Hz; Game mode on the TV's HDMI input; in the Steam Link app, the Beautiful preset first, then a fixed 40 Mbit/s cap; Pyrowave off until the baseline passes.
- Model coverage: the Apple TV reference covers models A1842, A2169, A2737, A2843 and A3593, and Sony settings are given by model group; the installed Apple TV variant (A2737 or A2843), its exact tvOS and Steam Link versions, and the Sony model are still to be recorded.
- Assumptions: LAN streaming on the main LAN SSID, with WPA2/WPA3 and the host firewall on and no port forwarding or DMZ; Valve does not support Remote Play on guest networks or with access-point or client isolation.
- Limits: no HDR, since Valve says the Apple TV lacks the HDR output path the Steam Link app uses; no 120 fps output, since Apple lists HDMI output up to 4K60; the host's kernel parameters, IOMMU and firmware settings are not changed as streaming fixes (§4.2).
- Diagnostics: the §11 commands are read-only and need fish 3.5 or later and ripgrep (rg) on the CachyOS host; vainfo (package libva-utils) and iw are optional, and the output can include device names, local addresses and Steam log lines.
- Currency: versions are as of December 3, 2026, when all sources were checked. On that date Steam Link 1.4.5 (October 29, 2026) was the current App Store release, tvOS 27.2.1 (November 13, 2026) the current tvOS release, the November 11 stable Steam client the latest, and the October 12 ASUS firmware the newest release for the RT-BE92U.

## Reading the PDF

- Bookmarks (33 entries) follow the section structure. Contents entries, § cross-references and S-number citations are clickable links within the PDF, and the 21 source addresses in §12 are web links.
- GitHub's in-browser PDF preview ignores links inside PDFs, so download the file to use them.
- Print on US Letter (8.5 × 11 in).
- The §9 acceptance record (page 11) is a printed checklist, not a fillable form; print it or copy its items to record observed values.

## Sources and verification

- Section 12 lists 21 sources (S01–S21) from Valve, Apple, ASUS, Sony and Beelink, each with its address; all were checked December 3, 2026, and the identifiers match R18.
- Basis marks, defined in “How to read this guide” (page 2), label settings and claims: an S-number for vendor documentation, Record for the owner's records (to be confirmed as current), Judgment for a reversible engineering recommendation that is not vendor guidance, or MEASURE for anything unknown until observed on this equipment.
- The guide is checked against published sources, not measured. It makes no claim about latency, frame pacing or throughput on this hardware, and device observations stay provisional until recorded in the §9 acceptance record.

## Trademarks

Product and company names are trademarks of their respective owners. Steam and Steam Link are trademarks of Valve Corporation. Apple TV and tvOS are trademarks, and App Store is a service mark, of Apple Inc. ASUS is a trademark of ASUSTeK Computer Inc. BRAVIA is a trademark of Sony Group Corporation or its affiliates. AMD, Ryzen and Radeon are trademarks of Advanced Micro Devices, Inc. Wi-Fi, WPA2 and WPA3 are trademarks of Wi-Fi Alliance. CachyOS is a registered European Union trademark owned by Peter Jung on behalf of the CachyOS project. Other names in the guide, such as Beelink, BenQ, MediaTek, NVIDIA, Google TV, Android TV, PlayStation, Xbox and HDMI, belong to their respective owners. This guide is an independent publication and has not been authorized, sponsored or otherwise approved by Apple Inc., Valve Corporation or the other owners named here. Names are used only to identify the products and organizations concerned; their use does not imply affiliation with or endorsement by their owners.

## License

Text, tables, original figures and layout © 2026 Ryan Musante, licensed under [CC BY 4.0](LICENSE) (Creative Commons Attribution 4.0 International).

The PDF contains no photographs, logos or other third-party images; the sources in §12 are cited and linked, not reproduced, and remain under their publishers' terms. Interface labels and messages quoted from Steam, the Steam Link app, tvOS and Sony TV menus remain under their owners' terms. Product names, logos and trademarks are not licensed. The embedded font subsets (IBM Plex Sans and IBM Plex Mono) remain under their own licenses.

Suggested attribution: “Steam Link on Apple TV — 1440p Remote Play Setup Guide” © 2026 Ryan Musante, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link the title to this repository as the source and indicate if changes were made.

## Changelog

See [CHANGELOG.md](CHANGELOG.md). Current edition: Revision R19, December 3, 2026.
