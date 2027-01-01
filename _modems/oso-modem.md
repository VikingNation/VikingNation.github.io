---
title: "oso-modem"
number: 15
team: "Carson Morton · VA3OSO"
description: "An open HF modem that aims for near-WSPR weak-signal levels, adapts as the band changes, and speeds up when conditions allow. It now comes in two bandwidths, OSO 500 (weakest signal first) and OSO 2000 (speed first). White paper v0.1 was published 10 Nov 2026."
card:
  band: "HF"
  licence: "Apache-2.0"
  status: "Development · simulator and cable tested"
  platform: "Windows · Python 3.13"
board:
  by: "VA3OSO"
  licence: "Apache-2.0"
  band: "HF"
  on_air: "oso-modem only"
  host: "8300/8301 (Winlink version)"
  status: "Development"
talks_vara: false
created: "2026-11-10"
created_source: "oso-modem white paper v0.1 published (va3oso.ca)"
source: []
source_note: "Not linked yet. The project page gives the licence as Apache-2.0 and says OSO 500 and OSO 2000 each have their own repository, but it links to neither."
tag: "oso-modem"
links:
  - name: "OSO modem project page"
    url: "https://va3oso.ca/oso-modem/"
last_updated: 2027-01-01
changelog:
  - date: 2027-01-01
    note: "Rewritten for the new OSO 500 and OSO 2000 designs, now tested over a sound-card cable and with Winlink Express. Link updated to the project page."
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** oso-modem only. It does *not* interoperate with VARA. Stations set to different bandwidths link at 500 Hz.
- **Host:** A Winlink version takes VARA HF's commands on **8300/8301**, and Winlink Express runs it as a *Vara HF P2P* session. Versions without VARA's commands are planned.
- **Strength:** **OSO 500** has ten speeds from 1,000 down to 1.95 bit/s, needing +8.5 to −23.8 dB. **OSO 2000** has fifteen, from 5,600 bit/s at +21.5 dB down to the same 1.95 bit/s. The modem picks the speed, and between its normal and fast-fading modes, by itself. Between two Windows computers joined by sound-card cable, Winlink Express 1.8.6.0 passed an 8,000-byte attachment each way in 3 min 13 s.
- **Watch-out:** **Not yet tested through a radio**, or with a Winlink gateway. The signal levels are simulated, and the throughput of a whole link is well below the top speed: in the project's simulation, OSO 2000 averaged about 2,560 bit/s for a 40,000-byte message at 24 dB. The weakest speeds are slow: 1,000 bytes at −23 dB took 1 h 14 min.
