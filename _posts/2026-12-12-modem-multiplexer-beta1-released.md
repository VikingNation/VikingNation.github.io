---
layout: post
title: "Release: Modem Multiplexer v0.1.0-beta1 - VARA, Mercury and Data2G at once in VarAC"
date: 2026-12-12
last_modified_at: 2026-12-14
categories: [software]
tags: [software, varac, vara, mercury, data2g, modems, trimode, modem-multiplexer]
description: "The first beta of the Modem Multiplexer is out. It lets VarAC use VARA, Mercury and Data2G at the same time on one radio, the way an RMS Trimode gateway does: every modem listens, the one that hears a call answers it, and your own calls go out on the modem you pick."
image:
  path: /images/2026/modem-multiplexer/modem-mux-beta1-card.png
  alt: "\"Modem Multiplexer - Add more modems! v0.1.0-beta1\" title card over the VarAC window, with a diagram of VarAC talking to the Modem Multiplexer, which drives VARA, Mercury and Data2G on one radio with shared audio."
---

> **Update, December 14, 2026: beta 2 is out.**
> [Modem Multiplexer v0.1.0-beta2](https://github.com/VikingNation/modem-multiplexer-public/releases/tag/v0.1.0-beta2)
> fixes a bug in beta 1: each time the multiplexer started Data2G, it cleared Data2G's
> sound devices, so you had to pick them again every time. Data2G now keeps the devices you
> pick. The download links below are for beta 2. See
> [what's new in beta 2]({{ '/software/modem-multiplexer' | relative_url }}#whats-new-in-beta-2)
> for details.
{: .prompt-info }

I'm pleased to announce the first beta release of the **Modem Multiplexer, v0.1.0-beta1**.
It lets [VarAC](https://www.varac-hamradio.com/) use several modems **at the same time, on
one radio**:
[VARA]({{ '/modems/vara/' | relative_url }}),
[Mercury]({{ '/modems/mercury/' | relative_url }}) and
[Data2G]({{ '/modems/data2g/' | relative_url }}).

See the [Modem Multiplexer page]({{ '/software/modem-multiplexer' | relative_url }}) for full
details, the download, and how to check it.

👇 **Download the latest beta (v0.1.0-beta2) here:**
**[modem-mux-0.1.0-beta2.zip](https://github.com/VikingNation/modem-multiplexer-public/releases/download/v0.1.0-beta2/modem-mux-0.1.0-beta2.zip)**
([signature](https://github.com/VikingNation/modem-multiplexer-public/releases/download/v0.1.0-beta2/modem-mux-0.1.0-beta2.zip.sig),
[release notes](https://github.com/VikingNation/modem-multiplexer-public/releases/tag/v0.1.0-beta2),
[source code](https://github.com/VikingNation/modem-multiplexer-public))

---

## Why I built it

New open-source HF modems are arriving fast, and VarAC is where many of us make our QSOs.
But VarAC talks to one VARA modem. Trying Mercury or Data2G meant changing setups between
QSOs, and anyone who called you on a different modem simply wasn't heard.

The Modem Multiplexer sits between VarAC and the modems. **VarAC still sees the one VARA modem
it has always talked to.** Behind it, every modem listens at once, the way an RMS Trimode
gateway does:

- **Whichever modem hears a call answers it.** A station calling you on Data2G gets answered
  on Data2G, even while VARA is your transmit modem.
- **Your own calls, CQs and broadcasts go out on the modem you pick.** Change it on the status
  page at any time; a change made during a QSO waits for the QSO to end.
- **One radio, one sound device.** The modems share the radio's audio, only one transmits at a
  time, and VarAC keeps control of the radio through FLRIG as it always does.

![Diagram: VarAC talks to the Modem Multiplexer as if it were VARA; the multiplexer connects to VARA, Mercury and Data2G, which share one radio's audio]({{ site.baseurl }}/images/2026/modem-multiplexer/diagram.svg)

---

## What's in the beta

- **Setup wizard:** pick your callsign and modem programs. It chooses free ports and writes them
  into each modem's own settings, backing up every file first.
- **Status page** in your browser: every modem's link, signal report, speed, buffer and PTT, a
  live event list, and buttons to force a disconnect, restart or shut down.
- **Configuration page** to change settings without editing files.
- **Several callsigns on one PC,** each with its own VarAC and its own modems.
- **Traffic log** of everything VarAC, the multiplexer and the modems send each other, so
  problems can be tracked down.

### Making new modems work with VarAC

Mercury and Data2G each differ from VARA in many small ways. I tested each one against VARA's
behaviour with VarAC, and the multiplexer fixes the differences it found:

- **Data2G:** signal reports now work. CQs show an SNR, QSOs exchange reports, and ping and
  Pathfinder answer. VarAC also shows Data2G's speed, Abort becomes a disconnect the other
  station hears, and links whose partner has gone are closed.
- **Mercury:** keepalive bytes removed, disconnects held until everything queued has been sent,
  a send buffer that counts down, and broadcasts kept on Mercury's most robust mode.
- **VARA:** works as it is, with its replies passed through unchanged.

The fixes were tested on a bench with two VarAC stations on one PC, and the beta has also made
QSOs and VMail on my own station.

---

## Known limits in this beta

This is a beta, and a few things are worth knowing before you start:

- **Data2G's signal reports jump** between kinds of burst rather than following the signal
  level. I've reported it to the Data2G author.
- **Start Mercury with `Start-Mercury.bat`**, not from the multiplexer, for now.
- **Data2G may send a beacon or broadcast up to a minute late** during a QSO or on a busy
  channel.
- **Windows may warn** on first start: the download is signed with my GnuPG key, not a Windows
  code-signing certificate.

The full list is in the user guide that comes in the zip.

---

## Getting started

1. Download the zip and its signature from the
   [Modem Multiplexer page]({{ '/software/modem-multiplexer' | relative_url }}), and check them
   with my GnuPG key (the page shows how).
2. Unzip it into a folder of its own and run `Start-Mux.bat`. The setup wizard opens in your
   browser.
3. Point VarAC's VARA settings at the multiplexer, as the wizard shows, and you're on the air.

You'll need Windows 10 or 11, VarAC with radio control through FLRIG, and at least one of VARA
HF or FM, Mercury or Data2G.

🎬 **Watch the install and demo video.** It walks through installing the Modem Multiplexer,
the setup wizard, and QSOs on more than one modem.

{% include embed/youtube.html id='eWGSBHNUgmQ' %}

<a href="https://youtu.be/eWGSBHNUgmQ" target="_blank" rel="noopener noreferrer">Watch on YouTube: Modem Multiplexer install and demo</a>

---

## Please test responsibly

The Modem Multiplexer is for trying out experimental modems. Please follow the ARSFI's request:
test **peer-to-peer**, with another operator, on authorized frequencies **away from the Winlink
RMS gateway and ACDS sub-bands**. The
[software page]({{ '/software/modem-multiplexer' | relative_url }}) has their full statement.

## Feedback welcome

Reports from real stations are the most useful thing right now. If something doesn't work,
please open an [issue on GitHub](https://github.com/VikingNation/modem-multiplexer-public/issues)
with the traffic log, or use my
[support request form](https://docs.google.com/forms/d/e/1FAIpQLSdbSc06EE1WUObzECayfRRte3q-nRSqi2uRIJt0SdEFJI0T0g/viewform?usp=publish-editor).

73, and I hope to hear you on more than one modem.

Jason, K3JSJ
