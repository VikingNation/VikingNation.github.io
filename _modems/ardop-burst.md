---
title: "ARDOP Burst Mode"
number: 3
team: "Phil Sherrod · W4PHS · Winlink Development Team"
description: "A new high-speed data link built into the ARDOP TNC: OFDM with up to 101 carriers in 2400 Hz, QPSK to 256QAM, LDPC soft decoding and long 15-second transmissions with word-level retries. It starts from an ordinary ARDOP connect and falls back to legacy ARDOP when the other station can't do Burst."
card:
  band: "HF / VHF (FM) / UHF (FM)"
  licence: "Closed source for now (ARDOP2: PolyForm Noncommercial; source to be published)"
  status: "Pre-production · public beta, still in field test"
  platform: "Win (ARDOP_Win) · Mac · Linux · Pi (ARDOP2)"
board:
  by: "W4PHS / Winlink"
  licence: "Closed (source planned)"
  band: "HF / VHF (FM) / UHF (FM)"
  on_air: "Burst + legacy ARDOP"
  host: "ARDOP TCP (8515/8516)"
  status: "Pre-production"
talks_vara: false
in_part2_post: false
created: "2026-12-14"
created_source: "Winlink announcement: ARDOP-Burst released in the Winlink beta updates on 2026-12-14. The first Technical Description (Phil Sherrod W4PHS) is dated 2026-12-13."
source: []
source_note: "Not yet published. ARDOP2's README says its source will be published once ARDOP_Win 1.9 is stable, and the technical description says ARDOP will be released as open source after testing."
tag: "ardop-burst"
links:
  - name: "ARDOP Burst Mode Technical Description (PDF)"
    url: "https://philsherrod.com/Winlink/ARDOP_Burst_Mode_Technical_Description.pdf"
  - name: "Winlink announcement"
    url: "https://winlink.org/content/ardop_burst_now_available_winlink_beta_updates"
  - name: "ARDOP2 downloads for macOS and Linux (Winlink)"
    url: "https://downloads.winlink.org/User%20Programs/ARDOP/"
last_updated: 2027-01-01
changelog:
  - date: 2027-01-01
    note: "Now a public beta: in the Winlink beta updates since 14 Dec 2026, with ARDOP2 field-test packages for macOS and Linux (latest 630, 31 Dec). Created date changed to the release date. Platform, host, licence and links updated."
  - date: 2026-12-14
    note: "Added to the board."
---

- **On-air:** **Burst Mode**: OFDM with 19, 41, 85 or 101 carriers (23.4375 Hz apart) in **500, 1000, 2000 and 2400 Hz**, QPSK to 256QAM with irregular repeat-accumulate **LDPC** codes (rate 1/4 to 0.85), plus 16- and 32-tone and synced 32-tone formats for fast-fading high-latitude paths. One station sends about 15 seconds of words and gets back one short ACK listing exactly which words arrived; only missing words are resent, and damaged copies are combined. **Backward compatible:** an ordinary ARQCALL makes a legacy ARDOP connection first and offers Burst invisibly, so it still works with any [ARDOP]({{ '/modems/ardop/' | relative_url }}) station. The same TNC also runs ARDOP FM (Narrow and Wide, all Burst, with digipeating). On macOS, Linux and the Raspberry Pi, **ARDOP2** (a C++ port that follows ARDOP_Win 1.9) does the same as two programs, ARDOP2 HF and ARDOP2 FM.
- **Host:** The usual ARDOP TCP host interface (8515/8516 for HF; ARDOP2 FM uses 8517/8518), so Winlink Express, RMS Trimode, RMS Packet and RMS Relay drive it, and Pat or QTC Link can use ARDOP2. Burst is in the Winlink beta updates from Winlink Express 1.8.6.7, RMS Trimode 1.4.4.7, RMS Relay 3.3.6.2 and RMS Packet 2.2.4.1. Express shows "*** Entering Burst Mode" and a radio-profile option starts P2P calls with BURSTCALL (Burst from the first frame). RMS Relay can now forward between gateways over the radio with ARDOP.
- **Strength:** The project reports about **4 kbit/s net** on a hardware channel simulator where legacy ARDOP moved about 1.1 kbit/s, with 180 of 180 messages delivered on VA3ZTF's IONOS bench. Its own simulator put it ahead of Data2G in all 25 test conditions (by 14 to 86%). On the air, testers in Finland measured it at 1.5 to 10 times VARA HF on the same messages and paths, and a Norwegian 10 m test gave 26,390 bytes/min against 19,401 for VARA HF 2300. The 500 Hz width lets automatically controlled US gateways run Burst outside the crowded wide-signal sub-bands.
- **Watch-out:** **A public beta that is still in field test**: you get it by turning on beta updates in the Winlink programs, or with the ARDOP2 field-test packages. Both ends need the current version, otherwise the link stays legacy ARDOP. ARDOP2 has no Windows package (use ARDOP_Win there), and its latest build, field-test.630 (31 Dec 2026), fixes security faults that earlier ARDOP2 versions share with ARDOP_Win before 1.9.5.630, so update. That build's changes were checked in simulated sessions, not yet on the air. The Linux packages need glibc 2.38 or newer, so Raspberry Pi OS Bookworm is too old. Performance figures come from the developer and its tester group (about 15 stations), not independent testing. On VA3ZTF's bench at about 22 dB, Data2G and Burst were essentially equal. The floor is around -5 to -10 dB S/N; below that it fails. BURSTCALL doesn't fall back to legacy, and an ARQCALL needs the legacy connect to succeed first (which fails on harsh Nordic paths and at large frequency offsets). Optional AES-256 encryption is for SHARES, MARS and similar services only; it's switched off for amateur callsigns.
