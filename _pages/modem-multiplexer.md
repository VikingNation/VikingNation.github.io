---
layout: page
title: Modem Multiplexer
permalink: /software/modem-multiplexer
---

{% include embed/youtube.html id='zATDASx5Sgc' %}

<a href="https://youtu.be/zATDASx5Sgc" target="_blank" rel="noopener noreferrer">Watch on YouTube: Modem Multiplexer beta 6 First Look</a> (beta 6 is not released yet)

{% include embed/youtube.html id='ubvcKMAmCV4' %}

<a href="https://youtu.be/ubvcKMAmCV4" target="_blank" rel="noopener noreferrer">Watch on YouTube: Modem Multiplexer Release v0.1.0-beta4</a>

{% include embed/youtube.html id='AgM4YDsubzQ' %}

<a href="https://youtu.be/AgM4YDsubzQ" target="_blank" rel="noopener noreferrer">Watch on YouTube: Modem Multiplexer v0.1.0-beta5 adds Winlink ARDOP Burst Mode support</a>

> **Beta available:** [Modem Multiplexer v0.1.0-beta5](https://github.com/VikingNation/modem-multiplexer-public/releases/tag/v0.1.0-beta5) can be downloaded now
> ([details below](#download)). Beta 5 lets Winlink Express use the multiplexer's ARDOP, in
> turn with VarAC, and the user guide shows how to share one radio between FLRIG and Winlink
> Express ([what's new](#whats-new-in-beta-5)). The source code is on GitHub at
> [github.com/VikingNation/modem-multiplexer-public](https://github.com/VikingNation/modem-multiplexer-public).
>
> **DISCLAIMER:** The Modem Multiplexer is experimental software under active
> development. Please read the known limits below and the `DISCLAIMER.txt` in the
> download before using it.

**Modem Multiplexer** lets [VarAC](https://www.varac-hamradio.com/) use several HF and
FM modems at once on one radio:
[VARA]({{ '/modems/vara/' | relative_url }}) (HF or FM),
[Mercury]({{ '/modems/mercury/' | relative_url }}),
[Data2G]({{ '/modems/data2g/' | relative_url }}),
[Aether HF]({{ '/modems/aether-hf/' | relative_url }}) and ARDOP. It works the way an RMS Trimode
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
to **[k3jsj@arrl.net](mailto:k3jsj@arrl.net)**. The proposal provides **one slot for
wide band modems** (W1, up to 2800 Hz) and, above it, **three slots for 500 Hz modems**
(-1, CF and +1). The center slot's dial frequency is 7.115.400 on 40 m and 14.115.400 on
20 m, and there is at least 250 Hz of clear space between the edges of every slot. The
plan was updated on December 20, 2026: W1 now sits above the 20 m ACDS segment, and the
second wide slot (W2) was removed because it was too close to the SafecomLink PACTOR
calling frequency.

The proposed slots sit above the VarAC frequency band and below the SafecomLink PACTOR
band, to keep tests out of the way of regular VarAC traffic and of SafecomLink stations.

![Updated Modem Multiplexer frequency plan: W1 (up to 2.8 kHz, dial 7.1125 / 14.1125), then the -1, CF and +1 slots (CF dial 7.1154 / 14.1154), from 7.112 to 7.120 MHz on 40 m and 14.112 to 14.120 MHz on 20 m]({{ site.baseurl }}/images/2026/modem-multiplexer/modem-mux-frequency-plan-2026-12-20.png)

Figure 1 - The proposed Modem Multiplexer frequency plan for 40 m and 20 m. The bars show the
occupied signal.

To try the proposal, you can download it as a text file,
[modem-mux-frequency-plan.txt]({{ site.baseurl }}/downloads/modem-multiplexer/modem-mux-frequency-plan.txt){: download="modem-mux-frequency-plan.txt"},
and add it to the frequency drop-down list in VarAC or SafecomLink, so each slot can be
picked by name. The
[blog post]({% post_url 2026-12-20-modem-multiplexer-band-plan-update %}) has the full
slot table.

---

## Features

- **Trimode listening:** all your modems listen at the same time; the one that hears a
  call answers it.
- **Pick your transmit modem** on the status page, for each callsign, while it runs.
- **Winlink Express on ARDOP:** Winlink Express can use the ARDOP behind the multiplexer, in
  turn with VarAC (beta 5 or later).
- **Several callsigns** on one PC, each with its own VarAC and its own modems.
- **Setup wizard:** pick your callsign and modem programs. The wizard sets up the modems
  in the catalog (VARA HF, VARA FM, Mercury, Data2G, Aether and ARDOP): it chooses free
  ports and writes them into each modem's own settings files, backing up every file first.
  A modem you add to the catalog yourself is set up only as well as its catalog entry
  describes its settings file, so check the modem's settings before you go on the air.
- **Phones and tablets:** pair one with a QR code to watch the station, change the
  transmit modem and force a disconnect, over your home network or Tailscale.
- **Modem catalog and compatibility list:** the **Modems** page lists the modems the
  multiplexer knows, and which of them I have tested with VarAC, SafecomLink, Winlink
  Express, RMS Trimode, BPQ32 and QtTermTCP. Others have tested too; their feedback isn't
  in the list yet. **Check for updates** downloads newer lists.
- **New version notice:** once a day the multiplexer asks downloads.k3jsj.net whether there
  is a new version. It never downloads or installs one by itself, and you can switch the
  check off.
- **Scan for modems** finds the catalog's modem programs on your PC and adds them to a
  callsign.
- **Band plan page:** the [proposed band plan](#proposed-modem-multiplexer-frequency-plan)
  for testing on 40 m and 20 m, with a file to add to VarAC's or SafecomLink's frequency
  list.
- **Status page** in your browser or in a window of its own: each modem's link, signal
  report, speed, buffer and PTT, the radio's frequency and mode, a live event list, and
  buttons to force a disconnect, restart or shut down.
- **Configuration page** to change settings without editing files. A **Set *modem*'s
  ports** button writes the ports (and, for Data2G and Aether, the callsign) into the
  modem's own settings file, after showing what will change and keeping a dated backup.
- **Starts the modem programs** for you, if you want, and reports one that stops
  (not Mercury: see the known limits).
- **Traffic log** of everything VarAC, the multiplexer and the modems send each other,
  for reporting problems.

![Modem Multiplexer status page: N0CALL connected to N2CALL on VARA and transmitting, with Mercury, Data2G, ARDOP and Aether below]({{ site.baseurl }}/images/2026/modem-multiplexer/status-page-beta4.png)

Figure 2 - The status page in beta 4, with example callsigns: in a QSO on VARA, with VARA
picked as the transmit modem and Mercury, Data2G, ARDOP and Aether connected too.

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
- **Aether:** runs as a modem with VARA's interface. The multiplexer passes VarAC's
  broadcasts to it through its KISS port. In the December 2026 bench tests Aether sent
  everything queued before it disconnected, so unlike Mercury it needs no disconnect hold.
- **ARDOP** (ARDOP_Win, installed with Winlink Express): has an interface of its own, so the
  multiplexer translates between it and VarAC, Burst Mode included. ARDOP has nothing like
  VarAC's CQs, beacons and broadcasts, so the multiplexer sends them in its own format.
  Only stations running the Modem Multiplexer, beta 4 or later, with ARDOP see them.

All of the Data2G fix-ups passed on the test bench in December 2026, with two VarAC
stations on one PC.

### Known limits

- **Winlink Express on ARDOP** isn't tested yet with incoming calls, or with VarAC connected
  at the same time. While its ARDOP session is open, VarAC can't call and no other modem
  answers calls.
- **ARDOP can take a VARA signal for a call,** and a VARA broadcast arriving just then can
  be lost. Send it again. ARDOP isn't tested yet with weak signals or with ardopcf.
- **If you also use ARDOP in Winlink Express,** give the multiplexer its own copy of
  `ARDOP_Win.exe`, on another port such as 18900.
- **Aether** (seen with 0.3.0-beta.18, not tried again since): after a lost link, the
  answering station is told about 75 s late; a call cancelled after it was answered leaves
  the other station connected for about 2 minutes.
- **Close Aether before setting its ports** (in the wizard or on the configuration page).
  Aether saves its own settings when it closes, which would undo the change.
- **Data2G's signal reports jump.** Data2G's readings depend on the kind of burst, not
  on how strong the signal is: on the test bench, call and disconnect bursts read about
  40-50 dB and data bursts about 5-18 dB. So a report can be +48 on one QSO and +13 on
  the next. This has been reported to the Data2G author.
- **Data2G may send a beacon or broadcast late:** during a QSO, or while another
  station is transmitting, it holds it for up to a minute.
- **Start Mercury from its own shortcut, not from the multiplexer.** On my test bench,
  which uses VB-Audio loopback devices, Mercury started by the multiplexer crashed Windows
  Audio.
- **VB-Audio loopback devices** (Voicemeeter, VB-CABLE): install the latest version and turn
  off Windows' audio enhancements for them. That resolved the Windows Audio crashes on my
  test bench.
- **After Restart multiplexer, VarAC may give up reconnecting.** Reconnect it, or restart
  VarAC.
- **Windows may warn** the first time the program starts. The download is signed with my
  GnuPG key, but not with a Windows code-signing certificate.

The full list is in section 10 of the user guide.

---

## Requirements

- Windows 10 or 11.
- VarAC.
- At least one modem program: VARA HF or VARA FM, Mercury, Data2G, Aether HF (0.3.0 or
  later) or ARDOP_Win.
- Radio control as VarAC normally uses. To show the radio's frequency on the status page:
  FLRIG or Hamlib.
- All the modems on the same sound device for the radio.

---

## Download

**Version 0.1.0-beta5** (December 2026) - [release notes](https://github.com/VikingNation/modem-multiplexer-public/releases/tag/v0.1.0-beta5)

[modem-mux-0.1.0-beta5.zip](https://downloads.k3jsj.net/modem-multiplexer/modem-mux-0.1.0-beta5.zip) sha256:<code>7970bd8e9ddd9691a7b47ef21c8483416bb5db545b0cdc11ae0269ee1d024127</code>

[modem-mux-0.1.0-beta5.zip.sig](https://downloads.k3jsj.net/modem-multiplexer/modem-mux-0.1.0-beta5.zip.sig)

Unzip it into a folder of its own and run `Start-Mux-GUI.bat` (a window of its own) or
`Start-Mux-WebUI.bat` (your web browser). The first time, the setup wizard opens. The PDF
user guide is in the zip.

### What's new in beta 5

- **Winlink Express on the multiplexer's ARDOP,** in turn with VarAC. On the configuration
  page, set the ARDOP modem's **Winlink Express port** to 8200. Winlink Express keeps its
  usual settings. Section 3 of the user guide has the details.
- **Status page:** a **WINLINK (ARDOP)** line, and Winlink Express's calls shown like VarAC's.
- **Read every (s)** on the configuration page sets how often the radio's frequency is read
  from FLRIG or Hamlib.
- **User guide, new section 4.4:** how to share one radio between FLRIG and Winlink Express,
  with pictures.
- **Compatibility list:** I have now validated ARDOP with Winlink Express, and VARA HF and
  ARDOP with QtTermTCP.
- **The program's window** shows its log in color in Windows 10's older console.

All 381 automated tests pass. Two Winlink Express sessions on the air through the
multiplexer's ARDOP, in Burst Mode at 2400 Hz, both ended normally.

**Upgrading:** shut the multiplexer down, then unzip into your present folder, replacing its
files. Your `mux.toml` and the modems' settings files are not in the zip and are left as they
are. **From beta 3 or earlier,** also move a `mux.toml` that is beside the program to
`%APPDATA%\modem-mux\mux.toml`, where the new launchers look for it.

Earlier betas are still available from their release pages:
[beta 4](https://github.com/VikingNation/modem-multiplexer-public/releases/tag/v0.1.0-beta4),
[beta 3](https://github.com/VikingNation/modem-multiplexer-public/releases/tag/v0.1.0-beta3),
[beta 2](https://github.com/VikingNation/modem-multiplexer-public/releases/tag/v0.1.0-beta2)
and [beta 1](https://github.com/VikingNation/modem-multiplexer-public/releases/tag/v0.1.0-beta1).

🎬 **Watch the install and demo video** (see [Videos](#videos)).

### Verify the download

The zip, and the two programs inside it (`modem-mux.exe` and `mux-companion.exe`, each with
an `.asc` file), are signed with
[my GnuPG public key](https://keyserver.ubuntu.com/pks/lookup?search=K3JSJ%40arrl.net&fingerprint=on&op=index),
fingerprint `821A C544 6D1B 881F 285D 2FF6 A651 48C1 5EA5 530E`. The key's expiry date was
extended in December 2026, so fetch it again if you already have it. With GnuPG
([Gpg4win](https://gpg4win.org) on Windows):

```
gpg --keyserver keyserver.ubuntu.com --recv-keys 821AC5446D1B881F285D2FF6A65148C15EA5530E
```

```
gpg --verify modem-mux-0.1.0-beta5.zip.sig modem-mux-0.1.0-beta5.zip
```

In PowerShell, `Get-FileHash modem-mux-0.1.0-beta5.zip` shows the SHA-256 to compare with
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

VarAC, VARA, Mercury, Data2G, Aether and ARDOP are separate programs by their own authors,
with their own licenses. The Modem Multiplexer is not affiliated with or endorsed by any of them.

This software was created with the help of [Claude Code](https://claude.com/claude-code),
an AI coding assistant from Anthropic.
