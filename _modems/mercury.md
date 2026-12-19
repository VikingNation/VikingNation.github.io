---
title: "Mercury"
number: 2
team: "Rhizomatica · HERMES"
description: "A fully open HF modem sponsored by ARDC. It uses FreeDV OFDM with adaptive ARQ (DATAC4 / 3 / 1) and was built for the HERMES project."
card:
  band: "HF"
  licence: "GPL-3.0"
  status: "Shipping · v1.9.28"
  platform: "Linux · Win · Mac · Pi · iOS"
board:
  by: "Rhizomatica"
  licence: "GPL-3.0"
  band: "HF"
  on_air: "Mercury only"
  host: "VARA-style"
  status: "Shipping · v1.9.28"
talks_vara: false
created: "2023-06-22"
created_source: "First GitHub release: 0.1 (pre-release), Rhizomatica/mercury, 2023-06-22. Repo created 2022-12-07."
source:
  - name: "Rhizomatica/mercury"
    url: "https://github.com/Rhizomatica/mercury"
logo:
  path: "/images/2026/ham-modem-big-board/mercury-logo.png"
  alt: "Mercury modem logo"
  w: 121
  h: 80
tag: "mercury"
links:
  - name: "mercury.hermes.radio"
    url: "https://mercury.hermes.radio"
last_updated: 2026-12-18
changelog:
  - date: 2026-12-18
    note: "Updated for 1.9.27 and 1.9.28, which each break on-air compatibility: 1.9.27 refuses 1.9.26 and older, and 1.9.28 (the 2.0 connect handshake) refuses 1.9.21 to 1.9.27. Version table updated."
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** Mercury only. Mercury is being tested as a Winlink RMS modem. K3JSJ is working on a proxy to provide interworking with VarAC.
- **Host:** VARA-compatible TCP, so Winlink clients drive it unchanged. Bandwidths 500 / 2300 / 2750 Hz.
- **Strength:** The established open path. About 31 bit/s to 3.9 kbit/s. 1.9.27 added a faster rung (PSK3): on air, a UUCP transfer took 0.64 of 1.9.26's time on the project's field link. 1.9.28 added Raspberry Pi GPIO PTT and an optional gateway beacon. Mercury gateways can be found with RMS Radar and the Winlink service-code search.
- **Watch-out:** K3JSJ has noticed that its TNC/KISS interface is not yet 100% VARA host-compatible with Winlink and VarAC. Mercury also refuses connections across version groups by design, and **both new releases broke it again**: 1.9.27 refuses 1.9.26 and older, and 1.9.28 refuses 1.9.21 to 1.9.27, including 1.9.27. Upgrade every station you talk to at once, gateways first (see [Mercury: pin your version](#mercury-pin-your-version) below).

## Mercury: pin your version

Mercury only connects inside its version group. A refusal across groups is by design, so record the exact build on both ends.

| Version | Connects with |
|---|---|
| 1.9.17 and earlier | each other |
| 1.9.18 | itself only |
| 1.9.19 | itself only |
| 1.9.20 to 1.9.24 | each other |
| 1.9.25 and 1.9.26 | each other |
| 1.9.27 | itself only |
| **1.9.28** | **itself only (current release; see the 1.9.20 caveat below)** |

**1.9.27 doesn't connect to 1.9.26 or any older version, in either direction.** Rung 2 is a new mode (PSK3), so mixed pairs refuse each other, and the log names both protocol versions. The project says to upgrade every station you talk to at once, starting with the gateways. Broadcast (KISS, port 8100) has no handshake and still works between 1.9.26 and 1.9.27 both ways.

Before upgrading to 1.9.27: on macOS the settings move to `~/Library/Application Support/mercury`; stations that call scanning gateways should set `call_mfsk500 = false`; JNOS users should raise `vara timeout connection` to 180 s or more. 1.9.27 also adds optional encryption, **off by default**; check your licence before turning it on, because amateur rules forbid encryption in many countries. In 1.9.26, DRIVELEVEL started actually lowering TX level, so check your output power if your host software sends it.

**1.9.28 breaks again, though its release notes don't say so.** It includes the 2.0 connect handshake (pull request #719), which resets Mercury's connect version to 0. So 1.9.28 refuses 1.9.21 to 1.9.27, in both directions, *including 1.9.27*. The one exception is 1.9.20, which also sends version 0 and can't be told apart: the two may connect and then run different rate ladders, so don't pair 1.9.28 with 1.9.20. The project's README still describes only the 1.9.27 rule. (Source: `datalink_arq/arq_protocol.h` at v1.9.28, where `ARQ_CONNECT_MINOR` is 0.)
