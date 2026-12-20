---
layout: post
title: "A proposed plan for Modem Multiplexer testing on 40 m and 20 m"
date: 2026-12-18
categories: [software]
tags: [software, varac, modems, modem-multiplexer, frequencies]
description: "A proposed frequency plan for testing new modems with the Modem Multiplexer: three 500 Hz slots and two wide band slots (up to 2800 Hz) on 40 m and 20 m, above the VarAC band and below the SafecomLink PACTOR band. Comments are welcome at k3jsj@arrl.net."
image:
  path: /images/2026/modem-multiplexer/modem-mux-frequency-plan.png
  alt: "Proposed Modem Multiplexer frequency plan: VarAC, then W1 (up to 2.8 kHz), the -1, CF and +1 slots, W2 (up to 2.8 kHz), then SafecomLink, from 7.112 to 7.120 MHz on 40 m and 14.112 to 14.120 MHz on 20 m."
---

> **Update, December 20, 2026:** this plan has been replaced. See the
> [updated band plan for Modem Multiplexer testing]({% post_url 2026-12-20-modem-multiplexer-band-plan-update %}).
> The slots below are kept for reference only.

Testing a new modem takes two stations on the same frequency at the same time. To make
that easier, I'm **proposing a frequency plan for
[Modem Multiplexer]({{ '/software/modem-multiplexer' | relative_url }}) testing** on
40 m and 20 m, so testers have a common place to meet.

**This is a proposal, not a settled plan, and I'd like your input.** Do the slots sit in
the right place? Are they the right width? Would they get in anyone's way on your part of
the band? Please email your comments to **[k3jsj@arrl.net](mailto:k3jsj@arrl.net)**.

👇 **Download the proposed plan here:**
**[modem-mux-frequency-plan.txt]({{ site.baseurl }}/downloads/modem-multiplexer/modem-mux-frequency-plan.txt){: download="modem-mux-frequency-plan.txt"}**

## Five slots on each band

The proposal has:

- **Three slots for 500 Hz modems:** -1, CF (the center slot) and +1, 750 Hz apart.
- **Two slots for wide band modems:** W1 and W2, each up to 2800 Hz wide.

There is 250 Hz of clear space between the edges of every slot, so stations in
neighbouring slots don't step on each other.

![Proposed Modem Multiplexer frequency plan: VarAC, then W1 (up to 2.8 kHz), the -1, CF and +1 slots, W2 (up to 2.8 kHz), then SafecomLink, from 7.112 to 7.120 MHz on 40 m and 14.112 to 14.120 MHz on 20 m]({{ site.baseurl }}/images/2026/modem-multiplexer/modem-mux-frequency-plan.png)

Figure 1 - The proposed Modem Multiplexer frequency plan. The bars show the occupied signal.

## Where it sits

The proposed slots sit **above the VarAC frequency band and below the SafecomLink PACTOR
band**. The aim is to keep tests out of the way of regular VarAC traffic and of SafecomLink stations, and well
away from the 40 m Winlink RMS gateway and ACDS sub-band at 7.100 to 7.105 MHz.

## The proposed slots

Set your radio to the **dial frequency** in USB. The **center frequency** is where the
middle of the signal lands, with the modem's audio centered at 1500 Hz.

### 20 m

| Slot | Width | Dial frequency (USB) | Center frequency |
|------|-------|---------------------:|-----------------:|
| W1 | up to 2800 Hz | 14.111.700 | 14.113.200 |
| -1 | 500 Hz | 14.113.600 | 14.115.100 |
| CF | 500 Hz | 14.114.350 | 14.115.850 |
| +1 | 500 Hz | 14.115.100 | 14.116.600 |
| W2 | up to 2800 Hz | 14.117.000 | 14.118.500 |

### 40 m

| Slot | Width | Dial frequency (USB) | Center frequency |
|------|-------|---------------------:|-----------------:|
| W1 | up to 2800 Hz | 7.111.700 | 7.113.200 |
| -1 | 500 Hz | 7.113.600 | 7.115.100 |
| CF | 500 Hz | 7.114.350 | 7.115.850 |
| +1 | 500 Hz | 7.115.100 | 7.116.600 |
| W2 | up to 2800 Hz | 7.117.000 | 7.118.500 |

## Try it in VarAC or SafecomLink

If you'd like to try the proposal, you can download
[modem-mux-frequency-plan.txt]({{ site.baseurl }}/downloads/modem-multiplexer/modem-mux-frequency-plan.txt){: download="modem-mux-frequency-plan.txt"}
and add it to the frequency drop-down list in VarAC or SafecomLink. Each slot then shows
up by name, such as "20m - MUX Slot CF", so you and the station you're testing with can
pick the same one.

## Please test responsibly

Please keep testing experimental modems **peer-to-peer**, with another operator present
as control operator, as the ARSFI has asked. The
[Modem Multiplexer page]({{ '/software/modem-multiplexer' | relative_url }}#testing-experimental-modems-on-the-air)
has their full request.

## Tell me what you think

This plan will change based on what I hear from you. Please send comments, suggestions
and objections to **[k3jsj@arrl.net](mailto:k3jsj@arrl.net)**. That includes other
frequencies, other slot widths, or other activity already on these frequencies.

If something in the Modem Multiplexer itself doesn't work, please open an
[issue on GitHub](https://github.com/VikingNation/modem-multiplexer-public/issues) or use my
[support request form](https://docs.google.com/forms/d/e/1FAIpQLSdbSc06EE1WUObzECayfRRte3q-nRSqi2uRIJt0SdEFJI0T0g/viewform?usp=publish-editor).

73,

Jason, K3JSJ
