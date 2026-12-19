---
title: "Data2G"
number: 3
team: "Andrew Rodland · KC2G"
description: "A modern open HF modem built for speed: OFDM, QC-LDPC, hybrid ARQ and a small neural net for rate adaptation."
card:
  band: "HF"
  licence: "Artistic 2.0"
  status: "v0.6.2 · v1.0.0-beta4 in test"
  platform: "Win · macOS · Linux"
board:
  by: "KC2G"
  licence: "Artistic 2.0"
  band: "HF"
  on_air: "Data2G only"
  host: "VARA-style + KISS"
  status: "Beta · 1.0 betas"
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
links: []
last_updated: 2026-12-18
changelog:
  - date: 2026-12-18
    note: "Updated for v0.6.2 and the Data2G 1.0 betas (1.0.0-beta4), which can't talk to 0.x. Final 1.0.0 is scheduled for 27 Dec 2026."
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** Data2G only. Its own protocol, not VARA on RF.
- **Host:** VARA-compatible TNC for connected mode, plus a KISS port (for example, HF APRS). Open spec and a monitor mode.
- **Strength:** Developer-reported up to 6,400 bit/s net on a good channel. 2400 Hz at full speed, 500 Hz narrow. The 1.0 protocol (in beta since 3 Dec) aims for better reliability and speed on disturbed, auroral and NVIS paths, lower idle CPU, better VARA KISS client compatibility, a QDX-friendly constant-envelope FSK mode, and a protocol that can be extended later without breaking compatibility.
- **Watch-out:** **Data2G 0.x and 1.x are completely incompatible** and can't talk to each other, so both ends must be on the same side; v0.6.2 is the current 0.x release. The 1.0 betas have also broken with each other (beta3 can't talk to beta1/2, and beta4 changed broadcast only), and the final 1.0.0 is scheduled for 27 Dec 2026. Pairs with Ragtime (AG7EW) for chat, file transfer and voicemail.
