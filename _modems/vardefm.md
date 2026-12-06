---
title: "VardeFM"
number: 8
team: "NotePID · LB1DK"
description: "An open VARA FM alternative for VHF/UHF. Same host plug, its own waveform, built for VardeFM-to-VardeFM links."
card:
  band: "FM VHF/UHF"
  licence: "GPL-3.0* (shipped)"
  status: "0.3.2 · 16 Nov 2026"
  platform: "Host-driven"
board:
  by: "LB1DK"
  licence: "GPL-3.0*"
  band: "FM"
  on_air: "VardeFM only"
  host: "8300/8301"
  status: "0.3.2 shipped"
talks_vara: false
created: "2026-10-17"
created_source: "First GitHub release: v0.1.0, notepid/vardeFM, 2026-10-17."
source:
  - name: "notepid/vardeFM"
    url: "https://github.com/notepid/vardeFM"
tag: "vardefm"
links: []
last_updated: 2026-12-05
changelog:
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** VardeFM only. It cannot work an existing VARA FM gateway.
- **Host:** VARA FM host interface 8300/8301. Winlink, Pat and HamBBS drive it unchanged.
- **Strength:** Unaffected by VARA's January 2027 break, precisely because it never spoke VARA.
- **Watch-out:** Bench and virtual-station testing only: 14 combinations passed, with simulated frames at 12 dB and zero errors. That is *not* an on-air contact. Simulated speeds are not the same as real-world measurements.

\* The shipped 0.3.2 is GPL-3.0-or-later. Dual MIT/Apache licensing is only on the unreleased master branch.
