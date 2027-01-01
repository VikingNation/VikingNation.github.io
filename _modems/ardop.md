---
title: "ARDOP"
number: 4
team: "Rick Muething · KN6KB (original) · ARSFI / Winlink"
description: "The Amateur Radio Digital Open Protocol: Winlink's free soundcard ARQ modem for HF, VHF and UHF, with an open published specification. The original ARDOP_Win runs on Windows; ardopcf and ARSFI's new ARDOP_CPP bring it to Linux and macOS."
card:
  band: "HF / VHF (FM) / UHF (FM)"
  licence: "Varies by implementation (see below)"
  status: "Production · ARDOP_CPP 1.0.0-beta.6 in beta"
  platform: "Win (ARDOP_Win) · Win · Mac · Linux · Pi (ARDOP_CPP)"
board:
  by: "KN6KB / ARSFI"
  licence: "Varies (see page)"
  band: "HF / VHF (FM) / UHF (FM)"
  on_air: "ARDOP"
  host: "ARDOP TCP (8515/8516)"
  status: "Production"
talks_vara: false
in_part2_post: false
created: "2015-07-01"
created_source: "Earliest dated public ARDOP document: ARDOP_Overview_20150701.pdf (KN6KB), carried in pflarue/ardop docs/refs. ARDOP_Win publishes no release history. Specification revision 2017-11-27."
source:
  - name: "ARSFI/ARDOP_CPP (cross-platform port of ARDOP_Win)"
    url: "https://github.com/ARSFI/ARDOP_CPP"
  - name: "pflarue/ardop (ardopcf)"
    url: "https://github.com/pflarue/ardop"
  - name: "g8bpq/ardop (ardopc)"
    url: "https://github.com/g8bpq/ardop"
source_note: "ARDOP_Win, the original Windows TNC, is closed source and ships with Winlink's downloads. ARDOP_CPP is PolyForm Noncommercial 1.0.0 from 1.0.0-beta.6 (earlier betas MIT); ardopcf is MIT."
tag: "ardop"
links:
  - name: "ARDOP specification (2017-11-27)"
    url: "https://github.com/pflarue/ardop/blob/master/docs/refs/ARDOP_Specification_20171127.pdf"
  - name: "ARDOP_CPP releases (GitHub)"
    url: "https://github.com/ARSFI/ARDOP_CPP/releases"
  - name: "Winlink downloads"
    url: "https://downloads.winlink.org"
last_updated: 2027-01-01
changelog:
  - date: 2027-01-01
    note: "Band updated to HF / VHF (FM) / UHF (FM). ARDOP_CPP is still at 1.0.0-beta.6. Removed the Winlink download link, which now holds ARDOP2 (Burst Mode) instead; ARDOP_CPP is on GitHub. Burst Mode note updated."
  - date: 2026-12-14
    note: "Added to the board, including the ARDOP_CPP beta announced by VA3ZTF on the Winlink Programs group."
---

- **On-air:** ARDOP (called *legacy ARDOP* now that Burst Mode exists): an adaptive ARQ protocol with 200, 500, 1000 and 2000 Hz widths on 1 to 8 carriers, using 4FSK, 4PSK, 8PSK and 16QAM with Reed-Solomon coding. Every frame gets its own ACK or NAK. All the implementations below are meant to interoperate on the air.
- **Host:** The ARDOP TCP host interface, command port **8515** and data port **8516** by default. Winlink Express, Pat, MacWinlink and RMS Trimode drive it. Not the VARA 8300/8301 plug.
- **Strength:** An open, published protocol that's been part of Winlink for years, with several implementations: KN6KB's original **ARDOP_Win** (Windows), John Wiseman G8BPQ's **ardopc**, Peter LaRue AI7YN's **ardopcf** (Linux/Windows), and now **ARDOP_CPP**, ARSFI's C++ port of ARDOP_Win 1.0.2.9, announced in beta by Jeremy VA3ZTF. It runs on Windows 10/11 (64-bit, with a script that lets Winlink Express start it in place of ARDOP_Win, and one to switch back), macOS 13.3 or later (Apple silicon or Intel), Linux x86_64 (window or headless) and 64-bit Arm such as the Raspberry Pi (headless only). ARDOP_CPP reports frame-for-frame agreement with ARDOP_Win, and tested interop with ardopcf, Pat and ARDOP_Win in Winlink Express through a channel simulator. Its few changes from ARDOP_Win include defaulting to 2000MAX (not 500MAX) when no bandwidth is saved, always reporting a PINGACK to the host, and releasing PTT if the sound card or the program stalls.
- **Watch-out:** Much slower than the newer OFDM modems (about 1.1 kbit/s net on the W4PHS/VA3ZTF hardware simulator bench). **ardopcf development has stopped** (AI7YN). ARDOP_CPP is still in beta and its Windows and Linux packages aren't signed yet. It has **no CAT rig control** (leave that to the host program; serial RTS/DTR PTT and VOX work), and Linux needs glibc 2.38 or newer (Ubuntu 24.04, Debian 13 or later), so **Raspberry Pi OS Bookworm is too old**. The announcement calls it MIT-licensed, but from beta 6 the repository is **PolyForm Noncommercial** (free for amateur use; commercial use needs ARSFI's permission). **ARDOP_CPP is not ARDOP 2**: classic modes only, with no Burst Mode or LDPC. The port with Burst Mode is a separate field-test program, **ARDOP2**, for macOS and Linux, and Winlink's ARDOP download folder now holds ARDOP2 only, so get ARDOP_CPP from GitHub. For the new high-speed link, see [ARDOP Burst Mode]({{ '/modems/ardop-burst/' | relative_url }}).
