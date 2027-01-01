---
layout: post
title: "Bug in Modem Multiplexer v0.1.0-beta5: how to enable Winlink Express on ARDOP"
date: 2026-12-29 11:41:00 -0500
categories: [software]
tags: [software, winlink, ardop, modems, modem-multiplexer]
description: "The Winlink Express port for ARDOP can't be set on the configuration page in beta 5. A short manual workaround gets it going until beta 6."
image:
  path: /images/2026/modem-multiplexer/modem-mux-beta5-bug-card.jpg
  alt: "\"Update video - Modem Mux - How to enable WINLINK ARDOP Burst\" title card: the Modem Multiplexer logo, a green check mark, a red bug, and the presenter pointing at the title."
---

There is a bug in **Modem Multiplexer v0.1.0-beta5**. Setting the **Winlink Express port** for
the ARDOP modem on the configuration page doesn't work, so Winlink Express can't use the
multiplexer's ARDOP until you set the port by hand.

The workaround is to add one line to your `mux.toml` file and restart the multiplexer.

👉 **[See the steps in the beta 5 release post]({% post_url 2026-12-29-modem-multiplexer-beta5-released %}#reported-bugs-and-workarounds)**

## Video: how to enable Winlink ARDOP

{% include embed/youtube.html id='xCg-nwZ4dj8' %}

<a href="https://youtu.be/xCg-nwZ4dj8" target="_blank" rel="noopener noreferrer">Watch on YouTube: ModemMux Beta5 Bug - How to enable WINLINK ARDOP Burst Mode</a>

## Who needs this

- **You use Winlink Express on ARDOP through the multiplexer:** follow the workaround.
- **You don't:** there is nothing to change.

The bug will be fixed in **v0.1.0-beta6**.

If the workaround doesn't work for you, please open an
[issue on GitHub](https://github.com/VikingNation/modem-multiplexer-public/issues).

73,

Jason, K3JSJ
