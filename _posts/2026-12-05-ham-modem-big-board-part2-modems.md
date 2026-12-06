---
layout: post
title: "Ham Radio Modem BIG BOARD, Part 2: The Modems"
date: 2026-12-05 12:30:00 -0500
categories: [hamradio, digital]
tags: [vara, mercury, data2g, aether, xara, verityrf, opennmsmodem, vardefm, halcyon, speedbird, modem73, oso-modem, big-board]
description: "Part 2 of the Ham Radio Modem BIG BOARD series. Twelve ham radio soundcard modems, from VARA to the newest open-source projects, in one summary table and a set of baseball cards: band, licence, status, platform, and who each one can actually talk to on the air."
image:
  path: /images/2026/ham-modem-big-board/ham-modem-big-board-part2-modems.png
  alt: "\"Modem BIG Board, Part 2 - Modems\" title card: a speedway qualifying-order pylon listing the 12 modems, 01 VARA through 12 oso-modem, with a crew member holding a tablet and an IndyCar on pit lane."
---

**BLUF:** There are now **12 modems** on the board, and **11 of them are open source**. Most of the new ones copy VARA's *host interface* (TCP 8300/8301), so Winlink, Pat, VarAC and Trimode can drive them unchanged. That does **not** mean they speak VARA over the air. Only VARA itself, the XARA family, VerityRF and opennmsmodem (plus SPEEDBIRD's VARA HF mode) can work an existing VARA station on RF.
{: .prompt-info }

## About the BIG BOARD series

- [**Part 1: The Networks**]({% post_url 2026-12-05-ham-modem-big-board-part1-networks %})
- **Part 2: The Modems** (this post)
- **Part 3: Keys to Success** (coming soon)

All figures are a snapshot as of **5 December 2026**.

## Same plug ≠ same signal

This is the most important idea in this post.

- **Host interface** is how your software (Winlink Express, Pat, VarAC, Trimode) talks to the modem on your computer. VARA's is TCP ports **8300/8301**. Many new modems copy it, so your existing software works with them unchanged.
- **On-air waveform** is the signal that actually goes out over the radio. Two stations can only connect if they use the same waveform.

So a modem can be "VARA-compatible" on the host side and still be unable to talk to a VARA station on the air. Only VARA itself and the projects that re-implement its waveform can work a VARA station on RF: the **XARA family**, **VerityRF** and **opennmsmodem**, plus **SPEEDBIRD's VARA HF mode** (a Python port of xara). **MODEM73** is the exception on the host side: it uses KISS instead and plugs into packet, BBS and Reticulum apps, on its own waveform.

Even "VARA-compatible" on the host side needs a caveat. The author has tested the Mercury modem with both VarAC and Winlink and found minor issues in how the modem works with each application. Until each modem has been tested and verified, we can't say it is 100% VARA-compatible on the host side.

The **"On-air talks to"** column below tells you whether an existing VARA gateway can work you.

## The modem BIG BOARD at a glance
{: #the-modems-at-a-glance }

The order of the modems in this list is not a ranking.

| # | Modem | By | Licence | Band | On-air talks to | Host | Status |
|---|---|---|---|---|---|---|---|
| [01](#card-01) | VARA | EA5HVK | Proprietary | HF / FM / SAT | VARA only | 8300/8301 | Incumbent |
| [02](#card-02) | Mercury | Rhizomatica | GPL-3.0 | HF | Mercury only | VARA-style | Shipping |
| [03](#card-03) | Data2G | KC2G | Artistic 2.0 | HF | Data2G only | VARA-style + KISS | Beta |
| [04](#card-04) | Aether HF | KK4ODA | MIT / Apache | HF | Aether only | VARA-style | Beta · On air |
| [05](#card-05) | XARA family | x0rro + forks | Open source | HF / FM | **VARA** | VARA host | Forks live |
| [06](#card-06) | VerityRF | Independent | GPL-3.0+ | HF / FM | **VARA** | 8300/8301 + KISS | Sim-tested |
| [07](#card-07) | opennmsmodem | No More Secrets | MIT | HF / FM | **VARA** | 8300/8301 + KISS | Bench-tested |
| [08](#card-08) | VardeFM | LB1DK | GPL-3.0\* | FM | VardeFM only | 8300/8301 | 0.3.2 shipped |
| [09](#card-09) | Halcyon | josevega2004-gif | GPL-3.0+ | HF | Halcyon only | 8300/8301 | Pre-on-air |
| [10](#card-10) | SBP | Speedbird Fdn. | MIT | HF + modes | SBP + hosted modes | Own TNC port | Alpha · On air |
| [11](#card-11) | MODEM73 | RFnexus | Open source | HF / VHF / UHF | MODEM73 only | KISS | Shipping · v2.4.2 |
| [12](#card-12) | oso-modem | VA3OSO | Apache-2.0 | HF | oso-modem only | None claimed | Design · Simulator |

\* VardeFM's shipped 0.3.2 is GPL-3.0-or-later. Dual MIT/Apache licensing is only on the unreleased master branch.

## How to read a modem card

- **Top line:** card number and band
- **Name and team:** the modem and its developer
- **Stat line:** band, licence, status, platform
- **Characteristics:** the same four rows on every card
  - **On-air:** who it can talk to on RF
  - **Host:** how your software drives it
  - **Strength:** why you would pick it
  - **Watch-out:** the caveat

---

### #01 VARA · HF / FM / SAT
{: #card-01 }

**José Nieto Ros · EA5HVK**

The incumbent soundcard modem for Winlink and VarAC. OFDM, highly adaptive, and the reason most RMS gateways look the way they do today.

| Band | Licence | Status | Platform |
|---|---|---|---|
| HF / FM / SAT | Proprietary | Incumbent | Windows |

- **On-air:** VARA only. Interfaces like SignaLink and DigiRig are just audio + PTT; VARA itself is the modem.
- **Host:** 8300/8301, the original. Current versions as of 30 Nov: HF 4.9.3, FM 4.4.3.
- **Strength:** Largest installed base. VARA is offered by the majority of Winlink RMS stations (1,072 of 1,588).
- **Watch-out:** **The January 2027 break (and revert).** VARA 4.9.1 won't connect to pre-4.9.1 versions on or after 1 Jan 2027 (clock-tested). Operators have been advised to upgrade to version 4.9.3, which restores compatibility with VARA 4.9.0.

Links: [varamodem.com](https://varamodem.com){:target="_blank" rel="noopener noreferrer"} · [Winlink downloads](https://downloads.winlink.org){:target="_blank" rel="noopener noreferrer"}

[↑ Return to BIG BOARD](#the-modems-at-a-glance)

---

### #02 Mercury · HF
{: #card-02 }

![Mercury modem logo](/images/2026/ham-modem-big-board/mercury-logo.png){: w="121" h="80" .normal}

**Rhizomatica · HERMES**

A fully open HF modem sponsored by ARDC. It uses FreeDV OFDM with adaptive ARQ (DATAC4 / 3 / 1) and was built for the HERMES project.

| Band | Licence | Status | Platform |
|---|---|---|---|
| HF | GPL-3.0 | Shipping | Linux · Win · Pi · iOS |

- **On-air:** Mercury only. Mercury is being tested as a Winlink RMS modem. K3JSJ is working on a proxy to provide interworking with VarAC.
- **Host:** VARA-compatible TCP, so Winlink clients drive it unchanged. Bandwidths 500 / 2300 / 2750 Hz.
- **Strength:** The established open path. About 31 bit/s to 3.9 kbit/s. Mercury gateways can be found with RMS Radar and the Winlink service-code search.
- **Watch-out:** K3JSJ has noticed that its TNC/KISS interface is not yet 100% VARA host-compatible with Winlink and VarAC. Mercury also refuses connections across version groups by design (see [Mercury: pin your version](#mercury-pin-your-version)).

Links: [mercury.hermes.radio](https://mercury.hermes.radio){:target="_blank" rel="noopener noreferrer"}

[↑ Return to BIG BOARD](#the-modems-at-a-glance)

---

### #03 Data2G · HF
{: #card-03 }

![Data2G modem logo](/images/2026/ham-modem-big-board/data2g-logo.png){: w="74" h="80" .normal}

**Andrew Rodland · KC2G**

A modern open HF modem built for speed: OFDM, QC-LDPC, hybrid ARQ and a small neural net for rate adaptation.

| Band | Licence | Status | Platform |
|---|---|---|---|
| HF | Artistic 2.0 | Beta · v0.6.x | Win · macOS · Linux |

- **On-air:** Data2G only. Its own protocol, not VARA on RF.
- **Host:** VARA-compatible TNC for connected mode, plus a KISS port (for example, HF APRS). Open spec and a monitor mode.
- **Strength:** Developer-reported up to 6,400 bit/s net on a good channel. 2400 Hz at full speed, 500 Hz narrow.
- **Watch-out:** The protocol is still stabilizing in beta. Pairs with Ragtime (AG7EW) for chat, file transfer and voicemail.

[↑ Return to BIG BOARD](#the-modems-at-a-glance)

---

### #04 Aether HF · HF
{: #card-04 }

![Aether HF modem logo](/images/2026/ham-modem-big-board/aether-logo.png){: w="80" h="80" .normal}

**KK4ODA**

An open HF modem built to do VARA HF's job (reliable ARQ for Winlink, Pat, BBS and P2P) with a published air interface.

| Band | Licence | Status | Platform |
|---|---|---|---|
| HF | MIT / Apache-2.0 | Beta · On air | Desktop · Pi (aetherd) |

- **On-air:** Aether only. On air since 23 Sep 2026 (80/40 m); Winlink via Aether since 6 Nov 2026.
- **Host:** OFDM · LDPC · HARQ-IR. Runs a licence check before every transmission.
- **Strength:** The first modem for RadioPost, the federated email system with no central server (see [Part 1]({% post_url 2026-12-05-ham-modem-big-board-part1-networks %})). VarAC running through Aether was demonstrated 19 Nov at 500 Hz.
- **Watch-out:** Both ends need Aether on the same link protocol (protocol 13 at the time of this snapshot).

[↑ Return to BIG BOARD](#the-modems-at-a-glance)

---

### #05 XARA family · HF / FM
{: #card-05 }

**x0rro + forks**

The exception: an open re-implementation that is VARA-compatible over the air. The original was discontinued; the forks carried it on. There are a **LOT** of projects in this space from independent developers.

| Band | Licence | Status | Platform |
|---|---|---|---|
| HF / FM | Open source | Forks live | Multi-platform |

- **On-air:** **VARA, true compatibility.** Can work an existing VARA station.
- **Host:** VARA host interface. Forks: NR5P/xara, XaraNext, OpenSlot, and SPEEDBIRD's Python port.
- **Strength:** Because the code was open, the work didn't die when the original repo closed.
- **Watch-out:** x0rro discontinued XARA on 8 Nov 2026 with no reason given. On 6 Nov he told Zero Retries he'd had no contact with EA5HVK. Don't attribute XaraNext to x0rro. x0rro says he used AI in a "clean-room" implementation to build the modem. Some have argued that US and European law do not protect protocols and designs. The author of this blog makes no assertion about the legality of XARA or its forks.

[↑ Return to BIG BOARD](#the-modems-at-a-glance)

---

### #06 VerityRF · HF / FM
{: #card-06 }

![VerityRF logo](/images/2026/ham-modem-big-board/verityrf-logo.png){: w="80" h="77" .normal}

**Independent project**

An open soundcard modem that implements VARA HF and FM on the air, plus **verityrf-observer**, which decodes other stations' VARA sessions.

| Band | Licence | Status | Platform |
|---|---|---|---|
| HF / FM | GPL-3.0+ | New · Sim-tested | Linux · Win · Android |

- **On-air:** **VARA, true compatibility** (project claim, sim-tested).
- **Host:** 8300/8301, KISS on 8100. HF 500 / 2300 / 2750 Hz; FM narrow/wide.
- **Strength:** Byte-for-byte delivery checks against VARA HF 4.9.3 and FM 4.4.3 in paired runs.
- **Watch-out:** Testing was on *simulated* channels, not on-air reports. The project itself steers new HF users to Mercury and recommends against VARA, including its own VARA implementation.

Links: [verityrf.com](https://verityrf.com){:target="_blank" rel="noopener noreferrer"}

[↑ Return to BIG BOARD](#the-modems-at-a-glance)

---

### #07 opennmsmodem · HF / FM
{: #card-07 }

**No More Secrets group**

A from-scratch C11 implementation of VARA HF and FM. Linux only and Pi-first (Pi Zero to Pi 5), with no GUI in the modem itself.

| Band | Licence | Status | Platform |
|---|---|---|---|
| HF / FM | MIT | 0.1.5 · 1 Dec 2026 | Linux · Raspberry Pi |

- **On-air:** **VARA, true compatibility** (project claim): HF 4.9.0 to 4.9.3, FM 4.4.0 to 4.4.3.
- **Host:** 8300/8301, KISS on 8100. Drops onto gateway and go-box Pis.
- **Strength:** Validated against real VARA on an automated bench. Spec PDFs were published 21 Nov 2026.
- **Watch-out:** A bench/lab claim at this stage; on-air reports are still to come. Encrypted (AES) VARA links are refused by design. Developed by an anonymous group that has not revealed its members' identities.

[↑ Return to BIG BOARD](#the-modems-at-a-glance)

---

### #08 VardeFM · FM VHF/UHF
{: #card-08 }

**NotePID · LB1DK**

An open VARA FM alternative for VHF/UHF. Same host plug, its own waveform, built for VardeFM-to-VardeFM links.

| Band | Licence | Status | Platform |
|---|---|---|---|
| FM VHF/UHF | GPL-3.0\* (shipped) | 0.3.2 · 16 Nov 2026 | Host-driven |

- **On-air:** VardeFM only. It cannot work an existing VARA FM gateway.
- **Host:** VARA FM host interface 8300/8301. Winlink, Pat and HamBBS drive it unchanged.
- **Strength:** Unaffected by VARA's January 2027 break, precisely because it never spoke VARA.
- **Watch-out:** Bench and virtual-station testing only: 14 combinations passed, with simulated frames at 12 dB and zero errors. That is *not* an on-air contact. Simulated speeds are not the same as real-world measurements.

[↑ Return to BIG BOARD](#the-modems-at-a-glance)

---

### #09 Halcyon · HF
{: #card-09 }

**josevega2004-gif**

An independent open HF modem with no code from any other modem. OFDM + LDPC with per-frame adaptive coding in a 2.75 kHz channel.

| Band | Licence | Status | Platform |
|---|---|---|---|
| HF | GPL-3.0+ | Pre-on-air | C++17 · Python console |

- **On-air:** Halcyon only. 2.75 kHz wide plus a 500 Hz ladder; the slowest rung is 8.8 bit/s.
- **Host:** Pat/VarAC command set on 8300/8301 (host compatible, not on-air compatible). Hamlib/CAT and Hermes Lite 2 support.
- **Strength:** Sized to the FCC 2.8 kHz limit on 160 to 10 m. Its published figures are its own reproducible measurements.
- **Watch-out:** Working code, but on-air testing is still needed. It claims no equivalence with any other modem.

[↑ Return to BIG BOARD](#the-modems-at-a-glance)

---

### #10 SBP · SPEEDBIRD · HF + modes
{: #card-10 }

![SPEEDBIRD logo](/images/2026/ham-modem-big-board/speedbird-logo.png){: w="202" h="46" .normal}

**Speedbird Foundation**

One Python stack, many waveforms. SBP is its own modem and spec, and the same framework runs other protocols as modes.

| Band | Licence | Status | Platform |
|---|---|---|---|
| HF (+ modes) | MIT | Alpha · On air | Linux · Win · Mac · Pi |

- **On-air:** SBP plus hosted modes: VARA HF, ARDOP, Mercury, ALE, D-STAR D-RATS and PACTOR-I.
- **Host:** One TNC port. It talks to radios directly over IQ, CAT and PTT, with no virtual sound cards.
- **Strength:** Its VARA HF mode is a Python port of MIT-licensed xara, with no VARA code. SBP, VARA and ARDOP have been reported on air.
- **Watch-out:** Mercury's wider modes connect but aren't reliable yet (first on-air tests 21 Nov 2026, 500 Hz both ways).

Links: [speedbird.io/about](https://speedbird.io/about){:target="_blank" rel="noopener noreferrer"}

[↑ Return to BIG BOARD](#the-modems-at-a-glance)

---

### #11 MODEM73 · HF / VHF / UHF
{: #card-11 }

![MODEM73 logo](/images/2026/ham-modem-big-board/modem73-logo.png){: w="393" h="80" .normal}

**RFnexus**

An open software modem for any radio with 2,400 Hz of bandwidth. It decodes three families at once: OFDM for speed, ROBUST for fading HF and MFSK for weak signals.

| Band | Licence | Status | Platform |
|---|---|---|---|
| HF / VHF / UHF | Open source | Shipping · v2.4.2 | Linux · Win · Mac · Pi · Android |

- **On-air:** MODEM73 only. Its own waveform, not VARA on RF. SSB, AM and FM are all supported, with no flat-audio mod needed.
- **Host:** **KISS, not VARA host.** KISS over TCP 8001 plus a JSON control port on 8073. APRS clients, packet BBS, HamIRC and Reticulum drive it.
- **Strength:** OFDM from about 790 bit/s to over 17 kbit/s in 2,400 Hz (BPSK to QAM4096). ROBUST runs 149 to 1,150 bit/s for NVIS and fading paths. The receiver hears all three families at once. KM6LYW's Pi demos ran QAM16 at 3.6 kbit/s on air.
- **Watch-out:** The KISS plug is different from the VARA 8300/8301 plug most other cards use, so Winlink use is via packet/KISS. All stations must run the same version for the newest features. The Windows build is a separate, experimental fork.

Links: [modem73.app](https://modem73.app){:target="_blank" rel="noopener noreferrer"}

[↑ Return to BIG BOARD](#the-modems-at-a-glance)

---

### #12 oso-modem · HF
{: #card-12 }

**Carson Morton · VA3OSO**

An open HF modem designed from published research as a VARA alternative. Its priorities, in order: the weakest signal first, then getting through noise and fading, then speed. White paper v0.1 was published 10 Nov 2026.

| Band | Licence | Status | Platform |
|---|---|---|---|
| HF | Apache-2.0 | Design · Simulator | PC simulator so far |

- **On-air:** oso-modem only. The white paper is explicit that it does *not* interoperate with VARA.
- **Host:** No VARA host interface claimed. The design is the waveform itself, in two widths: 400 Hz and 2,000 Hz.
- **Strength:** A level ladder starting at −24 dB. Level 1 measured on the simulator at 5.23 bit/s at −23.9 dB (9 of 10 packets), and two "zero" modes reach −29.5 dB. Each level has four modes for normal, fast-fading, long-echo and crowded-band conditions.
- **Watch-out:** **Design stage.** Every figure in the white paper is theoretical until the simulator measures it. Levels 1 to 9 and the zero modes now have simulator results, but there is no shipping modem or on-air result yet. Don't quote the theoretical ladder as measured rates.

Links: [va3oso.ca](https://va3oso.ca){:target="_blank" rel="noopener noreferrer"}

[↑ Return to BIG BOARD](#the-modems-at-a-glance)

---

## Mercury: pin your version

Mercury only connects inside its version group. A refusal across groups is by design, so record the exact build on both ends.

| Version | Connects with |
|---|---|
| 1.9.17 and earlier | each other |
| 1.9.18 | itself only |
| 1.9.19 | itself only |
| 1.9.20 to 1.9.24 | each other |
| **1.9.25 and 1.9.26** | **each other (pin this pair)** |

Post-1.9.26 development builds refuse 1.9.26 and older. In 1.9.26, DRIVELEVEL now actually lowers TX level, so check your output power if your host software sends it.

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

## Next up

Part 3 will cover the keys to success: what it takes for any of these modems and networks to actually catch on.

## Sources

Snapshot 5 Dec 2026. Sources: project READMEs, the Winlink VARA download directory, verityrf.com, opennmsmodem coverage, modem73.app, the oso-modem white paper at va3oso.ca, winlink.org, varac-hamradio.com and speedbird.io. Where a project publishes no on-air result, the card says so. "VARA-compatible" always specifies host interface vs. on-air waveform.

## Related posts

- [Ham Radio Modem BIG BOARD, Part 1: The Networks]({% post_url 2026-12-05-ham-modem-big-board-part1-networks %})
- [VARA Timeline, Fall 2026]({% post_url 2026-11-21-vara-timeline-fall-2026 %})
- [How many Winlink RMS gateways the VARA 1/1/2027 change could affect]({% post_url 2026-11-14-winlink-rms-vara-exposure %})
