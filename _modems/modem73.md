---
title: "MODEM73"
number: 14
team: "RFnexus"
description: "An open software modem for any radio with 2,400 Hz of bandwidth. It decodes three families at once: OFDM for speed, ROBUST for fading HF and MFSK for weak signals."
card:
  band: "HF / VHF (FM) / UHF (FM)"
  licence: "Unlicense (public domain)"
  status: "Pre-production · v2.5.0"
  platform: "Linux · Win · Mac · Pi · Android"
board:
  by: "RFnexus"
  licence: "Unlicense"
  band: "HF / VHF (FM) / UHF (FM)"
  on_air: "MODEM73 only"
  host: "KISS"
  status: "Pre-production"
talks_vara: false
created: "2026-05-06"
created_source: "First GitHub release: v1.0.0-dev, RFnexus/modem73, 2026-05-06. Repo created 2026-01-03."
source:
  - name: "RFnexus/modem73"
    url: "https://github.com/RFnexus/modem73"
  - name: "RFnexus/modem73-win (Windows)"
    url: "https://github.com/RFnexus/modem73-win"
  - name: "RFnexus/modem73-android (Android)"
    url: "https://github.com/RFnexus/modem73-android"
logo:
  path: "/images/2026/ham-modem-big-board/modem73-logo.png"
  alt: "MODEM73 logo"
  w: 393
  h: 80
tag: "modem73"
links:
  - name: "modem73.app"
    url: "https://modem73.app"
last_updated: 2027-01-01
changelog:
  - date: 2027-01-01
    note: "Added links to the Windows and Android ports (Android 2.0.1, 6 Dec 2026). v2.5.0 is still the current release."
  - date: 2026-12-18
    note: "Status updated to v2.5.0 (released 2 Nov 2026; the card had v2.4.2). Licence shown as the Unlicense."
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** MODEM73 only. Its own waveform, not VARA on RF. SSB, AM and FM are all supported, with no flat-audio mod needed.
- **Host:** **KISS, not VARA host.** KISS over TCP 8001 plus a JSON control port on 8073. APRS clients, packet BBS, HamIRC and Reticulum drive it.
- **Strength:** OFDM from about 790 bit/s to over 17 kbit/s in 2,400 Hz (BPSK to QAM4096). ROBUST runs 149 to 1,150 bit/s for NVIS and fading paths. The receiver hears all three families at once. KM6LYW's Pi demos ran QAM16 at 3.6 kbit/s on air.
- **Watch-out:** The KISS plug is different from the VARA 8300/8301 plug most other modems use, so Winlink use is via packet/KISS. All stations must run the same version for the newest features. The Windows build is a separate, experimental fork. v2.5.0 (2 Nov 2026) added networked audio (`-d tcp:HOST:PORT`), attaching the TUI to a headless instance, AUTO framing for apps that don't use the control port, and CSMA tweaks for faster turnarounds; the developer calls it a step towards an integrated ARQ system.
