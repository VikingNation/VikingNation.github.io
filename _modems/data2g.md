---
title: "Data2G"
number: 3
team: "Andrew Rodland · KC2G"
description: "A modern open HF modem built for speed: OFDM, QC-LDPC, hybrid ARQ and a small neural net for rate adaptation."
card:
  band: "HF"
  licence: "Artistic 2.0"
  status: "Beta · v0.6.x"
  platform: "Win · macOS · Linux"
board:
  by: "KC2G"
  licence: "Artistic 2.0"
  band: "HF"
  on_air: "Data2G only"
  host: "VARA-style + KISS"
  status: "Beta"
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
last_updated: 2026-12-05
changelog:
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** Data2G only. Its own protocol, not VARA on RF.
- **Host:** VARA-compatible TNC for connected mode, plus a KISS port (for example, HF APRS). Open spec and a monitor mode.
- **Strength:** Developer-reported up to 6,400 bit/s net on a good channel. 2400 Hz at full speed, 500 Hz narrow.
- **Watch-out:** The protocol is still stabilizing in beta. Pairs with Ragtime (AG7EW) for chat, file transfer and voicemail.
