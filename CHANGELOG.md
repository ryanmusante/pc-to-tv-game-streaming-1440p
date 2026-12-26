# Changelog

All notable changes to this project are documented in this file.

This changelog follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
Numbered revisions (`R18`–`R23`) identify editions of the 20-page Steam Link setup guide.

## [Unreleased]

## [R23] - 2026-12-25

### Added

- Added bibliography sources **S29** ([Steam Client Update, December 16, 2026](https://steamcommunity.com/games/593110/announcements/detail/678517573151623453) — faster Remote Play connect and improved 16:9 *Match Client* resolution matching) and **S30** ([Steam Client Update, December 22, 2026](https://steamcommunity.com/games/593110/announcements/detail/760708993051002419) — Linux Flatpak Vulkan crash fix).
- Documented [`ry-install`](https://github.com/ryanmusante/ry-install) (`v7.312.0`) `/etc/nftables.conf` default-drop inbound LAN discovery behavior (`UDP 27031–27036`, `TCP 27036–27037`), [`ry-verify`](https://github.com/ryanmusante/ry-verify) drift rules and `ipv6.disable=1` interaction on the Beelink GTR9 Pro ([page 6](Steam_Link_Apple_TV_1440p.pdf#page=6)).
- Added KDE Plasma 6 Wayland PipeWire `dmabuf: 0` software RGB-to-YUV fallback diagnostics, `SteamRT3` runtime `VAAPI` vs. `libx264` log tokens, Radeon 8060S (`gfx1151`) VCN resize stability rationale, `/sys/module/uinput` + built-in kernel checks and [`keychron-udev`](https://github.com/ryanmusante/keychron-udev) / [`joystick-ignore-check`](https://github.com/ryanmusante/joystick-ignore-check) controller Slot-1 cross-references ([pages 7, 14–15](Steam_Link_Apple_TV_1440p.pdf#page=7)).
- Added ASUS RT-BE92U `3.0.0.6.102_40497` Traditional QoS `mm/slub.c` kernel-panic and IoT *Set AP Isolated* wired-to-Wi-Fi bridge caveats ([pages 6, 13](Steam_Link_Apple_TV_1440p.pdf#page=6)), Sony BRAVIA **HDMI Signal Format › Enhanced format** verification ([page 8](Steam_Link_Apple_TV_1440p.pdf#page=8)), explicit `21.5:9` vs. `16:9` diagram badges ([page 3](Steam_Link_Apple_TV_1440p.pdf#page=3)), `PDF 1.7` **PDF/UA-1 (ISO 14289-1)** declaration and a verified companion-project index in [`README.md`](README.md).

### Changed

- Updated Apple security release records (`S20`) to **[tvOS 27.3.1](https://support.apple.com/en-us/150289)** (December 21, 2026) for second-generation and newer Apple TV 4K models (`tvOS 26.6.1` retained for first-generation `A1842`) and updated `fish` verification notes (`S25`) through **`fish 4.10.0`** (December 21, 2026).
- Rebuilt [`Steam_Link_Apple_TV_1440p.pdf`](Steam_Link_Apple_TV_1440p.pdf) with **WeasyPrint 70.0** (`pdf/ua-1`, remediating `CVE-2026-55073`) and `qpdf --linearize --force-version=1.7`, enforcing strict `H1` → `H2` → `H3` heading hierarchy (ISO 14289-1 Clause 7.4.2), explicit `<th scope="col">` on every `<Table>` (Clause 7.5), semantic `<ol>` lists for Contents and Bibliography, decimal `/PageLabels` (`1`–`20`), WCAG 2.2 AA/AAA text and `>= 3.0:1` SC 1.4.11 non-text border contrast, `20/20` `/Tabs /S` order, accessible `/Link` `/Contents` descriptions (Clause 7.18.5) and synchronized `2026-12-25` Info/XMP timestamps.
- Unified `$atv` into a single session variable (`set -g atv`) across host route and socket checks, parenthesized `ss(8)` port filters, guarded `count $roots` before `path filter` and standardized all [`README.md`](README.md) code blocks on triple-backtick fences.

### Fixed

- Removed the truncated sentence fragment (`"Check the"`) in §4.2 on [page 7](Steam_Link_Apple_TV_1440p.pdf#page=7), replaced ASCII `>` menu separators with typographic `›` (`U+203A`) on [page 18](Steam_Link_Apple_TV_1440p.pdf#page=18), stripped trailing anchor whitespace on [page 20](Steam_Link_Apple_TV_1440p.pdf#page=20), removed a duplicate space on [page 12](Steam_Link_Apple_TV_1440p.pdf#page=12) and preserved clean kicker reading order on copied PDF text.
- Guarded the `fish` IPv4 route lookup with `if command -q ip` and single-line route extraction (`$raw_route[1]`, `!= lo`) so hosts missing `iproute2` or querying loopback/multipath routes never collapse command substitutions.

### Removed

- Removed duplicate manual `$atv` placeholder edits across §§11.2–11.3, mixed `~~~` tilde fences in [`README.md`](README.md) and inapplicable NVIDIA host-capture clutter from the Radeon `gfx1151` table on [page 7](Steam_Link_Apple_TV_1440p.pdf#page=7).

## [R22.1] - 2026-12-17

### Fixed

- Placed the last three contents entries and five explanatory notes before the page footers in copied text. Marked running titles and page numbers as headers and footers and removed a duplicate empty tag from the results table.

## [R22-trial-results] - 2026-12-16

### Changed

- Revised the quick start to identify the Ethernet requirement and point to the trial criteria. Set the text on [page 12](Steam_Link_Apple_TV_1440p.pdf#page=12) to copy in row order.
- Replaced the blank session record on [page 12](Steam_Link_Apple_TV_1440p.pdf#page=12) with 13 interpretation notes and a worked example of a 1080p stream displayed at 4K. Updated cover shortcuts and the worked comparison on [page 20](Steam_Link_Apple_TV_1440p.pdf#page=20).
- Added a visible fallback for a failed IPv4 route lookup on [page 14](Steam_Link_Apple_TV_1440p.pdf#page=14).
- Distinguished the 6 GHz security setting from the third-generation Apple TV’s 5 GHz trial and clarified why interface TX bytes can exceed the configured video bitrate.

## [R22-expanded] - 2026-12-16

### Added

- Extended the guide to 20 pages with field examples for [picture framing](Steam_Link_Apple_TV_1440p.pdf#page=18), [controller and audio delay](Steam_Link_Apple_TV_1440p.pdf#page=19) and [comparing bitrate caps](Steam_Link_Apple_TV_1440p.pdf#page=20).
- Added a 59.94 fps timing example and [display checks](README.md#isolate-a-display-or-network-fault) for the BenQ PD3420Q’s uneven two-input PBP mode.

### Changed

- Separated installed software observations from Apple, ASUS and Valve release records and extended SHA-256 verification to the changelog and license.

### Fixed

- Restored host Wi-Fi channel width notes and clarified Linux NIC speed readings, empty peer queries and duplicate Steam log symlinks.

## [R22] - 2026-12-15

### Added

- Added four copyable `fish` diagnostic blocks, navigation shortcuts and identifier-redaction guidance.

### Changed

- Distinguished tvOS 27.3 for second-generation and newer Apple TV 4K models from first-generation tvOS 26.6.1 and the App Store tvOS 15 minimum.

### Fixed

- Prioritized measured shortfalls over missing readings and kept 1080p60 fallback scores separate.

## [R21] - 2026-12-06

### Added

- Added app installation, controller pairing, performance graph controls, live IPv4 peer checks, 28 bibliography entries and eight 2026 tvOS Steam Link release notes.

### Changed

- Recorded measurement stage, units, time window, framing and HDMI refresh; expanded log searches for paths with spaces.

### Fixed

- Separated route predictions from observed peers and host capture from client delivery; restricted counter subtraction to one uninterrupted session.

## [R20] - 2026-12-06

### Added

- Expanded the guide from 14 to 17 pages with a display diagram, pairing steps, sources S22–S25 and CC BY 4.0 attribution.

### Changed

- Separated requested bitrate, observed stream dimensions and HDMI output; qualified AV1, HDR and Pyrowave by Apple TV generation.

### Fixed

- Checked the direct route to the Apple TV, distinguished Valve’s port lists, deduplicated native/Flatpak logs and updated Sony Game mode paths.

## [R19] - 2026-12-03

### Added

- Packaged the guide, `README.md`, `CHANGELOG.md` and CC BY 4.0 `LICENSE` on 2026-12-04.

### Changed

- Retained S01–S21 and recorded Steam Link 1.4.5, tvOS 27.2.1, the November 11 Steam client and the October 12 RT-BE92U firmware.

## [R18] - 2026-12-03

### Notes

- R19 identifies R18 as its immediate predecessor; no earlier granular change list survives in repository history.

## Archived PDF checksums

Use the [current verification instructions](README.md#verify-the-edition) for Revision R23. These SHA-256 digests identify earlier released PDFs.

| Revision | Pages | Bytes | SHA-256 |
| --- | ---: | ---: | --- |
| R22.1 (2026-12-17) | 20 | 211,704 | `d646f4e68de411c272173712ff33609e7593b13a77f14b8363e79d7485f644d7` |
| Original R22 (2026-12-15) | 17 | 228,848 | `3d1a2928c9203a1fc3f2ef0b81040aa4a391d795823f42afd648e4f9572f1580` |
| R21 (2026-12-06) | 17 | 163,341 | `0ab32bae0fbfe57afdf3d7672ae35d7f46dddf93f820236c5d4ea449ce0de931` |
| R20 (2026-12-06) | 17 | 155,519 | `1e1a6e42a6ce9a94f6beebaa4e4d5debdfb46514d48087beae89663e037fc216` |
| R19 (2026-12-03) | 14 | 358,686 | `8191683e2a1f46cdc0671f5949662cab5ab20d0c754385d09ce98c8ee019cd1b` |

[Unreleased]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/commits/main
[R23]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/main/Steam_Link_Apple_TV_1440p.pdf
[R22.1]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/e6e25c9b016a865c5ab9232d4a74d53a6c734c9f/Steam_Link_Apple_TV_1440p.pdf
[R22-trial-results]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/e6e25c9b016a865c5ab9232d4a74d53a6c734c9f/CHANGELOG.md
[R22-expanded]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/e6e25c9b016a865c5ab9232d4a74d53a6c734c9f/CHANGELOG.md
[R22]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/e6e25c9b016a865c5ab9232d4a74d53a6c734c9f/CHANGELOG.md
[R21]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/4a02b07ccbaf30c873ca81d42e758fd4643c3167/Steam_Link_Apple_TV_1440p.pdf
[R20]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/4a02b07ccbaf30c873ca81d42e758fd4643c3167/CHANGELOG.md
[R19]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/5356d2b50330e5dcfc39277c229a13829322306f/Steam_Link_Apple_TV_1440p.pdf
[R18]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/5356d2b50330e5dcfc39277c229a13829322306f/CHANGELOG.md
