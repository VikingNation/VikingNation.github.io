---
title: "Venus_digimode"
number: 18
team: "DF4IAH (espero)"
description: "An open HF software modem for Winlink, offered as a free alternative to VARA HF and Mercury. It has its own waveform and runs as a console program on macOS, Linux and Windows. Not yet proven between two radios."
card:
  band: "HF"
  licence: "MIT"
  status: "Development · V3.21, not yet on the air"
  platform: "macOS (Apple Silicon) · Debian 13 · Windows x64"
board:
  by: "DF4IAH"
  licence: "MIT"
  band: "HF"
  on_air: "Venus only"
  host: "VARA-style + KISS"
  status: "Development"
talks_vara: false
in_part2_post: false
created: "2026-11-08"
created_source: "Date the project was registered on SourceForge (venus-digimode), 2026-11-08. The project's version history doesn't date its first release."
source:
  - name: "Venus_digimode code (SourceForge)"
    url: "https://sourceforge.net/p/venus-digimode/code/"
tag: "venus"
links:
  - name: "Project page (SourceForge)"
    url: "https://sourceforge.net/projects/venus-digimode/"
  - name: "Downloads and documentation"
    url: "https://sourceforge.net/projects/venus-digimode/files/"
  - name: "venus-digimode.sourceforge.io"
    url: "https://venus-digimode.sourceforge.io"
last_updated: 2027-01-01
changelog:
  - date: 2027-01-01
    note: "Added to the board at V3.21 (31 Dec 2026)."
---

- **On-air:** Venus only. It uses its own waveform (MFSK and 3-DPSK on carriers 23.4375 Hz apart), so it can't work a VARA or Mercury station. Bandwidths 500 / 2300 / 2650 Hz.
- **Host:** VARA-style TCP on 8300/8301, plus KISS over TCP with profiles for HERMES and Reticulum. The project reports passing tests with VarAC (chat and VMail) and with Winlink Express peer-to-peer mail. PTT by Hamlib, DXLab Commander or VOX.
- **Strength:** MIT-licensed and documented in unusual detail, including the RF protocol, design decisions, test results and open issues.
- **Watch-out:** The project's own notes say testing between two radios on the air is still open; the results so far come mostly from audio loopback. With RMS Trimode, Venus started and connected, but logging in to the Winlink CMS timed out and no mail went through. The Windows version was tested under CrossOver on a Mac, not on a native Windows PC.
