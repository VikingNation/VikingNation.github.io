---
title: "Mercury"
number: 2
team: "Rhizomatica · HERMES"
description: "A fully open HF modem sponsored by ARDC. It uses FreeDV OFDM with adaptive ARQ (DATAC4 / 3 / 1) and was built for the HERMES project."
card:
  band: "HF"
  licence: "GPL-3.0"
  status: "Shipping"
  platform: "Linux · Win · Pi · iOS"
board:
  by: "Rhizomatica"
  licence: "GPL-3.0"
  band: "HF"
  on_air: "Mercury only"
  host: "VARA-style"
  status: "Shipping"
talks_vara: false
created: "2023-06-22"
created_source: "First GitHub release: 0.1 (pre-release), Rhizomatica/mercury, 2023-06-22. Repo created 2022-12-07."
source:
  - name: "Rhizomatica/mercury"
    url: "https://github.com/Rhizomatica/mercury"
logo:
  path: "/images/2026/ham-modem-big-board/mercury-logo.png"
  alt: "Mercury modem logo"
  w: 121
  h: 80
tag: "mercury"
links:
  - name: "mercury.hermes.radio"
    url: "https://mercury.hermes.radio"
last_updated: 2026-12-05
changelog:
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** Mercury only. Mercury is being tested as a Winlink RMS modem. K3JSJ is working on a proxy to provide interworking with VarAC.
- **Host:** VARA-compatible TCP, so Winlink clients drive it unchanged. Bandwidths 500 / 2300 / 2750 Hz.
- **Strength:** The established open path. About 31 bit/s to 3.9 kbit/s. Mercury gateways can be found with RMS Radar and the Winlink service-code search.
- **Watch-out:** K3JSJ has noticed that its TNC/KISS interface is not yet 100% VARA host-compatible with Winlink and VarAC. Mercury also refuses connections across version groups by design (see [Mercury: pin your version](#mercury-pin-your-version) below).

## Mercury: pin your version

Mercury only connects inside its version group. A refusal across groups is by design, so record the exact build on both ends.

| Version | Connects with |
|---|---|
| 1.9.17 and earlier | each other |
| 1.9.18 | itself only |
| 1.9.19 | itself only |
| 1.9.20 to 1.9.24 | each other |
| **1.9.25 and 1.9.26** | **each other (pin this pair)** |

Post-1.9.26 development builds refuse 1.9.26 and older. In 1.9.26, DRIVELEVEL now actually lowers TX level, so check your output power if your host software sends it.
