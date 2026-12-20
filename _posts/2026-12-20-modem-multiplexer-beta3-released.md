---
layout: post
title: "Release: Modem Multiplexer v0.1.0-beta3 - Aether HF, a modem catalog and a band plan"
date: 2026-12-20
categories: [software]
tags: [software, varac, aether, data2g, modems, modem-multiplexer]
description: "Beta 3 of the Modem Multiplexer adds the Aether HF modem, a modem catalog with a compatibility list, a setup wizard that sets up the modems in the catalog, and a proposed band plan for testing on 40 m and 20 m."
image:
  path: /images/2026/modem-multiplexer/modem-mux-beta3-card.png
  alt: "\"Modem Multiplexer - Add more modems! v0.1.0-beta3\" title card over the VarAC window, with a diagram of VarAC talking to the Modem Multiplexer, which drives VARA, Mercury and Data2G on one radio with shared audio."
---

**Modem Multiplexer v0.1.0-beta3** is out. You can now run VARA, Mercury, Data2G and
**[Aether HF]({{ '/modems/aether-hf/' | relative_url }})** at the same time behind one
VarAC, on one radio, and answer whoever calls, on whichever modem they use.

👇 **Download beta 3 here:**
**[modem-mux-0.1.0-beta3.zip](https://github.com/VikingNation/modem-multiplexer-public/releases/download/v0.1.0-beta3/modem-mux-0.1.0-beta3.zip)**
([signature](https://github.com/VikingNation/modem-multiplexer-public/releases/download/v0.1.0-beta3/modem-mux-0.1.0-beta3.zip.sig),
[release notes](https://github.com/VikingNation/modem-multiplexer-public/releases/tag/v0.1.0-beta3),
[source code](https://github.com/VikingNation/modem-multiplexer-public))

## What's new

- **Aether HF support.** Aether 0.3.0 support has been added. I have also added support for a second callsign as a
  second *radio*, with its own settings file. This was done for audio loopback testing.
  Each modem in the multiplexer now has its own **Settings file**, so a
  second callsign can use Aether's second radio. A settings file that holds another
  callsign in your configuration is never changed.
- **A modem catalog and compatibility list.** The new **Modems** page lists the modems the
  multiplexer knows, and which of them have been tested with VarAC, SafecomLink, Winlink
  Express, RMS Trimode, BPQ32 and QtTermTCP. **Check for updates** downloads newer lists.
  The multiplexer never goes online by itself. You can add or edit modems yourself, and an
  update never overwrites your changes.
- **The setup wizard can now set up every modem in the catalog:** VARA HF, VARA FM,
  Mercury, Data2G and, new in beta 3, Aether. For each one, the catalog says which
  settings file holds the modem's ports (`VARA.ini`, `mercury.ini`, Aether's
  `station.toml` and so on). The wizard writes the ports, and the callsign for Data2G and
  Aether, into that file after making a backup. Aether keeps a separate settings file for
  each callsign (Aether calls each one a "radio"), so the wizard picks one that no other
  callsign is using, and you can choose a different one.

  **Not everything here has been tested yet.** Aether's settings have been checked
  through the multiplexer itself, but the wizard page for Aether hasn't yet been tried by
  hand. A modem you add to the catalog yourself, or one that arrives in a catalog update,
  is set up only as well as its catalog entry describes its settings file. Check the
  modem's own settings after running the wizard, before you go on the air.
- **Set a modem's ports from the configuration page.** A **Set *modem*'s ports** button
  writes the ports (and, for Data2G and Aether, the callsign) into the modem's own
  settings file. It shows what will change first, keeps a dated backup, and won't change
  the file while the modem is running.
- **Scan for modems** finds the catalog's modem programs on your PC and adds them to a
  callsign.
- **A Band plan page.** It shows the
  [proposed band plan for testing]({% post_url 2026-12-20-modem-multiplexer-band-plan-update %})
  on 40 m and 20 m: one wide slot and three 500 Hz slots, with each slot's dial and center
  frequency, a chart, and a file to add to VarAC's or SafecomLink's frequency list.
- The status page now says "Closed for business" after a shutdown.

## Tested

- All 194 automated tests pass.
- On the test bench, Aether to Aether through the multiplexer, behind two VarACs: QSOs,
  file transfers, VMail, broadcasts, ping and Pathfinder all came through byte-exact.
- Aether with VarAC is listed as **Works, with known issues** (below).

## Known issues

- **Aether (0.3.0-beta.18)**, reported to its developer:
  - after a lost link, the answering station is told about 75 s late;
  - a call cancelled after it was answered leaves the other station connected for about
    2 minutes;
  - a long broadcast goes out in one transmission of over 25 s, which VarAC cuts short on
    a real radio;
  - VarAC logs "Failed to read VARA version" (harmless).
- **Close Aether before setting its ports** in the wizard or on the configuration page.
  Aether saves its own settings when it closes, which would undo the change.
- The known issues from beta 2 still apply. The
  [Modem Multiplexer page]({{ '/software/modem-multiplexer' | relative_url }}#known-limits)
  has the full list.

## Upgrading from beta 2

1. Download the zip and check it with my GnuPG key (the
   [Modem Multiplexer page]({{ '/software/modem-multiplexer' | relative_url }}#verify-the-download)
   shows how).
2. Unzip it into your beta 2 folder, replacing its files. Your `mux.toml` and the modems'
   own settings files aren't in the zip, so your setup stays as it is.
3. **If you use Data2G:** its ports now go in its per-callsign settings file, not in its
   Arguments. If your Data2G still has `--command-port` and `--kiss-port` in Arguments,
   press **Set Data2G's ports** on the configuration page, which moves them into the
   file, then press **Save**.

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
