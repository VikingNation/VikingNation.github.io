---
title: "SBP · SPEEDBIRD"
number: 10
team: "Speedbird Foundation"
description: "One Python stack, many waveforms. SBP is its own modem and spec, and the same framework runs other protocols as modes."
card:
  band: "HF (+ modes)"
  licence: "MIT"
  status: "Alpha · On air"
  platform: "Linux · Win · Mac · Pi"
board:
  by: "Speedbird Fdn."
  licence: "MIT"
  band: "HF + modes"
  on_air: "SBP + hosted modes"
  host: "Own TNC port"
  status: "Alpha · On air"
talks_vara: false
logo:
  path: "/images/2026/ham-modem-big-board/speedbird-logo.png"
  alt: "SPEEDBIRD logo"
  w: 202
  h: 46
tag: "speedbird"
links:
  - name: "speedbird.io/about"
    url: "https://speedbird.io/about"
last_updated: 2026-12-05
changelog:
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** SBP plus hosted modes: VARA HF, ARDOP, Mercury, ALE, D-STAR D-RATS and PACTOR-I.
- **Host:** One TNC port. It talks to radios directly over IQ, CAT and PTT, with no virtual sound cards.
- **Strength:** Its VARA HF mode is a Python port of MIT-licensed xara, with no VARA code. SBP, VARA and ARDOP have been reported on air.
- **Watch-out:** Mercury's wider modes connect but aren't reliable yet (first on-air tests 21 Nov 2026, 500 Hz both ways).
