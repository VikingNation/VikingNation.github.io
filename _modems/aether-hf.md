---
title: "Aether HF"
number: 4
team: "KK4ODA"
description: "An open HF modem built to do VARA HF's job (reliable ARQ for Winlink, Pat, BBS and P2P) with a published air interface."
card:
  band: "HF"
  licence: "MIT / Apache-2.0"
  status: "Beta · On air"
  platform: "Desktop · Pi (aetherd)"
board:
  by: "KK4ODA"
  licence: "MIT / Apache"
  band: "HF"
  on_air: "Aether only"
  host: "VARA-style"
  status: "Beta · On air"
talks_vara: false
created: "2026-09-14"
created_source: "First GitHub release: channel-beta / v0.2.0-beta.2 (pre-releases), KK4ODA/aether-hf, 2026-09-14. Repo created 2026-04-07."
source:
  - name: "KK4ODA/aether-hf"
    url: "https://github.com/KK4ODA/aether-hf"
logo:
  path: "/images/2026/ham-modem-big-board/aether-logo.png"
  alt: "Aether HF modem logo"
  w: 80
  h: 80
tag: "aether"
links: []
last_updated: 2026-12-05
changelog:
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** Aether only. On air since 23 Sep 2026 (80/40 m); Winlink via Aether since 6 Nov 2026.
- **Host:** OFDM · LDPC · HARQ-IR. Runs a licence check before every transmission.
- **Strength:** The first modem for RadioPost, the federated email system with no central server (see [Part 1](/ham-modem-big-board-part1-networks/)). VarAC running through Aether was demonstrated 19 Nov at 500 Hz.
- **Watch-out:** Both ends need Aether on the same link protocol (protocol 13 at the time of this snapshot).
