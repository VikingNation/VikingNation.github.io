---
title: "BinModem"
other_type: true
team: "Arclamp (CasualArclamp)"
description: "A dial-up softmodem written in Rust, with a sound card as the line. Every modulation from Bell 103 to V.90/V.92, plus V.42 error control, V.42bis/V.44 compression, fax, PPP and a V.250 AT command set, all in code."
card:
  band: "Phone line / sound card (not RF)"
  licence: "GPL-3.0-or-later"
  status: "Pre-production · v6.8.1"
  platform: "Windows (Linux from source)"
board:
  by: "Arclamp"
  licence: "GPL-3.0"
  band: "Phone line"
  on_air: "Dial-up modems (Bell 103 to V.92)"
  host: "AT (V.250)"
  status: "Pre-production"
talks_vara: false
in_part2_post: false
created: "2026-09-08"
created_source: "First GitHub release: v0.1.0, CasualArclamp/BinModem, 2026-09-08. Repo created 2026-09-08; earliest commit 2026-09-03."
source:
  - name: "CasualArclamp/BinModem"
    url: "https://github.com/CasualArclamp/BinModem"
tag: "binmodem"
links:
  - name: "Latest release"
    url: "https://github.com/CasualArclamp/BinModem/releases/latest"
last_updated: 2027-01-01
changelog:
  - date: 2027-01-01
    note: "Status changed to Pre-production. Moved to the board's new \"Other types of modems\" section, because it isn't a ham radio modem. Status updated to v6.8.1 (29 Dec 2026). V.27 ter fax needs 6.8.0 or later at both ends."
  - date: 2026-12-18
    note: "Status updated to v6.7.0 (18 Dec 2026)."
  - date: 2026-12-11
    note: "Added to the board."
---

- **On-air:** Not a radio modem. It calls and answers real dial-up modems and ISP servers over a sound card, a SIP trunk or a telnet socket. Modulations: Bell 103/212A/202, V.21 to V.34 (33,600), V.90/V.92, V.91, U.S. Robotics x2 and HST, and K56flex (experimental). It also has its own both-ends-BinModem wideband mode, V.ARC, for a sound card wired straight to another sound card.
- **Host:** A Hayes-style **V.250 AT command** interface with S-registers, plus a built-in ANSI/CP437 terminal, ZMODEM, PPP with a dial-in login, its own TCP stack, an HTTP/HTTPS proxy and T.30 group 3 fax (T.38 over SIP).
- **Strength:** The project says every modulation from Bell 103 to V.90 has connected to real modems and providers' servers over a VoIP trunk. Written to the ITU-T Recommendations, with the clause cited for every normative constant, and 2,175 tests. Ships as one Windows `.exe` with nothing to install, and replays a built-in Bell 103 call so you can try it with no line at all.
- **Watch-out:** **Built for phone lines, not ham radio.** It has no PTT, CAT, AX.25 or Winlink support. Its Bell 202 mode uses the same 1200/2200 Hz tones as 1200-baud VHF packet, but it carries plain async data, not AX.25 frames. x2, K56flex, T.38 and V.33 haven't yet been tested against real equipment of those kinds. The SIP password is stored in clear text. 6.8.0 fixed V.27 ter fax, so a V.27 ter fax between 6.8.0 or later and an older BinModem fails at the page: update both ends.
