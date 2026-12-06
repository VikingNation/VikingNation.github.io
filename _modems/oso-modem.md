---
title: "oso-modem"
number: 12
team: "Carson Morton · VA3OSO"
description: "An open HF modem designed from published research as a VARA alternative. Its priorities, in order: the weakest signal first, then getting through noise and fading, then speed. White paper v0.1 was published 10 Nov 2026."
card:
  band: "HF"
  licence: "Apache-2.0"
  status: "Design · Simulator"
  platform: "PC simulator so far"
board:
  by: "VA3OSO"
  licence: "Apache-2.0"
  band: "HF"
  on_air: "oso-modem only"
  host: "None claimed"
  status: "Design · Simulator"
talks_vara: false
created: "2026-11-10"
created_source: "oso-modem white paper v0.1 published (va3oso.ca)"
source: []
source_note: "Not published yet. The white paper (v0.1, 2026-11-10) gives the code licence as Apache-2.0 but links to no repository or download."
tag: "oso-modem"
links:
  - name: "va3oso.ca"
    url: "https://va3oso.ca"
last_updated: 2026-12-05
changelog:
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** oso-modem only. The white paper is explicit that it does *not* interoperate with VARA.
- **Host:** No VARA host interface claimed. The design is the waveform itself, in two widths: 400 Hz and 2,000 Hz.
- **Strength:** A level ladder starting at −24 dB. Level 1 measured on the simulator at 5.23 bit/s at −23.9 dB (9 of 10 packets), and two "zero" modes reach −29.5 dB. Each level has four modes for normal, fast-fading, long-echo and crowded-band conditions.
- **Watch-out:** **Design stage.** Every figure in the white paper is theoretical until the simulator measures it. Levels 1 to 9 and the zero modes now have simulator results, but there is no shipping modem or on-air result yet. Don't quote the theoretical ladder as measured rates.
