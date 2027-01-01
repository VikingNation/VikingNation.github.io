---
title: "SBP · SPEEDBIRD"
number: 13
team: "Speedbird Foundation"
description: "One Python stack, many waveforms. SBP is its own modem and spec, and the same framework runs other protocols as modes."
card:
  band: "HF / VHF (FM) / UHF (FM)"
  licence: "MIT"
  status: "Development · alpha, on the air"
  platform: "Linux · Win · Mac · Pi"
board:
  by: "Speedbird Fdn."
  licence: "MIT"
  band: "HF / VHF (FM) / UHF (FM)"
  on_air: "VARA HF + SBP"
  host: "Own TNC port"
  status: "Development"
talks_vara: true
created: "2026-11-16"
created_from_source: true
created_source: "Earliest file date in the SPEEDBIRD-EXP 0.1.19 source zip (core speedbird library, 2026-11-16). sbp/versions.py dates the SBP baseline to before 2026-11-18."
source:
  - name: "Source downloads"
    url: "https://speedbird.io/downloads/"
  - name: "Source code guide"
    url: "https://speedbird.io/docs/speedbird-express-source/"
source_note: "No public repository; source is published as a zip with each SPEEDBIRD-EXP release."
logo:
  path: "/images/2026/ham-modem-big-board/speedbird-logo.png"
  alt: "SPEEDBIRD logo"
  w: 202
  h: 46
tag: "speedbird"
links:
  - name: "speedbird.io/about"
    url: "https://speedbird.io/about"
last_updated: 2026-12-06
changelog:
  - date: 2026-12-06
    note: "On-air talks to changed to VARA HF + SBP; band changed to HF / VHF / UHF (SBP baseline is OFDM HF/VHF/UHF per its source code)."
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** SBP plus hosted modes: VARA HF, ARDOP, Mercury, ALE, D-STAR D-RATS and PACTOR-I.
- **Host:** One TNC port. It talks to radios directly over IQ, CAT and PTT, with no virtual sound cards.
- **Strength:** Its VARA HF mode is a Python port of MIT-licensed xara, with no VARA code. SBP, VARA and ARDOP have been reported on air.
- **Watch-out:** Mercury's wider modes connect but aren't reliable yet (first on-air tests 21 Nov 2026, 500 Hz both ways).
