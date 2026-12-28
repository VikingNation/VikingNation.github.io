---
layout: post
title: "Release: Modem Multiplexer v0.1.0-beta4 - ARDOP, phones and tablets"
date: 2026-12-28
categories: [software]
tags: [software, varac, ardop, modems, modem-multiplexer]
description: "Beta 4 of the Modem Multiplexer adds ARDOP, control from a phone or tablet, a window of its own, the radio's frequency on the status page, and a notice when a new version is out."
image:
  path: /images/2026/modem-multiplexer/modem-mux-beta4-card.jpg
  alt: "\"Modem Multiplexer - Add more modems! v0.1.0-beta4\" title card: Jason, K3JSJ, in front of the VarAC window and a diagram of VarAC talking to the Modem Multiplexer."
---

**Modem Multiplexer v0.1.0-beta4** is out. You can now run VARA, Mercury, Data2G,
Aether HF and, new in this release, **ARDOP**
at the same time behind one VarAC, on one radio, and answer whoever calls, on whichever
modem they use.

👇 **Download beta 4 here:**
**[modem-mux-0.1.0-beta4.zip](https://downloads.k3jsj.net/modem-multiplexer/modem-mux-0.1.0-beta4.zip)**
([signature](https://downloads.k3jsj.net/modem-multiplexer/modem-mux-0.1.0-beta4.zip.sig),
[release notes](https://github.com/VikingNation/modem-multiplexer-public/releases/tag/v0.1.0-beta4),
[source code](https://github.com/VikingNation/modem-multiplexer-public))

{% include embed/youtube.html id='ubvcKMAmCV4' %}

## What's new

- **ARDOP support.** The multiplexer now works with ARDOP_Win, which is installed with
  Winlink Express: calls, chat, files, VMail, CQs, beacons, broadcasts and Pathfinder with
  VarAC, including ARDOP's Burst Mode. ARDOP has nothing like VarAC's CQs, beacons and
  broadcasts, so the multiplexer sends them in its own format. Only stations running
  beta 4 or later with ARDOP will see them.
- **Phones and tablets.** Scan a QR code to pair your phone, then watch the station, change
  the transmit modem or force a disconnect from anywhere in the house, or from farther away
  with Tailscale. Nothing is opened to your home network until you add a device, and
  Tailscale is off until you switch it on. A device that isn't paired sees only the pairing
  page.
- **A window of its own.** `Start-Mux-GUI.bat` opens the multiplexer in its own window.
  Closing that window also shuts down the multiplexer and its modem programs. If you prefer
  your web browser, use `Start-Mux-WebUI.bat`. The two replace `Start-Mux.bat`.
- **The radio's frequency and mode** on the status page, read from FLRIG or Hamlib.
- **Color schemes,** including a red one for night.
- **A notice when a new version is out.** Once a day the multiplexer asks my website whether
  there is a new version. It never downloads or installs one by itself, and you can switch
  the check off.
- **A better setup wizard.** It sets up ARDOP, asks whether Aether is on HF or FM, and sets
  the version answer VarAC expects, so new configurations no longer log "Failed to read VARA
  version".
- **An updated compatibility list.** I have validated every modem in the list with VarAC and
  SafecomLink, and VARA HF and VARA FM with Winlink Express too. Others in the community have
  tested as well; their feedback isn't in the list yet.

![Modem Multiplexer beta 4 status page: N0CALL connected to N2CALL on VARA and transmitting, with Mercury, Data2G, ARDOP and Aether below]({{ site.baseurl }}/images/2026/modem-multiplexer/status-page-beta4.png)

Figure 1 - The beta 4 status page, with example callsigns.

## Tested

- All 367 automated tests pass.
- On the test bench with two VarACs: calls and files on ARDOP, Data2G, Aether and Mercury,
  with files arriving byte-exact; VARA calls and broadcasts; ARDOP beside VARA; and a phone
  over Wi-Fi and Tailscale.
- The radio display was tested with simulated FLRIG and Hamlib servers, not a real radio.

## Known issues

- **If you also use ARDOP in Winlink Express,** give the multiplexer its own copy of
  `ARDOP_Win.exe`.
- The [Modem Multiplexer page]({{ '/software/modem-multiplexer' | relative_url }}#known-limits)
  has the full list.

## Upgrading from beta 3

1. Download the zip and check it with my GnuPG key (the
   [Modem Multiplexer page]({{ '/software/modem-multiplexer' | relative_url }}#verify-the-download)
   shows how). I extended the key's expiry date this month, so fetch it again if you already
   have it.
2. Shut the multiplexer down, then unzip into your beta 3 folder, replacing its files. Your
   `mux.toml` and the modems' own settings files aren't in the zip, so your setup stays as it
   is.
3. **Check where your `mux.toml` is.** The new launchers use `%APPDATA%\modem-mux\mux.toml`.
   If yours is beside the program, move it there.
4. Start it with `Start-Mux-GUI.bat` or `Start-Mux-WebUI.bat`.

Beta 3's own **Check for updates** can't read the new modem catalog, so update the program
first.

## Please test responsibly

Please keep testing experimental modems **peer-to-peer**, with another operator, on
authorized frequencies **away from the Winlink RMS gateway and ACDS sub-bands**, as the
ARSFI has asked. The
[proposed band plan]({% post_url 2026-12-20-modem-multiplexer-band-plan-update %}) gives
testers a common place to meet.

If something doesn't work, please open an
[issue on GitHub](https://github.com/VikingNation/modem-multiplexer-public/issues) with the
traffic log, or use my
[support request form](https://docs.google.com/forms/d/e/1FAIpQLSdbSc06EE1WUObzECayfRRte3q-nRSqi2uRIJt0SdEFJI0T0g/viewform?usp=publish-editor).

73,

Jason, K3JSJ
