---
title: "Halcyon"
number: 12
team: "josevega2004-gif"
description: "An independent open HF modem with no code from any other modem. OFDM + LDPC with per-frame adaptive coding in a 2.75 kHz channel."
card:
  band: "HF"
  licence: "GPL-3.0+"
  status: "Development · not yet on the air"
  platform: "C++17 · Python console"
board:
  by: "josevega2004-gif"
  licence: "GPL-3.0+"
  band: "HF"
  on_air: "Halcyon only"
  host: "8300/8301"
  status: "Development"
talks_vara: false
created: "2026-11-04"
created_source: "No GitHub releases or tags. First commit: josevega2004-gif/Halcyon-modem, 2026-11-04."
source:
  - name: "josevega2004-gif/Halcyon-modem"
    url: "https://github.com/josevega2004-gif/Halcyon-modem"
tag: "halcyon"
links: []
last_updated: 2026-12-05
changelog:
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** Halcyon only. 2.75 kHz wide plus a 500 Hz ladder; the slowest rung is 8.8 bit/s.
- **Host:** Pat/VarAC command set on 8300/8301 (host compatible, not on-air compatible). Hamlib/CAT and Hermes Lite 2 support.
- **Strength:** Sized to the FCC 2.8 kHz limit on 160 to 10 m. Its published figures are its own reproducible measurements.
- **Watch-out:** Working code, but on-air testing is still needed. It claims no equivalence with any other modem.
