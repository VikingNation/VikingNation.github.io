---
title: "Signum"
number: 16
team: "Jeff Francis · N0GQ"
description: "A software P1/P2/P3 (PACTOR-1, -2 and -3 compatible) HF data modem for Linux and the Raspberry Pi. It works over the air with existing PACTOR Winlink gateways and hardware, and adds GQTor, an experimental Signum-to-Signum high-speed mode."
card:
  band: "HF"
  licence: "GPL-3.0"
  status: "Development · v2.10.0 (3.0.0-pre6 in test, GQTor alpha)"
  platform: "Linux · Raspberry Pi 4+"
board:
  by: "Jeff Francis"
  licence: "GPL-3.0"
  band: "HF"
  on_air: "P1/P2/P3 (PACTOR) + GQTor"
  host: "Serial (WA8DED) + 8300/8301 + ARDOP"
  status: "Development"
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
last_updated: 2027-01-01
changelog:
  - date: 2027-01-01
    note: "Updated for v2.10.0 (20 Dec 2026) and the 3.0.0 pre-releases (pre6, 30 Dec), which add messaging and routing over any modem. Encryption is now built in, off by default."
  - date: 2026-12-18
    note: "Status updated to v2.7.1 (18 Dec 2026). Releases 2.2.0 to 2.7.1 are mostly GQTor speed and sensitivity work, much of it on the simulator only."
  - date: 2026-12-11
    note: "Added to the board."
---

- **On-air:** **P1, P2 and P3** (the project's names for PACTOR-1, -2 and -3) at every speed level, with compression and memory ARQ. It works with Winlink gateways listed for those modes, with SCS reference hardware and with other Signums. When both ends are Signum, they can step up to **GQTor**: OFDM with LDPC coding from BPSK to 256-QAM, down to an M-FSK weak-signal floor. GQTor is alpha and **off by default**.
- **Host:** A virtual serial port with the classic terminal commands and WA8DED/CRC host mode (Pat's `pactor` driver), a **VARA-style 8300/8301** interface and an **ARDOP** interface (8515/8516). Both TCP interfaces let Pat *answer* calls, which its `pactor` driver can't. There's also a browser front panel, a terminal UI, telnet, a JSON WebSocket API, Prometheus metrics and an optional 3.5" LCD panel for a Pi.
- **Strength:** A software modem that talks to the existing PACTOR side of Winlink. The project reports P3 links to a Winlink gateway and about 3.1 kbit/s on a clean P3 link. One-step set-up (with a settings backup) for the IC-7300, FT-891 + Digirig and FT-817/818 + Digirig. On a 6 m bench test (two radios a few feet apart, real over-the-air), GQTor moved about 21,000 to 44,000 characters a minute on the strong path. The 3.0 pre-releases add store-and-forward messages, mail, files and routing between Signum stations, which can also run over other modems such as XARA, Mercury, Data2G, ARDOP and packet TNCs (tested over a loopback, not yet over a radio).
- **Watch-out:** **Timing is critical**: a reply off by ±2 ms can fail the link. You need hardware RTS/DTR or CI-V keying (not VOX), and only three radios are tested. A Pi 4 needs a heat sink and fan and runs within a few percent of its CPU limit. GQTor hasn't yet been tested over a real HF path, and its waveform may change between versions while it's in alpha. The 8300/8301 plug is VARA's *host* interface only: Signum can't talk to VARA stations on the air. Most of 3.0's network features have only run on one computer or a local network, not across the air. Two Signums could lock up on PACTOR-3 in 2.10.0 and the earlier 3.0 pre-releases; 3.0.0-pre6 fixes it. Encryption is built in since 3.0.0-pre5 but off until you switch it on. It's for non-amateur use only and illegal on the ham bands.
