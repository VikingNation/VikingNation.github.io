---
layout: post
title: "Ham Radio Modem BIG BOARD, Part 2: The Modems"
date: 2026-12-05 12:30:00 -0500
categories: [hamradio, modems]
tags: [vara, mercury, data2g, aether, xara, verityrf, opennmsmodem, vardefm, halcyon, speedbird, modem73, oso-modem, big-board]
description: "Part 2 of the Ham Radio Modem BIG BOARD series. Twelve ham radio soundcard modems, from VARA to the newest open-source projects, and the new MODEMS BIG BOARD that tracks them: band, licence, status, platform, and who each one can actually talk to on the air."
image:
  path: /images/2026/ham-modem-big-board/ham-modem-big-board-part2-modems.png
  alt: "\"Modem BIG Board, Part 2 - Modems\" title card: a speedway qualifying-order pylon listing the 12 modems, 01 VARA through 12 oso-modem, with a crew member holding a tablet and an IndyCar on pit lane."
---

**BLUF:** There are now **12 modems** on the [MODEMS BIG BOARD](/modems/){:target="_blank" rel="noopener noreferrer"}, and **11 of them are open source**. Most of the new ones copy VARA's *host interface* (TCP 8300/8301), so Winlink, Pat, VarAC and Trimode can drive them unchanged. That does **not** mean they speak VARA over the air. Only VARA itself, the XARA family, VerityRF and opennmsmodem (plus SPEEDBIRD's VARA HF mode) can work an existing VARA station on RF.
{: .prompt-info }

{% include embed/youtube.html id='NE-qWGw5Ur0' %}

<a href="https://youtu.be/NE-qWGw5Ur0" target="_blank" rel="noopener noreferrer">Watch on YouTube: Modem BIG BOARD Part-2 : The Modem race</a>

## About the BIG BOARD series

- [**Part 1: The Networks**]({% post_url 2026-12-05-ham-modem-big-board-part1-networks %})
- **Part 2: The Modems** (this post)
- **Part 3: Keys to Success** (coming soon)

All figures are a snapshot as of **5 December 2026**.

## The MODEMS BIG BOARD
{: #the-modems-at-a-glance }

I've created the **[MODEMS BIG BOARD](/modems/){:target="_blank" rel="noopener noreferrer"}** on this site to track these modems over time. It started with the 12 modems from this post. Each modem has its own page with its band, licence, status, platform, who it can talk to on the air, and how your software drives it. Each page also has a change log and a last-updated date, so you can see what has changed since this snapshot.

The **"On-air talks to"** column on the board tells you whether an existing VARA gateway can work you.

The modem scene is moving fast, and the board is only as good as the information behind it. If you're a modem developer or a member of the community and you have a correction, a new release, on-air test results, or a modem that should be on the board, please send it in. Email me at [k3jsj@arrl.net](mailto:k3jsj@arrl.net?subject=MODEM%20BOARD%20UPDATE) with the subject line **"MODEM BOARD UPDATE"**.

[Open the MODEMS BIG BOARD](/modems/){:target="_blank" rel="noopener noreferrer"}
{: .prompt-tip }

## Next up

Part 3 will cover the keys to success: what it takes for any of these modems and networks to actually catch on.

## Sources

Snapshot 5 Dec 2026. Sources: project READMEs, the Winlink VARA download directory, verityrf.com, opennmsmodem coverage, modem73.app, the oso-modem white paper at va3oso.ca, winlink.org, varac-hamradio.com and speedbird.io. Where a project publishes no on-air result, its page on the [MODEMS BIG BOARD](/modems/){:target="_blank" rel="noopener noreferrer"} says so. "VARA-compatible" always specifies host interface vs. on-air waveform.

## Related posts

- [Ham Radio Modem BIG BOARD, Part 1: The Networks]({% post_url 2026-12-05-ham-modem-big-board-part1-networks %})
- [VARA Timeline, Fall 2026]({% post_url 2026-11-21-vara-timeline-fall-2026 %})
- [How many Winlink RMS gateways the VARA 1/1/2027 change could affect]({% post_url 2026-11-14-winlink-rms-vara-exposure %})
