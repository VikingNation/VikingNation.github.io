---
title: "VardeFM"
number: 11
team: "NotePID · LB1DK"
description: "An open VARA FM alternative for VHF/UHF. Same host plug, its own waveform, built for VardeFM-to-VardeFM links."
card:
  band: "VHF (FM) / UHF (FM)"
  licence: "MIT OR Apache-2.0"
  status: "Development · 0.3.3 (6 Dec 2026), bench tested"
  platform: "Host-driven"
board:
  by: "LB1DK"
  licence: "MIT / Apache-2.0"
  band: "VHF (FM) / UHF (FM)"
  on_air: "VardeFM only"
  host: "8300/8301"
  status: "Development"
talks_vara: false
created: "2026-10-17"
created_source: "First GitHub release: v0.1.0, notepid/vardeFM, 2026-10-17."
source:
  - name: "notepid/vardeFM"
    url: "https://github.com/notepid/vardeFM"
tag: "vardefm"
links: []
last_updated: 2026-12-18
changelog:
  - date: 2026-12-18
    note: "Updated for 0.3.3 (6 Dec 2026), the first release under MIT OR Apache-2.0 (0.3.2 and earlier were GPL-3.0-or-later)."
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** VardeFM only. It cannot work an existing VARA FM gateway.
- **Host:** VARA FM host interface 8300/8301. Winlink, Pat and HamBBS drive it unchanged.
- **Strength:** Unaffected by VARA's January 2027 break, precisely because it never spoke VARA.
- **Watch-out:** Bench and virtual-station testing only: 14 combinations passed, with simulated frames at 12 dB and zero errors. That is *not* an on-air contact. Simulated speeds are not the same as real-world measurements.

Licence: from **0.3.3** (6 Dec 2026) VardeFM is MIT OR Apache-2.0. Versions 0.3.2 and earlier were released under GPL-3.0-or-later.

0.3.3 also added an embeddable engine for iOS, packaging (man page, systemd unit, desktop entry), better 16QAM/64QAM decoding, CTCSS tones kept out of burst detection, and PTT release on SIGTERM.
