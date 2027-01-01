---
title: "VARA"
number: 1
team: "José Nieto Ros · EA5HVK"
description: "The incumbent soundcard modem for Winlink and VarAC. OFDM, highly adaptive, and the reason most RMS gateways look the way they do today."
card:
  band: "HF / VHF (FM) / UHF (FM) / SAT"
  licence: "Proprietary"
  status: "Production"
  platform: "Windows"
board:
  by: "EA5HVK"
  licence: "Proprietary"
  band: "HF / VHF (FM) / UHF (FM) / SAT"
  on_air: "VARA only"
  host: "8300/8301"
  status: "Production"
talks_vara: false
created: "2017-09-03"
created_source: "EA5HVK blog post announcing VARA HF Modem (rosmodem.wordpress.com/2017/09/03/vara-hf-modem/)"
source: []
source_note: "Closed source (proprietary). No public source code."
tag: "vara"
links:
  - name: "EA5HVK VARA page"
    url: "https://rosmodem.wordpress.com/"
  - name: "varamodem.com"
    url: "https://varamodem.com"
  - name: "VARA downloads (Winlink)"
    url: "https://downloads.winlink.org/VARA%20Products/"
last_updated: 2027-01-01
changelog:
  - date: 2027-01-01
    note: "Versions checked: HF 4.9.3 and FM 4.4.3 are still current, and SAT 4.4.5 added. Added a link to the EA5HVK VARA page and a direct link to the VARA downloads."
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** VARA only. Interfaces like SignaLink and DigiRig are just audio + PTT; VARA itself is the modem.
- **Host:** 8300/8301, the original. Current versions as of 1 Jan 2027: HF 4.9.3, FM 4.4.3, SAT 4.4.5.
- **Strength:** Largest installed base. VARA is offered by the majority of Winlink RMS stations (1,072 of 1,588).
- **Watch-out:** **The January 2027 break (and revert).** VARA 4.9.1 won't connect to pre-4.9.1 versions on or after 1 Jan 2027 (clock-tested). Operators have been advised to upgrade to version 4.9.3, which restores compatibility with VARA 4.9.0. See [VARA: the 2027 break (and later reversal)](#vara-the-2027-break-and-later-reversal) below.

## VARA: the 2027 break (and later reversal)

| Date | Event |
|---|---|
| 4 Nov 2026 | HF 4.9.1 / FM 4.4.1 ship. Changelog: "New changes, update all your stations." |
| 8 Nov 2026 | Break discovered publicly. x0rro discontinues XARA the same day, no reason given. |
| 12 Nov 2026 | Tech Prepper corroborates: 4.9.1 vs. 4.8.9 fails at 1 Jan 2027, works at 12 Nov 2026. |
| 19 to 30 Nov 2026 | 4.9.2 → 4.9.3 and 4.4.2 → 4.4.3. The HF 4.9.3 installer was swapped four times under the same version number. |
| 1 Jan 2027 | Cut-off date (now reverted). No public ARSFI / Winlink statement announcing or coordinating it has been found. |

For the full story, see the [VARA Timeline, Fall 2026]({% post_url 2026-11-21-vara-timeline-fall-2026 %}).
{: .prompt-warning }
