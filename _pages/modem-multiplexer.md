---
layout: page
title: Modem Multiplexer
permalink: /software/modem-multiplexer
---

> **Beta available:** [Modem Multiplexer v0.1.0-beta2](https://github.com/VikingNation/modem-multiplexer-public/releases/tag/v0.1.0-beta2) can be downloaded now
> ([details below](#download)). Beta 2 fixes a bug that cleared Data2G's sound devices
> each time the multiplexer started it ([what changed](#whats-new-in-beta-2)). The source code is on GitHub at
> [github.com/VikingNation/modem-multiplexer-public](https://github.com/VikingNation/modem-multiplexer-public).
>
> **DISCLAIMER:** The Modem Multiplexer is experimental software under active
> development. Please read the known limits below and the `DISCLAIMER.txt` in the
> download before using it.

**Modem Multiplexer** lets [VarAC](https://www.varac-hamradio.com/) use several HF and
FM modems at once on one radio:
[VARA]({{ '/modems/vara/' | relative_url }}) (HF or FM),
[Mercury]({{ '/modems/mercury/' | relative_url }}) and
[Data2G]({{ '/modems/data2g/' | relative_url }}). It works the way an RMS Trimode
gateway does: every modem listens, whichever modem hears a call answers it, and your
own calls, CQs and broadcasts go out on the modem you pick.

VarAC sees one VARA modem. The multiplexer sits between VarAC and the modems and
also makes each modem's TNC/KISS interface behave the way VarAC expects from VARA.
Where a new modem differs from VARA, the multiplexer smooths over the difference, so
these modems can be tried with VarAC as they are.

![Diagram: VarAC talks to the Modem Multiplexer as if it were VARA; the multiplexer connects to VARA, Mercury and Data2G, which share one radio's audio]({{ site.baseurl }}/images/2026/modem-multiplexer/diagram.svg)

---

## Testing experimental modems on the air

The Modem Multiplexer is for trying out new modems, so please follow this request
from the Amateur Radio Safety Foundation, Inc. (ARSFI):

> The Amateur Radio Safety Foundation, Inc. (ARSFI) supports the development and testing of new amateur radio modems on the air. To ensure Winlink reliability during development, developers and operators should use only direct, peer-to-peer (P2P) mode for testing experimental modems. Please avoid conducting experimental sessions on production Winlink Radio Message Server (RMS) gateways and the Common Message Server (CMS) network within the limited ACDS sub-bands, which we share with other services using automatic control of a digital station per 47 CFR § 97.221(b)—the ACDS sub-bands.
>
> In the USA, the FCC Part 97.221(b) restricts automatic controlled unattended stations (ACDS). For instance, on 40 meters, the designated segment is from 7.100 to 7.105 MHz, just 5 kHz wide. A single 2.7 kHz signal would occupy more than half of that! Using the same frequencies as operational gateways reduces space for regular message traffic and emergency/backup communications. Also, consider other programs and services besides Winlink with its 250 plus US RMS Gateways under the FCC rules for automatically controlled digital stations.
>
> To coordinate P2P tests, please work with another operator and select authorized frequencies away from active Winlink gateway subbands. The rules permit wide bandwidths outside the ACDS sub-bands only if stations have a control operator present during transmissions. Direct testing allows developers to assess modem performance, identify issues, and share findings while maintaining routine Winlink RMS gateway station availability.

Source: "Testing of Experimental Modems using Winlink", posted by VA3ZTF on behalf of
Chris Steinhardt, President, ARSFI, in the
[Winlink Programs Group](https://groups.google.com/g/winlink-programs-group/c/atkbn03wSyg)
(visible to the group's members).

---

## Proposed Modem Multiplexer Frequency Plan

To give testers a common place to meet, I'm **proposing** a frequency plan for 40 m and
20 m. It's a proposal, not a settled plan, and I'd like your input: please email comments
to **[k3jsj@arrl.net](mailto:k3jsj@arrl.net)**. The proposal provides **three slots for 500 Hz modems** (-1, CF and +1) and **two slots for
wide band modems** (W1 and W2, up to 2800 Hz). The center slot's dial frequency is
7.114.350 on 40 m and 14.114.350 on 20 m, and there is 250 Hz of clear space between
the edges of every slot.

The proposed slots sit above the VarAC frequency band and below the SafecomLink PACTOR
band, to keep tests out of the way of regular VarAC traffic and of SafecomLink stations.

![Proposed Modem Multiplexer frequency plan: VarAC, then W1 (up to 2.8 kHz), the -1, CF and +1 slots, W2 (up to 2.8 kHz), then SafecomLink, from 7.112 to 7.120 MHz on 40 m and 14.112 to 14.120 MHz on 20 m]({{ site.baseurl }}/images/2026/modem-multiplexer/modem-mux-frequency-plan.png)

Figure 1 - The proposed Modem Multiplexer frequency plan for 40 m and 20 m. The bars show the
occupied signal.

To try the proposal, you can download it as a text file,
[modem-mux-frequency-plan.txt]({{ site.baseurl }}/downloads/modem-multiplexer/modem-mux-frequency-plan.txt){: download="modem-mux-frequency-plan.txt"},
and add it to the frequency drop-down list in VarAC or SafecomLink, so each slot can be
picked by name. The
[blog post]({% post_url 2026-12-18-modem-multiplexer-frequency-plan %}) has the full
slot table.

---

## Features

- **Trimode listening:** all your modems listen at the same time; the one that hears a
  call answers it.
- **Pick your transmit modem** on the status page, for each callsign, while it runs.
- **Several callsigns** on one PC, each with its own VarAC and its own modems.
- **Setup wizard:** pick your callsign and modem programs. The wizard chooses free
  ports and writes them into each modem's own settings files (VARA.ini, mercury.ini,
  and a Data2G settings file for each callsign), backing up every file first.
- **Status page** in your browser: each modem's link, signal report, speed, buffer and
  PTT, a live event list, and buttons to force a disconnect, restart or shut down.
- **Configuration page** to change settings without editing files.
- **Starts the modem programs** for you, if you want, and reports one that stops
  (not Mercury yet: see the known limits).
- **Traffic log** of everything VarAC, the multiplexer and the modems send each other,
  for reporting problems.

![Modem Multiplexer status page]({{ site.baseurl }}/images/2026/modem-multiplexer/status-page.png)

Figure 2 - The status page with two test stations on one PC, each with VARA and Data2G
listening, and Data2G picked as the transmit modem.

---

## Fix-ups for each modem

Each new modem was tested against VARA's behaviour with VarAC, and the multiplexer
fixes the differences that were found:

- **Mercury:** removes Mercury's keepalive bytes, holds VarAC's disconnect until
  Mercury has sent everything queued, gives VarAC a send buffer that counts down,
  keeps broadcasts on Mercury's most robust mode, warns about data loss, and more.
- **Data2G:** keeps the other modems off the air while Data2G finishes transmitting
  after a session, turns VarAC's Abort into a disconnect the other station hears,
  closes links whose partner has gone, shows VarAC Data2G's speed, and gives VarAC
  Data2G's own signal-to-noise readings, so CQs show an SNR, QSOs exchange signal
  reports, and ping and Pathfinder work.
- **Mercury and Data2G:** VarAC only accepts VARA's own version reply, so for these
  modems the multiplexer tells VarAC `VARA HF v4.9.3`, meaning "works with VARA's
  interface". VarAC then starts without errors. The status page shows each modem's real
  version.
- **VARA:** works as it is; its replies are passed on unchanged.

All of the Data2G fix-ups passed on the test bench in December 2026, with two VarAC
stations on one PC.

### Known limits

- **Data2G's signal reports jump.** Data2G's readings depend on the kind of burst, not
  on how strong the signal is: on the test bench, call and disconnect bursts read about
  40-50 dB and data bursts about 5-18 dB. So a report can be +48 on one QSO and +13 on
  the next. This has been reported to the Data2G author.
- **Data2G may send a beacon or broadcast late:** during a QSO, or while another
  station is transmitting, it holds it for up to a minute.
- **Start Mercury with `Start-Mercury.bat`, not from the multiplexer.** The multiplexer
  can't yet clear Mercury's saved sound devices before starting it, and on the test bench
  that crashed Windows Audio. Data2G and VARA can be started by the multiplexer.
- **Windows may warn** the first time the program starts. The download is signed with my
  GnuPG key, but not with a Windows code-signing certificate.

The full list is in section 10 of the user guide.

---

## Requirements

- Windows 10 or 11.
- VarAC.
- At least one modem program: VARA HF or VARA FM, Mercury, or Data2G.
- Radio control through FLRIG, as VarAC normally uses.
- All the modems on the same sound device for the radio.

---

## Download

**Version 0.1.0-beta2** (December 2026) - [release notes](https://github.com/VikingNation/modem-multiplexer-public/releases/tag/v0.1.0-beta2)

[modem-mux-0.1.0-beta2.zip](https://github.com/VikingNation/modem-multiplexer-public/releases/download/v0.1.0-beta2/modem-mux-0.1.0-beta2.zip) sha256:<code>5ec9349a33ad8f0fb498af7fa7ad2abc9544e240ae05af666c93749259aed5ae</code>

[modem-mux-0.1.0-beta2.zip.sig](https://github.com/VikingNation/modem-multiplexer-public/releases/download/v0.1.0-beta2/modem-mux-0.1.0-beta2.zip.sig)

Unzip it into a folder of its own and run `Start-Mux.bat`: the setup wizard opens in your
browser. The PDF user guide is in the zip. To upgrade from beta 1, replace the beta 1
files with these: your `mux.toml` and the modems' settings files are not in the zip and
are left as they are.

### What's new in beta 2

Beta 2 fixes one bug from beta 1
([issue #1](https://github.com/VikingNation/modem-multiplexer-public/issues/1)):

- **Bug fixed: Data2G's sound devices were cleared at every start.** In beta 1, each
  time the multiplexer (or `Start-Data2G.bat`) started Data2G, it took the input and
  output sound devices out of Data2G's settings file, so you had to pick them again in
  the Data2G window every time. This was a workaround, used during development, for
  Data2G hanging at start-up with a VB-Audio loopback cable, and it should not have
  been left on in the release. Data2G now keeps the sound devices you pick.
- **New setting, `clear_sound_devices`** (off by default). If Data2G hangs at start-up
  on a saved sound device, you can turn the old behaviour back on for that modem: set
  `clear_sound_devices = true` on the Data2G modem in your configuration, or tick
  **Clear sound devices before start** on the configuration page. `Start-Data2G.bat`
  follows the same setting.

**Upgrading from beta 1:** you don't need to change your `mux.toml`. With no
`clear_sound_devices` line, the sound devices are kept. Beta 1 already took them out of
Data2G's settings file the last time it started Data2G, so **pick your sound devices in
the Data2G window one last time** after upgrading. From then on, Data2G keeps them.

If you relied on the devices being cleared in beta 1, for example with a VB-Audio
loopback cable, set `clear_sound_devices = true` after upgrading.

Beta 1 is still available from its
[release page](https://github.com/VikingNation/modem-multiplexer-public/releases/tag/v0.1.0-beta1).

🎬 **Watch the install and demo video** (see [Videos](#videos)).

### Verify the download

The zip, and `modem-mux.exe` inside it (with `modem-mux.exe.asc`), are signed with
[my GnuPG public key](https://keyserver.ubuntu.com/pks/lookup?search=K3JSJ%40arrl.net&fingerprint=on&op=index),
fingerprint `821A C544 6D1B 881F 285D 2FF6 A651 48C1 5EA5 530E`. With GnuPG
([Gpg4win](https://gpg4win.org) on Windows):

```
gpg --keyserver keyserver.ubuntu.com --recv-keys 821AC5446D1B881F285D2FF6A65148C15EA5530E
gpg --verify modem-mux-0.1.0-beta2.zip.sig modem-mux-0.1.0-beta2.zip
```

In PowerShell, `Get-FileHash modem-mux-0.1.0-beta2.zip` shows the SHA-256 to compare with
the one above.

### Source code and problem reports

The source is on GitHub:
[VikingNation/modem-multiplexer-public](https://github.com/VikingNation/modem-multiplexer-public).
Please report problems there as an
[issue](https://github.com/VikingNation/modem-multiplexer-public/issues), with the traffic
log (section 11 of the user guide says what to include).

---

## Videos

An install and demo video, walking through installing the Modem Multiplexer, the setup
wizard, and QSOs on more than one modem.

{% include embed/youtube.html id='eWGSBHNUgmQ' %}

<a href="https://youtu.be/eWGSBHNUgmQ" target="_blank" rel="noopener noreferrer">Watch on YouTube: Modem Multiplexer install and demo</a>

---

## License

The Modem Multiplexer is open source, released under the **MIT License**.
Copyright (c) 2026 Jason Johnson (K3JSJ). The download includes the `LICENSE`,
`THIRD-PARTY-NOTICES.txt`, `DISCLAIMER.txt` and a PDF user guide.

VarAC, VARA, Mercury and Data2G are separate programs by their own authors, with their
own licenses. The Modem Multiplexer is not affiliated with or endorsed by any of them.

This software was created with the help of [Claude Code](https://claude.com/claude-code),
an AI coding assistant from Anthropic.
