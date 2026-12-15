---
title: "hfmodem"
number: 16
team: "Saul St John · W9SSJ"
description: "A Python family of open HF software modems sharing one station: PACTOR-1/2/3/4, VARA and ARDOP for existing Winlink gateways, plus the experimental clean-sheet Sabir, Robust Packet, RTTY/SITOR-B/NAVTEX and MIL-STD/STANAG waveforms. An experimental prerelease for developers."
card:
  band: "HF"
  licence: "AGPL-3.0-only"
  status: "Prerelease · v0.9.0 (beta/alpha by mode)"
  platform: "macOS · Linux (Windows partial)"
board:
  by: "W9SSJ"
  licence: "AGPL-3.0"
  band: "HF"
  on_air: "VARA + PACTOR 1-3 + ARDOP"
  host: "8300/8301 + ARDOP + PTC + KISS"
  status: "Prerelease · v0.9.0"
talks_vara: true
in_part2_post: false
created: "2026-11-10"
created_source: "First GitHub release: v0.5.1 (pre-release), sstjohn/hfmodem, 2026-11-10; also the first PyPI upload. Repo created 2026-07-26, but versions before 0.5.0 were withdrawn and the earliest surviving commit is 0.5.0 (2026-11-10). The project's dated on-air sessions go back to August 2026."
source:
  - name: "sstjohn/hfmodem"
    url: "https://github.com/sstjohn/hfmodem"
  - name: "hfmodem on PyPI"
    url: "https://pypi.org/project/hfmodem/"
tag: "hfmodem"
links:
  - name: "hfmodem.ssj.lol (protocol guides and recorded sessions)"
    url: "https://hfmodem.ssj.lol/"
  - name: "Development status"
    url: "https://github.com/sstjohn/hfmodem/blob/main/docs/STATUS.md"
last_updated: 2026-12-14
changelog:
  - date: 2026-12-14
    note: "Added to the board."
---

- **On-air:** Several modems in one station, each named after a bird: **shrike** (PACTOR-1/2/3, the waveform published as ITU-R M.1798, plus alpha PACTOR-4), **kestrel** (VARA), **besra** (ARDOP), **sabir** (a clean-sheet protocol of its own), **lanner** (RTTY, SITOR-B and NAVTEX), **brubru** (Robust Packet) and **bateleur** (MIL-STD-188-110, STANAG 4285/4539/5066 and 2G ALE). PACTOR-1, PACTOR-3, VARA and ARDOP are beta; everything else is alpha or experimental.
- **Host:** A VARA-style TCP host (8300/8301), an ARDOP TCP host, a PACTOR PTC host on a POSIX PTY, KISS, AGWPE and Tracker hosts for Robust Packet, and a native host port for Sabir. A guided `hfmodem winlink` console downloads the gateway list, picks a gateway and runs a PACTOR-3 or VARA mail call by itself. Native Yaesu CAT (FTDX10, FT-891), Hamlib, and an offline replay station that can't transmit.
- **Strength:** Talks to **existing Winlink gateways** in their own modes. The project records dated on-air Winlink mail: VARA through K0SI and KB8AY (one message confirmed delivered to an internet address), PACTOR-3 through WS8EOC (one delivery confirmed by the operator), PACTOR-1 through KB5LZK, and ARDOP mail sent and received through WW2MI and W6IDS. It also ships offline interop kits that exchange payloads with XARA, opennmsmodem and SPEEDBIRD through generated audio.
- **Watch-out:** **An experimental prerelease for developers only**, in the project's own words. It keys a transmitter, and every interop claim is limited to the dated sessions it lists (often one message, one gateway, one path). The operator console needs macOS or Linux and Python 3.13. Only the FTDX10 and FT-891 can transmit (the X6100 is receive-only). Versions before 0.5.0 were withdrawn, and a data-loss incident cost some of the original on-air recordings.
