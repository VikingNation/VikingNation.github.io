---
title: "Data2G"
number: 2
team: "Andrew Rodland · KC2G"
description: "A modern open HF modem built for speed: OFDM, QC-LDPC, hybrid ARQ and a small neural net for rate adaptation."
card:
  band: "HF"
  licence: "Artistic 2.0"
  status: "Pre-production · v1.0.5"
  platform: "Win · macOS · Linux"
board:
  by: "KC2G"
  licence: "Artistic 2.0"
  band: "HF"
  on_air: "Data2G only"
  host: "VARA-style + KISS"
  status: "Pre-production"
talks_vara: false
created: "2026-10-23"
created_source: "First GitHub release: v0.1.0, arodland/Data2G, 2026-10-23. Repo created 2026-09-26."
source:
  - name: "arodland/Data2G"
    url: "https://github.com/arodland/Data2G"
logo:
  path: "/images/2026/ham-modem-big-board/data2g-logo.png"
  alt: "Data2G modem logo"
  w: 74
  h: 80
tag: "data2g"
links:
  - name: "Releases"
    url: "https://github.com/arodland/Data2G/releases"
  - name: "User guide"
    url: "https://github.com/arodland/Data2G/blob/master/docs/user-guide.md"
  - name: "Speed tests (by the project)"
    url: "https://github.com/arodland/Data2G/blob/master/docs/speedtests/README.md"
last_updated: 2027-01-01
changelog:
  - date: 2027-01-01
    note: "Updated for the 1.0 release (1.0.0 on 27 Dec 2026, now 1.0.5). 1.x can't talk to 0.x, which is deprecated. Net speed, gateways and links updated."
  - date: 2026-12-18
    note: "Updated for v0.6.2 and the Data2G 1.0 betas (1.0.0-beta4), which can't talk to 0.x. Final 1.0.0 is scheduled for 27 Dec 2026."
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** Data2G only. Its own protocol, not VARA on RF.
- **Host:** VARA-compatible TNC for connected mode, plus a KISS port (for example, HF APRS). Open spec and a monitor mode.
- **Strength:** Developer-reported up to 10,000 bit/s net on a good channel. 2400 Hz at full speed, 500 Hz narrow. The 1.0 protocol (released 27 Dec 2026) brings better reliability and speed on polar, tropical and disturbed NVIS paths, lower idle CPU, working broadcasts for VARA KISS clients such as VarAC, a QDX-friendly constant-envelope FSK mode, and a protocol that can be extended later without breaking compatibility. The developer expects every 1.x release to stay compatible with 1.0.0. Some Winlink gateways now offer it, including HB9AK (on 1.0.0) and HB9PC.
- **Watch-out:** **Data2G 0.x and 1.x are completely incompatible** and can't talk to each other, so both ends must be on the same side. 0.6 is now deprecated, and the developer asks everyone to move to 1.0. The README still calls it beta-quality software. Update to **1.0.5** (1 Jan 2027), especially on gateways and BBSes: before it, a station set to 500 Hz switched to 2400 Hz when a 2400 Hz station called it. One gateway (KO0OOO) dropped Data2G over PTT and scanning issues. Pairs with Ragtime (AG7EW) for chat, file transfer and voicemail.
