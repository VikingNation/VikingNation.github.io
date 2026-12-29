---
layout: post
title: "Release: Modem Multiplexer v0.1.0-beta5 - Winlink Express on ARDOP"
date: 2026-12-29
categories: [software]
tags: [software, varac, winlink, ardop, modems, modem-multiplexer]
description: "Beta 5 of the Modem Multiplexer lets Winlink Express use the multiplexer's ARDOP, in turn with VarAC, and the user guide shows how to share one radio between FLRIG and Winlink Express."
image:
  path: /images/2026/modem-multiplexer/modem-mux-beta5-card.jpg
  alt: "\"Modem Mux - WINLINK ARDOP Burst\" title card: the Modem Multiplexer logo, a green check mark, and the presenter pointing at the title."
---

> **Setting up Winlink Express on ARDOP?** Setting the **Winlink Express port** on the
> configuration page doesn't work in beta 5. Please
> [see the workaround below](#reported-bugs-and-workarounds).
{: .prompt-warning }

**Modem Multiplexer v0.1.0-beta5** is out. **Winlink Express** can now use the ARDOP behind
the multiplexer, in turn with VarAC.

👇 **Download beta 5 here:**
**[modem-mux-0.1.0-beta5.zip](https://downloads.k3jsj.net/modem-multiplexer/modem-mux-0.1.0-beta5.zip)**
([signature](https://downloads.k3jsj.net/modem-multiplexer/modem-mux-0.1.0-beta5.zip.sig),
[release notes](https://github.com/VikingNation/modem-multiplexer-public/releases/tag/v0.1.0-beta5),
[source code](https://github.com/VikingNation/modem-multiplexer-public))

{% include embed/youtube.html id='AgM4YDsubzQ' %}

## What's new

- **Winlink Express on ARDOP.** On the configuration page, set the ARDOP modem's **Winlink
  Express port** to 8200. Winlink Express keeps its usual settings. While its ARDOP session is
  open, VarAC can't call and no other modem answers calls. When you close the session, VarAC
  gets ARDOP back.
- **On the status page,** a **WINLINK (ARDOP)** line shows when Winlink Express is connected,
  and its calls show like VarAC's.
- **One radio for FLRIG and Winlink Express.** A new section of the user guide (4.4) shows,
  step by step and with pictures, how to share the radio's port between them.
- **Read every (s)** on the configuration page sets how often the radio's frequency is read
  from FLRIG or Hamlib.
- **An updated compatibility list.** I have now validated ARDOP with Winlink Express, and
  VARA HF and ARDOP with QtTermTCP.

![Modem Multiplexer beta 5 Modems page: the compatibility table of six modems and six client programs]({{ site.baseurl }}/images/2026/modem-multiplexer/modems-page-beta5.png)

Figure 1 - The compatibility list in beta 5.

## Reported bugs and workarounds

There is a bug in the user interface for setting the Winlink Express port for the ARDOP modem. This will be fixed in release v0.1.0-beta6. For now, you can enable this feature manually to get it working.

1. Close the Modem Multiplexer.
2. Open the file in Notepad:

   ```text
   notepad "%APPDATA%\modem-mux\mux.toml"
   ```

3. Find the ARDOP part. Add only the `host_port` line and leave the others as they are:

   <pre><code>name = "ARDOP"
   type = "ardop"
   cmd_port = [Your port here ... do not change]
   host_port = 8200</code></pre>

4. Save the file, close any ARDOP session in Winlink Express, and press **Restart multiplexer**.

## Tested

- All 381 automated tests pass.
- On the air: two Winlink Express sessions through the multiplexer's ARDOP, in Burst Mode at
  2400 Hz, both ended normally.

## Known issues

- **Winlink Express on ARDOP** isn't tested yet with incoming calls, or with VarAC connected
  at the same time.
- **Give the multiplexer its own copy of `ARDOP_Win.exe`,** on another port such as 18900.
  Section 3 of the user guide shows how.
- **ARDOP can take a VARA signal for a call,** and a VARA broadcast arriving just then can be
  lost. Send it again.
- The [Modem Multiplexer page]({{ '/software/modem-multiplexer' | relative_url }}#known-limits)
  has more.

## Upgrading

1. Download the zip and check it with my GnuPG key (the
   [Modem Multiplexer page]({{ '/software/modem-multiplexer' | relative_url }}#verify-the-download)
   shows how).
2. Shut the multiplexer down, then unzip into your present folder, replacing its files. Your
   `mux.toml` and the modems' own settings files aren't in the zip, so your setup stays as it
   is.
3. Start it with `Start-Mux-GUI.bat` or `Start-Mux-WebUI.bat`.

Coming from beta 3 or earlier? The
[software page]({{ '/software/modem-multiplexer' | relative_url }}#whats-new-in-beta-5) says
where your `mux.toml` goes.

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
