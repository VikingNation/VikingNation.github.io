---
title: "Signum"
number: 15
team: "Jeff Francis (jfrancis42)"
description: "A software P1/P2/P3 (PACTOR-1, -2 and -3 compatible) HF data modem for Linux and the Raspberry Pi. It works over the air with existing PACTOR Winlink gateways and hardware, and adds GQTor, an experimental Signum-to-Signum high-speed mode."
card:
  band: "HF"
  licence: "GPL-3.0"
  status: "Shipping · v2.7.1 (GQTor alpha)"
  platform: "Linux · Raspberry Pi 4+"
board:
  by: "Jeff Francis"
  licence: "GPL-3.0"
  band: "HF"
  on_air: "P1/P2/P3 (PACTOR) + GQTor"
  host: "Serial (WA8DED) + 8300/8301 + ARDOP"
  status: "Shipping · v2.7.1"
talks_vara: false
in_part2_post: false
created: "2026-11-27"
created_source: "First GitHub release: v1.0.2, jfrancis42/signum, 2026-11-27. Repo created and first commit 2026-11-26."
source:
  - name: "jfrancis42/signum"
    url: "https://github.com/jfrancis42/signum"
tag: "signum"
links:
  - name: "User guide"
    url: "https://github.com/jfrancis42/signum/blob/main/docs/md/README.md"
  - name: "Releases"
    url: "https://github.com/jfrancis42/signum/releases"
  - name: "atmos (HF channel simulator)"
    url: "https://github.com/jfrancis42/atmos"
last_updated: 2026-12-18
changelog:
  - date: 2026-12-18
    note: "Status updated to v2.7.1 (18 Dec 2026). Releases 2.2.0 to 2.7.1 are mostly GQTor speed and sensitivity work, much of it on the simulator only."
  - date: 2026-12-11
    note: "Added to the board."
---

- **On-air:** **P1, P2 and P3** (the project's names for PACTOR-1, -2 and -3) at every speed level, with compression and memory ARQ. It works with Winlink gateways listed for those modes, with SCS reference hardware and with other Signums. When both ends are Signum, they can step up to **GQTor**: OFDM with LDPC coding from BPSK to 256-QAM, down to an M-FSK weak-signal floor. GQTor is alpha and **off by default**.
- **Host:** A virtual serial port with the classic terminal commands and WA8DED/CRC host mode (Pat's `pactor` driver), a **VARA-style 8300/8301** interface and an **ARDOP** interface (8515/8516). Both TCP interfaces let Pat *answer* calls, which its `pactor` driver can't. There's also a browser front panel, a terminal UI, telnet, a JSON WebSocket API, Prometheus metrics and an optional 3.5" LCD panel for a Pi.
- **Strength:** A software modem that talks to the existing PACTOR side of Winlink. The project reports P3 links to a Winlink gateway and about 3.1 kbit/s on a clean P3 link. One-step set-up (with a settings backup) for the IC-7300, FT-891 + Digirig and FT-817/818 + Digirig. On a 6 m bench test (two radios a few feet apart, real over-the-air), GQTor moved about 21,000 to 44,000 characters a minute on the strong path.
- **Watch-out:** **Timing is critical**: a reply off by ±2 ms can fail the link. You need hardware RTS/DTR or CI-V keying (not VOX), and only three radios are tested. A Pi 4 needs a heat sink and fan and runs within a few percent of its CPU limit. GQTor hasn't yet been tested over a real HF path, and its waveform may change between versions while it's in alpha. The 8300/8301 plug is VARA's *host* interface only: Signum can't talk to VARA stations on the air. Optional encryption (built only with a configure flag) is for non-amateur use only. It's illegal on the ham bands.
