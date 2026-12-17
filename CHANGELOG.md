# Changelog

This changelog follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
The Steam Link guide uses numbered revisions. The expanded R22 keeps the original page references.

## Reading order - 2026-12-17

### Fixed

- Placed the last three contents entries and five explanatory notes before the page footers in copied text. Marked the running titles and page numbers as headers and footers. Removed a duplicate empty tag from the results table.

## R22 trial results and diagnostics - 2026-12-16

### Changed

- Revised the quick start to identify the Ethernet requirement and point to the trial criteria. Set the text on page 12 to copy in row order.
- Replaced the blank session record on [page 12](Steam_Link_Apple_TV_1440p.pdf#page=12) with 13 interpretation notes and an example of a 1080p stream displayed at 4K. Updated the shortcuts and the worked comparison on page 20.
- Added a visible fallback for a failed IPv4 route lookup on [page 14](Steam_Link_Apple_TV_1440p.pdf#page=14).
- Distinguished the 6 GHz security setting from the third-generation Apple TV’s 5 GHz trial.
- Clarified when to refresh the client address and why total interface traffic can exceed the configured video bitrate.
- Checked the diagnostic blocks on three fish versions. Kept the worked examples separate from observations of the owner’s equipment.

## [R22 expanded guide](Steam_Link_Apple_TV_1440p.pdf) - 2026-12-16

### Added

- Extended the guide to 20 pages with examples for [picture framing](Steam_Link_Apple_TV_1440p.pdf#page=18), [controller and audio delay](Steam_Link_Apple_TV_1440p.pdf#page=19) and [comparing bitrate caps](Steam_Link_Apple_TV_1440p.pdf#page=20).
- Added a 59.94 fps timing example and [display checks](README.md#isolate-a-display-or-network-fault) for the BenQ’s two-input mode.
- Explained how [host traffic](README.md#interpret-the-network-readings) can exceed the configured stream bitrate.

### Changed

- Separated installed software from Apple, ASUS and Valve release records.
- Updated the [wired and wireless comparison](README.md#confirm-which-connection-is-in-use) to recheck the Apple TV address after each switch.
- Extended package verification to the changelog and license.

### Fixed

- Restored host Wi-Fi channel width to the session record. Clarified which link the Linux speed reading describes and how to interpret empty peer results and duplicate logs.

## R22 - 2026-12-15

### Added

- Added four copyable diagnostic blocks, a session record and examples for trusted pairing, two wireless hops, controller access and frame loss.
- Added navigation shortcuts and guidance on removing identifiers from diagnostic output.

### Changed

- Distinguished the tvOS 27.3 release for second-generation and newer Apple TV 4K models from the first-generation release and the App Store minimum of tvOS 15.
- Specified the initial preset, codec and Pyrowave setting. Restored the check for recurring drops and timing spikes.

### Fixed

- Gave measured failures priority over missing readings. Kept 1080p fallback scores separate.
- Restored capture and framing fields. Clarified Steam log paths and handled missing or invalid host speed readings.

## [R21](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/4a02b07ccbaf30c873ca81d42e758fd4643c3167/Steam_Link_Apple_TV_1440p.pdf) - 2026-12-06

### Added

- Added app installation, controller pairing, performance graph controls and live IPv4 peer checks.
- Extended the bibliography to 28 sources and listed the changes in eight tvOS Steam Link releases.

### Changed

- Recorded measurement stage, units, time window, framing and HDMI refresh. Expanded log searches to handle spaces and line breaks in paths.

### Fixed

- Separated route predictions from observed peers and host capture from client delivery. Limited counter subtraction to one uninterrupted session.
- Corrected table headers, code tags and contents reading order.

## R20 - 2026-12-06

### Added

- Expanded the guide from 14 to 17 pages with a display diagram, pairing instructions, a printable session record, sources S22–S25 and CC BY 4.0 attribution.

### Changed

- Separated requested bitrate, observed stream dimensions and HDMI output. Recorded codec and capture changes for each trial.
- Qualified AV1, HDR and refresh-rate guidance by model and software version. Kept experimental Pyrowave outside the conventional 40 Mbit/s comparison.

### Fixed

- Checked the route to the Apple TV, distinguished Valve’s port lists and removed duplicate native and Flatpak log results.
- Corrected Sony Game mode instructions for Google TV and Android TV.

## [R19](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/5356d2b50330e5dcfc39277c229a13829322306f/Steam_Link_Apple_TV_1440p.pdf) - 2026-12-03

### Added

- Packaged the guide, README, changelog and CC BY 4.0 license on 2026-12-04.

### Changed

- Retained S01–S21 and recorded Steam Link 1.4.5, tvOS 27.2.1, the November 11 Steam client and the October 12 RT-BE92U firmware. Hardware measurements remained pending.

## R18 - 2026-12-03

R19 identifies R18 as its predecessor. No earlier change details survive in the supplied history.

## Archived PDF checksums

Use the [current verification instructions](README.md#verify-the-edition) for the expanded guide. These SHA-256 values identify earlier PDFs.

| Revision | Pages | Bytes | SHA-256 |
| --- | ---: | ---: | --- |
| Original R22 | 17 | 228,848 | `3d1a2928c9203a1fc3f2ef0b81040aa4a391d795823f42afd648e4f9572f1580` |
| R21 | 17 | 163,341 | `0ab32bae0fbfe57afdf3d7672ae35d7f46dddf93f820236c5d4ea449ce0de931` |
| R20 | 17 | 155,519 | `1e1a6e42a6ce9a94f6beebaa4e4d5debdfb46514d48087beae89663e037fc216` |
| R19 | 14 | 358,686 | `8191683e2a1f46cdc0671f5949662cab5ab20d0c754385d09ce98c8ee019cd1b` |
