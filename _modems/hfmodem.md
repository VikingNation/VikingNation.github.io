---
title: "hfmodem"
number: 17
team: "Saul St John · W9SSJ"
description: "A Python family of open HF software modems sharing one station: PACTOR-1/2/3/4, VARA and ARDOP for existing Winlink gateways, plus the experimental clean-sheet Sabir, Robust Packet, RTTY/SITOR-B/NAVTEX and MIL-STD/STANAG waveforms. An experimental prerelease for developers."
card:
  band: "HF"
  licence: "AGPL-3.0-only"
  status: "Development · experimental prerelease v0.10.5"
  platform: "macOS · Linux · Windows (experimental)"
board:
  by: "W9SSJ"
  licence: "AGPL-3.0"
  band: "HF"
  on_air: "VARA + PACTOR + ARDOP + others"
  host: "8300/8301 + ARDOP + PTC + KISS"
  status: "Development"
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
  - name: "On-air compatibility by mode and version"
    url: "https://github.com/sstjohn/hfmodem/blob/main/docs/COMPATIBILITY.md"
  - name: "Development status"
    url: "https://github.com/sstjohn/hfmodem/blob/main/docs/STATUS.md"
last_updated: 2027-01-01
changelog:
  - date: 2027-01-01
    note: "Updated for v0.10.5 (31 Dec 2026): adds Data2G, Mercury, Aether HF and ARDOP Burst, PACTOR-4 is now beta, any Hamlib radio works, and Windows is supported experimentally."
  - date: 2026-12-14
    note: "Added to the board."
---

- **On-air:** Several modems in one station, each named after a bird: **shrike** (PACTOR-1/2/3, the waveform published as ITU-R M.1798, plus PACTOR-4), **kestrel** (VARA), **besra** (ARDOP and ARDOP Burst), **goshawk** (Data2G 1.x), **osprey** (Mercury 1.9.28 and 1.9.29), **kite** (Aether HF), **sabir** (a clean-sheet protocol of its own), **lanner** (RTTY, SITOR-B and NAVTEX), **brubru** (Robust Packet) and **bateleur** (MIL-STD-188-110, STANAG 4285/4539/5066 and 2G ALE). There are also FT8, WSPR, JS8, MODEM73, open-hf-2800, FreeDV voice and CW. PACTOR-1, -3 and -4, VARA, ARDOP, Data2G and Aether HF are beta (WSPR and OHFD beacons too); everything else is alpha or experimental.
- **Host:** A VARA-style TCP host (8300/8301), an ARDOP TCP host, a PACTOR PTC host on a POSIX PTY, KISS, AGWPE and Tracker hosts for Robust Packet, and a native host port for Sabir. `hfmodem mail` reads and sends Winlink and RadioPost mail from one mailbox (`hfmodem winlink` is deprecated). Any radio that Hamlib controls, and an offline replay station that can't transmit.
- **Strength:** Talks to **existing Winlink gateways** in their own modes. The project records dated on-air Winlink mail: VARA through K0SI and KB8AY (one message confirmed delivered to an internet address), PACTOR-3 through WS8EOC (one delivery confirmed by the operator), PACTOR-1 through KB5LZK, and ARDOP mail sent and received through WW2MI and W6IDS. It also ships offline interop kits that exchange payloads with XARA, opennmsmodem and SPEEDBIRD through generated audio.
- **Watch-out:** **An experimental prerelease for developers only**, in the project's own words. It keys a transmitter, and every interop claim is limited to the dated sessions it lists (often one message, one gateway, one path). It needs Python 3.13, and Windows support is experimental. It speaks Aether's link protocol 13 (as of its 30 Dec compatibility list), so it can't work Aether stations on 0.3.0-beta.45 or later. Versions before 0.5.0 were withdrawn, and a data-loss incident cost some of the original on-air recordings.
