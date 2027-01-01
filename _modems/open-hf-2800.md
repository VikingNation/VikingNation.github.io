---
title: "open-hf-2800"
number: 7
team: "Jason Milldrum · NT7S"
description: "An open (MIT) HF data modem built from scratch for the FCC's 2.8 kHz bandwidth limit. A single-carrier UW-SC-FDE + APSK waveform keeps peak-to-average power low on ordinary 100 W Class AB SSB rigs, with gears from 10.5 kbit/s burst down to 80 bit/s in 500 Hz."
card:
  band: "HF"
  licence: "MIT"
  status: "Pre-production · v0.7.1-beta.4"
  platform: "Win · Linux · Mac · Pi"
board:
  by: "NT7S"
  licence: "MIT"
  band: "HF"
  on_air: "open-hf-2800 only"
  host: "8300/8301 + KISS"
  status: "Pre-production"
talks_vara: false
in_part2_post: false
created: "2026-12-09"
created_source: "First GitHub release: v0.4.0-beta.1 (pre-release), NT7S/open-hf-2800, 2026-12-09. Repo created and first commit 2026-12-01."
source:
  - name: "NT7S/open-hf-2800"
    url: "https://github.com/NT7S/open-hf-2800"
tag: "open-hf-2800"
links:
  - name: "Interactive DSP Sandbox"
    url: "https://nt7s.github.io/open-hf-2800/"
  - name: "Over-the-air specification"
    url: "https://github.com/NT7S/open-hf-2800/tree/main/spec"
  - name: "Releases"
    url: "https://github.com/NT7S/open-hf-2800/releases"
last_updated: 2027-01-01
changelog:
  - date: 2027-01-01
    note: "Status updated to v0.7.1-beta.4 (1 Jan 2027). Added the OHFD weak-signal mode, the published specification and the first Winlink gateway; compatibility note updated."
  - date: 2026-12-18
    note: "Status updated to v0.6.0-beta.1 (18 Dec 2026), which the project says stays over-the-air compatible with v0.4.0-beta.x stations."
  - date: 2026-12-11
    note: "Added to the board."
---

- **On-air:** open-hf-2800 only. Its own waveform: Unique-Word Single-Carrier FDE with APSK constellations, not OFDM and not VARA. An adaptive gearbox with IR-HARQ runs from `G7` (10,500 bit/s PHY burst, 128-APSK, about 6.5 to 7.5 kbit/s sustained) down to `G0` (80 bit/s in 500 Hz), plus 500 Hz narrow gears. No clock sync needed. Since 0.6.0 it also has **OHFD**, an 8-FSK beacon and telemetry mode for very weak signals (about −22 to −28 dB SNR).
- **Host:** A VARA HF-compatible TCP shim on **8300/8301** for Pat / Winlink peer-to-peer, optional KISS-over-TCP on 8100, and a JSON control port. The native Rust daemon (`ohf-modemd`) runs headless as a systemd service; the `ohf-gui` desktop app adds a GPU waterfall, chat and resumable file transfer, Auto-CQ, ADIF logging and a QSL card studio.
- **Strength:** The project published bench measurements of its Part 97 compliance on an IC-7300 and IC-705 across 160 m to 10 m: a 26 dB bandwidth of 2,592 to 2,696 Hz against the 2,800 Hz limit, and spurious emissions far below −43 dBc. A built-in `TX CHECK` reads your EVM back from the other station, so you can tell whether your transmitter is clean without a spectrum analyzer. The over-the-air specification is published with test vectors. There's also a browser sandbox you can try before installing.
- **Watch-out:** Beta, and the project is asking for on-air testers. The 8300/8301 plug lets Pat drive it, but the other station must also run open-hf-2800, so existing VARA gateways can't work you. HB9AK is one Winlink gateway that now offers open-hf-2800. The Raspberry Pi build hasn't yet been field-tested on real Pi hardware. Releases are coming very quickly (0.6.0 on 20 Dec, then more than 20 betas by 1 Jan), so keep both ends on compatible versions; the project says v0.7.1-beta.4 links are still over-the-air compatible with v0.4.x and v0.5.x, but v0.7.0-beta.6 changed some OHFD message formats (balloon, weather, self-spot, position and control). Windows and macOS builds are unsigned.
