---
layout: post
title: "FCC Part 97.221, automatic control, and location of WINLINK & VarAC gateways"
date: 2026-12-05
categories: [hamradio, varac]
tags: [varac, winlink, vara, fcc, part97, automatic-control, emcomm]
description: "WINLINK RMS and VarAC have a robust set of gateway stations. Let's look at what FCC Part 97.221 says about automatically controlled digital stations and the frequencies Winlink RMS and VarAC gateways use. We will also talk about best practices while operating in a shared space."
image:
  path: /images/2026/fcc-97-221-automatic-control-varac/fcc-97-221-automatic-control-varac.png
  alt: "FCC 97.221: Understanding Automatic Control, and where gateways operate. Winlink RMS and VarAC logos above a table of the FCC 97.221(b) HF frequency segments from 80 m to 10 m."
---

**BLUF:** WINLINK RMS and VarAC gateways provide email service to ham radio operators. FCC Part 97.221 lists a small set of HF segments where an unattended digital station may transmit freely. Outside those segments, an automatically controlled station may still transmit, but only when it is answering an operator-controlled station and its signal is **500 Hz wide or less**. VarAC gateways run VARA HF at 500 Hz, so they qualify for that second rule. In 83 weeks of VarAC Wednesday data, **215 of the 290 US gateways (74%)** handled at least one check-in **outside** the Part 97.221(b) segments, almost all of it on 40 m.
{: .prompt-info }

## Background: VarAC Wednesday

There are over 100,000 VarAC users worldwide. Mark, **KB0US**, and I run the weekly [VarAC Wednesday Net](https://www.varacwednesday.net){:target="_blank" rel="noopener noreferrer"}. Every check-in is a VarAC VMail that a gateway station receives over the air and forwards to us by email. Each forwarded message records which gateway received it, the frequency, and the SNR.

- **1,000 operators** passed on 25 November 2026
- **Over 22,000 messages** in 83 weeks
- **46 of 50 US states** represented
- **58 countries** represented

That makes the net a useful sample of where VarAC gateways actually operate.

## What Part 97.221 says

Part 97.221 [1] covers **automatically controlled digital stations**. *Automatic control* means the station transmits and follows the rules without a control operator at the control point. An unattended gateway that answers a call, takes a message and acknowledges it is under automatic control.

The rule has three paragraphs:

- **(a) Scope.** It does not apply to auxiliary, beacon, repeater, earth, space or space telecommand stations.
- **(b) Where automatic control is always allowed.** A station may be automatically controlled while sending RTTY or data on **6 m and higher**, and in these HF segments:

| Band | Segment (MHz) |
|---|---|
| 80 m | 3.585 – 3.600 |
| 40 m | 7.100 – 7.105 |
| 30 m | 10.140 – 10.150 |
| 20 m | 14.0950 – 14.0995 and 14.1005 – 14.112 |
| 17 m | 18.105 – 18.110 |
| 15 m | 21.090 – 21.100 |
| 12 m | 24.925 – 24.930 |
| 10 m | 28.120 – 28.189 |

- **(c) Everywhere else RTTY and data are authorized.** An automatically controlled station may transmit there only if both of these are true:
  1. It is **responding to interrogation** by a station under local or remote control, so a person started the contact.
  2. No transmission occupies **more than 500 Hz** of bandwidth.

Paragraph (c) excludes the 60 m channels in §97.303(h). Since 60 m is not in paragraph (b) either, a US station may not operate under automatic control on 60 m at all.

The 20 m gap between 14.0995 and 14.1005 MHz protects the international beacon frequency on 14.100 MHz.

## How it affects us as operators

- **Calling a gateway.** You are at the keyboard, so your station is under local control. The rule applies to the unattended gateway that answers you.
- **Running a gateway.** If your VarAC station relays or stores messages while you are away, it is under automatic control. Inside a paragraph (b) segment, any legal data emission is allowed. Outside one, you rely on paragraph (c), which requires a 500 Hz or narrower signal and a contact that someone else started.
- **VarAC's 500 Hz signal.** This is what lets VarAC gateways answer calls outside the segments, provided the signal really stays within 500 Hz. A wider mode, or an overdriven transmitter whose signal splatters wider, loses that permission.
- **Beacons and CQs.** A gateway that transmits on its own, without being called, is not responding to interrogation. Outside the paragraph (b) segments, that unprompted transmission is not covered by paragraph (c).
- **Outside the US.** Part 97 applies to US-licensed stations. Other countries set their own rules for unattended digital stations.

## Winlink RMS and VarAC share the same spectrum

Winlink RMS gateways and VarAC nodes both run unattended data stations, often with the same VARA modem, and both cluster in the same few kHz of each band. Winlink RMS stations commonly run VARA HF at 2300 Hz or wider, or wide PACTOR modes. Those signals are wider than 500 Hz, so paragraph (c) does not cover them. An unattended RMS on HF using them has to stay inside the paragraph (b) segments.

Those segments are small. The 40 m segment is only **5 kHz** wide, room for about two 2300 Hz signals. On 20 m, VarAC's busiest frequencies fall inside the 14.1005 – 14.112 MHz segment, alongside RMS gateways. In my [earlier post on Winlink RMS and VARA]({% post_url 2026-11-14-winlink-rms-vara-exposure %}) I counted 1,072 RMS stations that offer VARA.

So:

- **Listen before you transmit,** and keep busy detection enabled in both VARA and VarAC.
- **Remember that an unattended station cannot hear a contact already in progress.** Busy detection is all it has.
- **Narrow signals help everyone.** A 500 Hz VarAC signal leaves room for others where a wide signal would not.
- **Both communities need these segments.** VarAC operators can ease the crowding by using frequencies outside them, where paragraph (c) allows 500 Hz contacts.

## Things to consider before testing modems on the air

New and alternative modems are appearing, such as Mercury, which I tested with VarAC in [Mercury and VarAC testing, part 1]({% post_url 2026-11-17-Mercury-VarAC-testing-part1 %}). Before taking a test on the air:

1. **Start on the bench.** Use an audio loopback, a dummy load or a channel simulator first. Most bugs show up there without putting a signal on the air.
2. **Know your bandwidth.** When testing new modems be aware of their bandwidth. A modem wider than 500 Hz cannot rely on paragraph (c), so any unattended test must stay inside the paragraph (b) segments, which are the busiest spectrum.
3. **Stay at the radio.** A test you are watching is under local control, not automatic control, and you can stop it the moment you hear a collision.
4. **Avoid known busy frequencies.** Stay clear of VarAC calling frequencies, frequencies listed for RMS gateways, and nets in progress, including VarAC Wednesday.
5. **Check that busy detection works** before you leave a test unattended.
6. **Identify your station** as §97.119 requires, and keep test transmissions short.
7. **Share your plan.** Post the frequencies and times you'll use so others know what they are hearing.

## Metrics: which frequencies VarAC Wednesday gateways used

### Method

- **Source:** the VarAC Wednesday database [2], 7 May 2025 through 2 December 2026 (83 weeks).
- **Unit:** each check-in forwarded by a gateway counts as one QSO at that gateway's reported frequency. Messages without a gateway are excluded.
- **Frequency:** VarAC reports the USB dial frequency. The VARA signal sits about 1.5 kHz above the dial, so I classify each QSO by its **estimated signal center** (dial + 1.5 kHz). This matters on 40 m: a dial of 7.104.250 MHz puts the signal near 7.1058 MHz, outside the 7.100 – 7.105 MHz segment.
- **US gateways:** identified by callsign prefix (A, K, N and W). Part 97 applies only to these.
- **Inside** means the signal center falls in a paragraph (b) segment or on 6 m and higher. **Outside** means everywhere else.

### US gateways

| Band | Gateways | Inside and outside | Inside only | Outside only | QSOs inside / outside |
|---|---:|---:|---:|---:|---:|
| 160 m | 1 | 0 | 0 | 1 | 0 / 1 |
| 80 m | 37 | 2 | 34 | 1 | 154 / 3 |
| **40 m** | 220 | **127** | 12 | **81** | 1,108 / **4,940** |
| 30 m | 11 | 0 | 0 | 11 | 0 / 49 |
| 20 m | 222 | 1 | 220 | 1 | 5,807 / 3 |
| 17 m | 6 | 1 | 4 | 1 | 9 / 2 |
| 15 m | 11 | 0 | 0 | 11 | 0 / 36 |
| 12 m | 2 | 0 | 2 | 0 | 3 / 0 |
| 10 m | 25 | 0 | 0 | 25 | 0 / 143 |
| 6 m and up | 19 | 0 | 19 | 0 | 213 / 0 |
| **All bands** | **290** | **181** | **75** | **34** | **7,294 / 5,177** |

In the per-band rows, a gateway that used several bands is counted once in each band. The "All bands" row counts each gateway once, using all of its QSOs.

### All gateways worldwide

For comparison, all 587 gateways, including those outside the US:

| | Gateways | QSOs |
|---|---:|---:|
| Inside and outside | 330 | |
| Inside only | 193 | |
| Outside only | 62 | |
| No usable frequency | 2 | |
| **Total** | **587** | **22,516** |
| QSOs inside / outside / unknown | | 14,842 / 7,637 / 37 |

Seven non-US gateways handled 20 QSOs on 60 m. No US gateway did.

### What the numbers show

- **40 m is where VarAC leaves the segment.** 82% of US 40 m QSOs (4,940 of 6,048) were outside 7.100 – 7.105 MHz. At 5 kHz the segment can't hold VarAC's spread of 750 Hz slots, so most activity lands above 7.105 MHz. Note: VarAC by default uses the VARA modem at 500 Hz.
- **20 m is almost entirely inside.** VarAC's 20 m slots fall within the 14.1005 – 14.112 MHz segment, which is also where 20 m RMS activity is.
- **30 m, 15 m and 10 m are entirely outside.** VarAC activity on those bands sits below or above their segments.
- **Most gateways do both.** 181 of 290 US gateways (62%) handled QSOs both inside and outside the segments, often on different bands.

Because VarAC runs at 500 Hz and gateways answer calls rather than start them, paragraph (c) covers this activity outside the segments. If VarAC moved to a wider mode, or a gateway began transmitting unprompted outside the segments, most of the 40 m activity would no longer comply.

## Caveats

- The data shows only where gateways received VarAC Wednesday check-ins, not all of their traffic.
- A gateway may have been attended (under local control) during some contacts. The data can't tell attended stations from unattended ones.
- The signal center is estimated from the dial frequency. A signal centered near a segment edge can extend past it.
- Some reported frequencies are clearly wrong, for example `0` or a mis-set radio. Those 37 QSOs are counted as unknown.
- The US/non-US split uses callsign prefixes. A US station operating abroad, or a reciprocal callsign, could be misclassified.
- This post describes the rule and the data. It is not legal advice. Read the regulation itself.

## References

1. [eCFR :: 47 CFR 97.221 -- Automatically controlled digital station](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-D/part-97/subpart-C/section-97.221){:target="_blank" rel="noopener noreferrer"}
2. [VarAC Wednesday Net](https://www.varacwednesday.net){:target="_blank" rel="noopener noreferrer"}

73,<br>
Jason, K3JSJ
