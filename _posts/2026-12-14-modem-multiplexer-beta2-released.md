---
layout: post
title: "Release: Modem Multiplexer v0.1.0-beta2 - Data2G keeps its sound devices"
date: 2026-12-14
categories: [software]
tags: [software, varac, data2g, modems, modem-multiplexer]
description: "Beta 2 of the Modem Multiplexer fixes a bug in beta 1 that cleared Data2G's sound devices every time the multiplexer started it. Data2G now keeps the devices you pick, and the old behaviour is a setting you can turn on if you need it."
image:
  path: /images/2026/modem-multiplexer/modem-mux-beta2-card.png
  alt: "\"Modem Multiplexer - Add more modems! v0.1.0-beta2\" title card over the VarAC window, with a diagram of VarAC talking to the Modem Multiplexer, which drives VARA, Mercury and Data2G on one radio with shared audio."
---

**Modem Multiplexer v0.1.0-beta2** is out. It fixes one bug from
[beta 1]({% post_url 2026-12-12-modem-multiplexer-beta1-released %}), and if you use
[Data2G]({{ '/modems/data2g/' | relative_url }}) you'll want it.

👇 **Download beta 2 here:**
**[modem-mux-0.1.0-beta2.zip](https://github.com/VikingNation/modem-multiplexer-public/releases/download/v0.1.0-beta2/modem-mux-0.1.0-beta2.zip)**
([signature](https://github.com/VikingNation/modem-multiplexer-public/releases/download/v0.1.0-beta2/modem-mux-0.1.0-beta2.zip.sig),
[release notes](https://github.com/VikingNation/modem-multiplexer-public/releases/tag/v0.1.0-beta2),
[source code](https://github.com/VikingNation/modem-multiplexer-public))

## The bug: Data2G forgot its sound devices

In beta 1, each time the multiplexer (or `Start-Data2G.bat`) started Data2G, it took the
input and output sound devices out of Data2G's settings file. So every time Data2G started,
you had to pick your sound devices again in its window.

That was a workaround I used during development, when Data2G hung at start-up with a
VB-Audio loopback cable on my test bench. It should not have been left on in the public
release
([issue #1](https://github.com/VikingNation/modem-multiplexer-public/issues/1)).

## The fix

- **Data2G now keeps the sound devices you pick.** Set them once in the Data2G window and
  they stay.
- **The old behaviour is now a setting, off by default.** If Data2G hangs at start-up on a
  saved sound device, set `clear_sound_devices = true` on the Data2G modem in your
  configuration, or tick **Clear sound devices before start** on the configuration page.
  `Start-Data2G.bat` follows the same setting.

If you relied on the devices being cleared in beta 1, for example with a VB-Audio loopback
cable, turn that setting on after you upgrade.

## Upgrading from beta 1

Download the zip, check it with my GnuPG key (the
[Modem Multiplexer page]({{ '/software/modem-multiplexer' | relative_url }}#verify-the-download)
shows how), and replace your beta 1 files with the new ones. Your `mux.toml` and the
modems' own settings files aren't in the zip, so your setup stays as it is.

You don't need to change your `mux.toml`: with no `clear_sound_devices` line, the sound
devices are kept. Beta 1 already took them out of Data2G's settings file the last time it
started Data2G, so **pick your sound devices in the Data2G window one last time** after
upgrading. From then on, Data2G keeps them.

Nothing else has changed since beta 1: the features and known limits are the same. The
[Modem Multiplexer page]({{ '/software/modem-multiplexer' | relative_url }}) has the full
details.

## Please test responsibly

Please keep testing experimental modems **peer-to-peer**, with another operator, on
authorized frequencies **away from the Winlink RMS gateway and ACDS sub-bands**, as the
ARSFI has asked.

If something doesn't work, please open an
[issue on GitHub](https://github.com/VikingNation/modem-multiplexer-public/issues) with the
traffic log, or use my
[support request form](https://docs.google.com/forms/d/e/1FAIpQLSdbSc06EE1WUObzECayfRRte3q-nRSqi2uRIJt0SdEFJI0T0g/viewform?usp=publish-editor).

73,

Jason, K3JSJ
