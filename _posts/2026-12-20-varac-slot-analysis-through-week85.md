---
layout: post
title: "VarAC slot usage on 20 m and 40 m"
date: 2026-12-20
categories: [hamradio, varac]
tags: [varac, varac-wednesday, frequencies, slots, 40m, 20m, operating-tips]
description: "An analysis of 20,913 VarAC Wednesday check-ins on 40 m and 20 m over 85 weeks. Slots -1 and +1 carry 40% of the traffic, the calling frequency carries less than 1%, and the outer slots are much quieter."
image:
  path: /images/2026/varac-wednesday-slots/varac-wednesday-slot-histogram.png
  alt: "Histogram of VarAC Wednesday check-ins by VarAC slot on 20 m and 40 m. Slots -1 and +1 each carry about 20% of check-ins, the calling frequency carries 0.8%, and the outer slots -5 and +5 carry 3 to 4%."
---

Every VarAC Wednesday check-in that reaches our inbox carries a little piece of data in
its email footer: the frequency the gateway received it on. After 85 weeks of VarAC
Wednesday, that adds up to more than 20,000 check-ins on 40 m and 20 m, so I wanted to
know: **which slots are operator using?**

## How VarAC slots work

In VarAC you make your call on the **calling frequency** (CF): 14.105.000 on 20 m and
7.105.000 on 40 m. The QSO then moves off the calling frequency, QSY, to a **slot**, so the
calling frequency stays clear for the next station.

Slots are **750 Hz apart** (the `SlotStepHz=750` setting in VarAC). The
frequencies that VarAC will auto-QSY to by default are listed in
`VarAC_auto_qsy_allowed_frequencies.conf`:

- **20 m:** 14.101.250 to 14.108.750
- **40 m:** 7.101.250 to 7.108.750

That's five slots below the calling frequency and five slots above it, slots **-5 to +5**.
These are **dial frequencies** in USB.

| Slot | 20 m dial | 40 m dial |
|-----:|----------:|----------:|
| -5 | 14.101.250 | 7.101.250 |
| -4 | 14.102.000 | 7.102.000 |
| -3 | 14.102.750 | 7.102.750 |
| -2 | 14.103.500 | 7.103.500 |
| -1 | 14.104.250 | 7.104.250 |
| **CF** | **14.105.000** | **7.105.000** |
| +1 | 14.105.750 | 7.105.750 |
| +2 | 14.106.500 | 7.106.500 |
| +3 | 14.107.250 | 7.107.250 |
| +4 | 14.108.000 | 7.108.000 |
| +5 | 14.108.750 | 7.108.750 |

## The data

I used the VarAC Wednesday database: every valid check-in from **May 7, 2025 through
December 16, 2026 (85 weeks)**. For each one I took the "RECEIVED ON" frequency the
gateway wrote into the message and matched it to a slot.

- **20 m:** 11,387 check-ins. 11,332 (99.5%) landed exactly on a slot.
- **40 m:** 9,907 check-ins. 9,581 (96.7%) landed exactly on a slot.

The histograms below show only the check-ins that landed on a slot. Check-ins on other
bands (80 m, 30 m, 10 m, 2 m, satellite and so on) are not included.

## Slots -1 and +1 do most of the work

![Histogram of VarAC Wednesday check-ins by VarAC slot on 20 m and 40 m. Slots -1 and +1 each carry about 20% of check-ins, the calling frequency carries 0.8%, and the outer slots -5 and +5 carry 3 to 4%.]({{ site.baseurl }}/images/2026/varac-wednesday-slots/varac-wednesday-slot-histogram.png)

Figure 1 - VarAC Wednesday check-ins by slot on 20 m and 40 m.

The two bands look almost the same:

- **Slots -1 and +1 carry 40% of all check-ins** on both bands, about 20% each.
- **The calling frequency carries less than 1%** (0.8% on both bands). Nearly everyone
  moves off the calling frequency to send their check-in. Nice operating, everyone!
- **The outer slots are quiet.** Slots ±4 and ±5 together carry 19% of the check-ins on
  20 m and 17% on 40 m. Slot -5 on 40 m carries just 3%.
- **The slots above the calling frequency are busier than the slots below it.** Slots
  +2 to +5 carried 3,871 check-ins on 20 m, compared with 2,834 on slots -2 to -5. On
  40 m it was 3,173 above and 2,498 below.

| Slot | 20 m check-ins | 20 m share | 40 m check-ins | 40 m share |
|-----:|---------------:|-----------:|---------------:|-----------:|
| -5 | 446 | 3.9% | 285 | 3.0% |
| -4 | 512 | 4.5% | 386 | 4.0% |
| -3 | 907 | 8.0% | 812 | 8.5% |
| -2 | 969 | 8.6% | 1,015 | 10.6% |
| -1 | 2,263 | 20.0% | 1,895 | 19.8% |
| **CF** | **92** | **0.8%** | **81** | **0.8%** |
| +1 | 2,272 | 20.0% | 1,934 | 20.2% |
| +2 | 1,397 | 12.3% | 1,135 | 11.8% |
| +3 | 1,269 | 11.2% | 1,054 | 11.0% |
| +4 | 811 | 7.2% | 596 | 6.2% |
| +5 | 394 | 3.5% | 388 | 4.0% |
| **Total** | **11,332** | | **9,581** | |

## We're spreading out

As VarAC Wednesday has grown, check-ins have moved further from the calling frequency.

![Share of 20 m and 40 m check-ins by distance from the calling frequency, per quarter. The share on slots ±1 falls from 62% in 2025 Q2 to 45% in 2025 Q3 and 36% in 2026 Q4, while the share on slots ±2 grows from 12% to 25%.]({{ site.baseurl }}/images/2026/varac-wednesday-slots/varac-wednesday-slot-spread-by-quarter.png)

Figure 2 - Share of 20 m and 40 m check-ins by distance from the calling frequency, per quarter.

In our first weeks (spring 2025, only 359 check-ins), 62% of check-ins used slots ±1. By
the second half of 2025 that was down to the low 40s, and this quarter it is 36%. Slots
±2 gained the most, growing from 12% to 25%. Slots ±4 and ±5 together have stayed at
about 18 to 20% since the fall of 2025.

## Off the slot grid

A small number of check-ins came in on frequencies that aren't VarAC slots:

- **40 m:** 326 check-ins. Most of them (251) were on **7.110.000**, received by a group
  of gateways in the US Southeast. The rest were scattered between 7.042 and 7.120 MHz.
- **20 m:** 55 check-ins, mostly between 14.110 and 14.122 MHz.

A handful were a few Hz off a slot (for example 7.105.001 or 14.104.960), which looks like
a radio or CAT setting rather than a choice of frequency.

## What this means on the air

- **Slots ±1 are the busiest place on the band on a Wednesday.** If you hear a QSO on
  slot -1 or +1, there's no need to wait: slots ±2 and ±3 carry far fewer check-ins, and
  ±4 and ±5 are quieter still.
- **Keep the calling frequency clear.** We're already doing a great job of this; let's
  keep it that way.
- **Stay inside the slot range.** Slots -5 to +5 are the range VarAC allows for auto-QSY
  by default. A frequency outside it, like 7.110.000, will be rejected by a station
  that has auto-QSY turned on with the default settings.

Thanks to everyone who checks in each week. Your check-ins made this analysis possible.

73,<br>
Jason, K3JSJ
