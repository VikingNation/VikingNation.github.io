---
title: "opennmsmodem"
number: 7
team: "No More Secrets group"
description: "A from-scratch C11 implementation of VARA HF and FM. Linux only and Pi-first (Pi Zero to Pi 5), with no GUI in the modem itself."
card:
  band: "HF / FM"
  licence: "MIT"
  status: "0.1.5 · 1 Dec 2026"
  platform: "Linux · Raspberry Pi"
board:
  by: "No More Secrets"
  licence: "MIT"
  band: "HF / FM"
  on_air: "VARA"
  host: "8300/8301 + KISS"
  status: "Bench-tested"
talks_vara: true
tag: "opennmsmodem"
links: []
last_updated: 2026-12-05
changelog:
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** **VARA, true compatibility** (project claim): HF 4.9.0 to 4.9.3, FM 4.4.0 to 4.4.3.
- **Host:** 8300/8301, KISS on 8100. Drops onto gateway and go-box Pis.
- **Strength:** Validated against real VARA on an automated bench. Spec PDFs were published 21 Nov 2026.
- **Watch-out:** A bench/lab claim at this stage; on-air reports are still to come. Encrypted (AES) VARA links are refused by design. Developed by an anonymous group that has not revealed its members' identities.
