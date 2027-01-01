---
title: "Aether HF"
number: 5
team: "KK4ODA"
description: "An open HF modem built to do VARA HF's job (reliable ARQ for Winlink, Pat, BBS and P2P) with a published air interface. Since 0.3.0-beta.1 (16 Dec 2026) the same program also runs Aether FM for VHF/UHF, in beta."
card:
  band: "HF / VHF (FM) / UHF (FM), FM in beta"
  licence: "MIT / Apache-2.0"
  status: "Pre-production · HF stable 0.2.0, beta 0.3.0-beta.46 (HF and FM)"
  platform: "Desktop · Pi (aetherd)"
board:
  by: "KK4ODA"
  licence: "MIT / Apache"
  band: "HF / VHF (FM) / UHF (FM), FM in beta"
  on_air: "Aether only"
  host: "VARA-style"
  status: "Pre-production"
talks_vara: false
created: "2026-09-14"
created_source: "First GitHub release: channel-beta / v0.2.0-beta.2 (pre-releases), KK4ODA/aether-hf, 2026-09-14. Repo created 2026-04-07."
source:
  - name: "KK4ODA/aether-hf"
    url: "https://github.com/KK4ODA/aether-hf"
logo:
  path: "/images/2026/ham-modem-big-board/aether-logo.png"
  alt: "Aether HF modem logo"
  w: 80
  h: 80
tag: "aether"
links:
  - name: "Releases"
    url: "https://github.com/KK4ODA/aether-hf/releases"
last_updated: 2027-01-01
changelog:
  - date: 2027-01-01
    note: "Updated for 0.3.0-beta.46. Link protocol 14 (from beta.45, 1 Jan 2027) can't connect to beta.44 or older, including stable 0.2.0. Added Aether Chat and the ARSFI submission."
  - date: 2026-12-18
    note: "Updated for Aether FM (in beta from 0.3.0-beta.1, 16 Dec; latest 0.3.0-beta.14). HF is stable at 0.2.0. Winlink-via-Aether date corrected to 25 Oct 2026, per the project README."
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** Aether only. On air since 23 Sep 2026 (80/40 m); Winlink through an Aether gateway since 25 Oct 2026, RadioPost mail since 12 Nov and Winlink Express peer-to-peer since 24 Nov. **Aether FM** (VHF/UHF) has been in beta since 16 Dec 2026; one Aether can run several radios, HF and FM, at the same time.
- **Host:** OFDM · LDPC · HARQ-IR. Runs a licence check before every transmission.
- **Strength:** The first modem for RadioPost, the federated email system with no central server (see [Part 1](/ham-modem-big-board-part1-networks/)). VarAC running through Aether was demonstrated 19 Nov at 500 Hz. In the author's 15 Dec side-by-side test on 2 m simplex (about 7 miles, same radios and antennas), Aether FM moved a 50 kB file at 2.95 to 3.77 kbit/s against about 1 kbit/s for VARA FM before hand-tuning and 2.08 kbit/s after. The betas also add **Aether Chat**, a built-in chat with files, forms and net tools for HF and FM. On 26 Dec the project submitted 0.3.0-beta.26 to ARSFI under its *Winlink HF Modem Acceptance Standard*, after passing its own run of the Appendix A screen on a simulated channel; ARSFI has not tested it.
- **Watch-out:** Both ends need Aether on the same link protocol, and **the beta broke compatibility on 1 Jan 2027**: 0.3.0-beta.45 and later use link protocol 14 and can't connect to beta.44 or anything older (protocol 13), which includes the stable 0.2.0. Each side ignores the other's calls, so agree on a version with the stations you work. Aether FM is a beta that has only been on the air with a Kenwood TM-D710, a Yaesu FTM-6000 and an Icom IC-9700; handhelds, radios with a speech compressor and VOX-keyed SignaLinks haven't been tried. The FM comparison is one test by the developer, not independent.
