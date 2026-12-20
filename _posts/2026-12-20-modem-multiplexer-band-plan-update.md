---
layout: post
title: "Updated band plan for Modem Multiplexer testing"
date: 2026-12-20
categories: [software]
tags: [software, varac, modems, modem-multiplexer, frequencies, fcc]
description: "An updated proposed band plan for Modem Multiplexer testing on 40 m and 20 m. The wide slot W1 now sits above the 20 m automatically controlled digital station (ACDS) segment, and wide slot W2 has been removed because it was too close to the SafecomLink PACTOR calling frequency."
image:
  path: /images/2026/modem-multiplexer/modem-mux-frequency-plan-2026-12-20.png
  alt: "Updated Modem Multiplexer frequency plan: W1 (up to 2.8 kHz, dial 7.1125 / 14.1125), then the -1, CF and +1 slots (CF dial 7.1154 / 14.1154), from 7.112 to 7.120 MHz on 40 m and 14.112 to 14.120 MHz on 20 m."
---

I've released an **updated proposed band plan for testing the
[Modem Multiplexer]({{ '/software/modem-multiplexer' | relative_url }})** on 40 m and 20 m.
It replaces the
[first proposal]({% post_url 2026-12-18-modem-multiplexer-frequency-plan %}) from
December 18.

There are two changes:

- **Wide slot W1 moved up** so that, on 20 m, it sits entirely above the
  **automatically controlled digital station (ACDS) segment** in FCC Part 97.221(b) [2],
  14.1005 to 14.112 MHz. The old W1 reached down to 14.1118 MHz, 200 Hz inside that
  segment. The new W1 starts at 14.1126 MHz, 600 Hz above it.
- **Wide slot W2 was removed.** It was too close to the SafecomLink PACTOR calling
  frequency.

👇 **Download the updated plan here:**
**[modem-mux-frequency-plan.txt]({{ site.baseurl }}/downloads/modem-multiplexer/modem-mux-frequency-plan.txt){: download="modem-mux-frequency-plan.txt"}**

## Why a band plan?

To make it easier for operators to test the Modem Multiplexer, I've put together a
**recommended** set of frequencies. It's here to **help operators find each other**: if
you want to test a new modem, you and the station you're testing with have a common place
to start looking.

It's a recommendation, not a reservation. The FCC rules are clear that nobody owns a
frequency. Part 97.101(b) says:

> "Each station licensee and each control operator must cooperate in selecting
> transmitting channels and in making the most effective use of the amateur service
> frequencies. No frequency will be assigned for the exclusive use of any station."
> &mdash; 47 CFR 97.101(b) [1]

So please **listen before you transmit**. If a slot is in use, pick another slot or select
another open frequency.

## The updated plan

The plan now has **one slot for wide band modems** (W1, up to 2800 Hz) and, above it,
**three slots for 500 Hz modems** (-1, CF and +1, 750 Hz apart). There is at least 250 Hz
of clear space between the edges of every slot.

![Updated Modem Multiplexer frequency plan: W1 (up to 2.8 kHz, dial 7.1125 / 14.1125), then the -1, CF and +1 slots (CF dial 7.1154 / 14.1154), from 7.112 to 7.120 MHz on 40 m and 14.112 to 14.120 MHz on 20 m]({{ site.baseurl }}/images/2026/modem-multiplexer/modem-mux-frequency-plan-2026-12-20.png)

Figure 1 - The updated Modem Multiplexer frequency plan. The bars show the occupied signal.

Set your radio to the **dial frequency** in USB. The **center frequency** is where the
middle of the signal lands, with the modem's audio centered at 1500 Hz.

### 20 m

| Slot | Width | Dial frequency (USB) | Center frequency |
|------|-------|---------------------:|-----------------:|
| W1 | up to 2800 Hz | 14.112.500 | 14.114.000 |
| -1 | 500 Hz | 14.114.650 | 14.116.150 |
| CF | 500 Hz | 14.115.400 | 14.116.900 |
| +1 | 500 Hz | 14.116.150 | 14.117.650 |

### 40 m

| Slot | Width | Dial frequency (USB) | Center frequency |
|------|-------|---------------------:|-----------------:|
| W1 | up to 2800 Hz | 7.112.500 | 7.114.000 |
| -1 | 500 Hz | 7.114.650 | 7.116.150 |
| CF | 500 Hz | 7.115.400 | 7.116.900 |
| +1 | 500 Hz | 7.116.150 | 7.117.650 |

On 40 m the ACDS segment is 7.100 to 7.105 MHz, so W1 was already well clear of it. The
40 m slots moved by the same amounts as the 20 m slots so that both bands keep the same
layout.

## How the plan fits with VarAC traffic

My [latest analysis of VarAC slot usage]({% post_url 2026-12-20-varac-slot-analysis-through-week85 %})
looked at 20,913 VarAC Wednesday check-ins on 40 m and 20 m over 85 weeks. It showed that:

- **VarAC traffic stays on VarAC's own slots.** 99.5% of 20 m check-ins and 96.7% of 40 m
  check-ins landed exactly on one of VarAC's 11 slots, from 7.101.250 / 14.101.250 to
  7.108.750 / 14.108.750 (dial).
- **The top VarAC slot is one of the quietest.** Slot +5 carried only 3.5% of check-ins on
  20 m and 4.0% on 40 m. Its signal is centered near 7.1103 / 14.1103 MHz, more than 2 kHz
  below the bottom of W1.
- **Very little VarAC Wednesday traffic lands above VarAC's slots on 20 m.** Only 43 of
  11,387 check-ins on 20 m (0.4%) came in above slot +5. But 29 of those were received on
  dial frequencies inside this plan: 15 on 14.115.000, 10 on 14.112.500 (W1's dial) and 4
  on 14.113.000.
- **On 40 m, one frequency to watch.** A group of gateways in the US Southeast received
  251 check-ins on 7.110.000 (dial). That signal sits near 7.1115 MHz, about 1 kHz below
  the bottom of W1. About 30 more 40 m check-ins were received inside this plan's range,
  most of them on 7.113.000 and 7.112.250.

So the Modem Multiplexer slots sit above where almost all VarAC Wednesday traffic happens,
and below the SafecomLink PACTOR calling frequency. A few dozen check-ins over 85 weeks
were received on these frequencies, though, which is one more reason to **listen before
you transmit**.

## Try it in VarAC or SafecomLink

Download
[modem-mux-frequency-plan.txt]({{ site.baseurl }}/downloads/modem-multiplexer/modem-mux-frequency-plan.txt){: download="modem-mux-frequency-plan.txt"}
and add it to the frequency drop-down list in VarAC or SafecomLink. Each slot shows up by
name, such as "20m - MUX Slot CF". If you added the first proposal, **replace those
entries**: the old W2 is gone and every other slot has moved.

The Modem Multiplexer's own **Band plan** page shows the same chart and tables starting
with v0.1.0-beta3.

## Please test responsibly

Please keep testing experimental modems **peer-to-peer**, with another operator present
as control operator, as the ARSFI has asked. The
[Modem Multiplexer page]({{ '/software/modem-multiplexer' | relative_url }}#testing-experimental-modems-on-the-air)
has their full request.

## Tell me what you think

This is still a proposal, and it will keep changing based on what I hear from you. Please
send comments, suggestions and objections to **[k3jsj@arrl.net](mailto:k3jsj@arrl.net)**,
including other activity you hear on these frequencies.

## References

1. [eCFR :: 47 CFR 97.101 -- General standards](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-D/part-97/subpart-B/section-97.101){:target="_blank" rel="noopener noreferrer"}
2. [eCFR :: 47 CFR 97.221 -- Automatically controlled digital station](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-D/part-97/subpart-C/section-97.221){:target="_blank" rel="noopener noreferrer"}
3. [FCC Part 97.221, automatic control, and location of WINLINK & VarAC gateways]({% post_url 2026-12-05-fcc-97-221-automatic-control-varac %})

73,<br>
Jason, K3JSJ
