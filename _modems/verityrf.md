---
title: "VerityRF"
number: 9
team: "Independent project"
description: "An open soundcard modem that implements VARA HF and FM on the air, plus **verityrf-observer**, which decodes other stations' VARA sessions."
card:
  band: "HF / VHF (FM) / UHF (FM)"
  licence: "GPL-3.0+"
  status: "Development · simulator tested"
  platform: "Linux · Win · Android"
board:
  by: "Independent"
  licence: "GPL-3.0+"
  band: "HF / VHF (FM) / UHF (FM)"
  on_air: "VARA"
  host: "8300/8301 + KISS"
  status: "Development"
talks_vara: true
created: "2026-11-04"
created_from_domain: true
created_source: "Domain verityrf.com registered 2026-11-04 (Verisign RDAP, registrar NameCheap). No release history exists: the source tarball has no git history and every file carries one placeholder timestamp."
source:
  - name: "verityrf-source.tar.gz"
    url: "https://modem.verityrf.com/latest/verityrf-source.tar.gz"
source_note: "Source download only; no public repository or release history."
logo:
  path: "/images/2026/ham-modem-big-board/verityrf-logo.png"
  alt: "VerityRF logo"
  w: 80
  h: 77
tag: "verityrf"
links:
  - name: "verityrf.com"
    url: "https://verityrf.com"
last_updated: 2026-12-05
changelog:
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** **VARA, true compatibility** (project claim, sim-tested).
- **Host:** 8300/8301, KISS on 8100. HF 500 / 2300 / 2750 Hz; FM narrow/wide.
- **Strength:** Byte-for-byte delivery checks against VARA HF 4.9.3 and FM 4.4.3 in paired runs.
- **Watch-out:** Testing was on *simulated* channels, not on-air reports. The project itself steers new HF users to Mercury and recommends against VARA, including its own VARA implementation.
