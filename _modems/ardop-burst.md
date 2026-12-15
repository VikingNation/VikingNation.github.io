---
title: "ARDOP Burst Mode"
number: 18
team: "Phil Sherrod · W4PHS · Winlink Development Team"
description: "A new high-speed data link built into the ARDOP TNC: OFDM with up to 101 carriers in 2400 Hz, QPSK to 256QAM, LDPC soft decoding and long 15-second transmissions with word-level retries. It starts from an ordinary ARDOP connect and falls back to legacy ARDOP when the other station can't do Burst."
card:
  band: "HF / FM"
  licence: "Closed during field test (open source planned)"
  status: "Field test · Dec 2026"
  platform: "Windows (Mac and Linux planned)"
board:
  by: "W4PHS / Winlink"
  licence: "Closed (open planned)"
  band: "HF / FM"
  on_air: "Burst + legacy ARDOP"
  host: "ARDOP TCP (8515/8516)"
  status: "Field test"
talks_vara: false
in_part2_post: false
created: "2026-12-13"
created_source: "Date of the ARDOP Burst Mode Technical Description (Phil Sherrod W4PHS, Winlink Development Team), 2026-12-13. No public release; the software is in a closed field test."
source: []
source_note: "Not yet published. The technical description says ARDOP will be released as open source once field testing is finished. ARDOP_CPP, ARSFI's open cross-platform port, reserves version 2.0.0 for ARDOP 2 with Burst Mode."
tag: "ardop-burst"
links:
  - name: "ARDOP Burst Mode Technical Description (PDF)"
    url: "http://www.philsherrod.com/Winlink/ARDOP_Burst_Mode_Technical_Description.pdf"
  - name: "ARSFI/ARDOP_CPP"
    url: "https://github.com/ARSFI/ARDOP_CPP"
last_updated: 2026-12-14
changelog:
  - date: 2026-12-14
    note: "Added to the board."
---

- **On-air:** **Burst Mode**: OFDM with 19, 41, 85 or 101 carriers (23.4375 Hz apart) in **500, 1000, 2000 and 2400 Hz**, QPSK to 256QAM with irregular repeat-accumulate **LDPC** codes (rate 1/4 to 0.85), plus 16- and 32-tone and synced 32-tone formats for fast-fading high-latitude paths. One station sends about 15 seconds of words and gets back one short ACK listing exactly which words arrived; only missing words are resent, and damaged copies are combined. **Backward compatible:** an ordinary ARQCALL makes a legacy ARDOP connection first and offers Burst invisibly, so it still works with any [ARDOP]({{ '/modems/ardop/' | relative_url }}) station. The same TNC also runs ARDOP FM (Narrow and Wide, all Burst, with digipeating).
- **Host:** The usual ARDOP TCP host interface, so Winlink Express, RMS Trimode and RMS Relay drive it. Express shows "*** Entering Burst Mode" and a radio-profile option starts P2P calls with BURSTCALL (Burst from the first frame). RMS Relay can now forward between gateways over the radio with ARDOP.
- **Strength:** The project reports about **4 kbit/s net** on a hardware channel simulator where legacy ARDOP moved about 1.1 kbit/s, with 180 of 180 messages delivered on VA3ZTF's IONOS bench. Its own simulator put it ahead of Data2G in all 25 test conditions (by 14 to 86%). On the air, testers in Finland measured it at 1.5 to 10 times VARA HF on the same messages and paths, and a Norwegian 10 m test gave 26,390 bytes/min against 19,401 for VARA HF 2300. The 500 Hz width lets automatically controlled US gateways run Burst outside the crowded wide-signal sub-bands.
- **Watch-out:** **In field testing, Windows only and not yet public**: both ends need the current field-test version, otherwise the link stays legacy ARDOP. Performance figures come from the developer and its tester group (about 15 stations), not independent testing. On VA3ZTF's bench at about 22 dB, Data2G and Burst were essentially equal. The floor is around -5 to -10 dB S/N; below that it fails. BURSTCALL doesn't fall back to legacy, and an ARQCALL needs the legacy connect to succeed first (which fails on harsh Nordic paths and at large frequency offsets). Optional AES-256 encryption is for SHARES, MARS and similar services only; it's switched off for amateur callsigns.
