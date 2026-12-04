---
layout: post
title: "Myth Check: Does BrandMeister Ban Apps Like QSO One?"
date: 2026-12-03 18:45:00 -0500
categories: [hamradio]
tags: [brandmeister, dmr, qsoone, droidstar, odtp, hotspot]
description: "A rumor says BrandMeister bans DMR apps like QSO One on statewide talkgroups. Here is what BrandMeister's own published rules say."
image:
  path: /images/2026/brandmeister-allows-dmr-apps/brandmeister-allows-dmr-apps.jpg
  alt: "A bearded man in a beanie sits with arms crossed at a folding table on a college campus, next to a DMR handheld radio and a hotspot. A \"Have a chat\" card sits on the table, and the sign on the front reads: \"BlueDV, QSO1, etc. are allowed on BM. Tell me I'm wrong?\""
---

**BLUF:** BrandMeister's published rules do **not** ban software apps. They ban software that **pretends to be a hotspot**. Apps that connect through BrandMeister's **Open DMR Terminal Protocol (ODTP)** with your own DMR ID and BrandMeister password follow the published rules, including on USA statewide talkgroups.
{: .prompt-tip }

## The rumor

Several statewide nets have net control and operators who are reporting that apps like QSO One, DroidStar, and VoxDMR are not allowed on BrandMeister USA statewide talkgroups, and that you need an MMDVM hotspot instead. Jeremiah, **W9JAM**, posted a [rebuttal on Facebook](https://www.facebook.com/share/p/1CYAVKWCdt/){:target="_blank" rel="noopener noreferrer"} that prompted this post. I read BrandMeister's own pages on December 3, 2026 to see what they actually say.

## What BrandMeister actually says

| Source | What it says | Bans apps? |
|---|---|---|
| [Homebrew repeater protocol](https://wiki.brandmeister.network/index.php/Homebrew_repeater_protocol){:target="_blank" rel="noopener noreferrer"} | The Homebrew/MMDVM login "is reserved for repeaters and hotspots with an onboard radio (RF) module." Software "must use a more suitable protocol." | **No.** It bans software that *impersonates* a hotspot. |
| [Open DMR Terminal Protocol](https://wiki.brandmeister.network/index.php/Open_DMR_Terminal_Protocol){:target="_blank" rel="noopener noreferrer"} | "This link provides light access for IP-based terminals." You log in with your DMR ID and BrandMeister password. | **No.** This is the protocol built *for* apps. |
| [BrandMeister USA statewide talkgroups](https://help.brandmeister.us/operating/statewide-talk-groups){:target="_blank" rel="noopener noreferrer"} | "Statewide Channels is a DMR only mode talk groups. Bridges to other modes are not generally permitted." | **No.** It bans cross-mode bridges, not apps. |
| [BrandMeister USA wiki](https://wiki.brandmeister.network/index.php/United_States_of_America){:target="_blank" rel="noopener noreferrer"} | "Statewide Talkgroup usage should use true dmr only." No cross-links or bridging on statewide TGs, TACs 310-312, or 3100. | **No.** QSO One, DroidStar, VoxDMR, BlueDV, and DudeStar are not mentioned. No radio or hotspot is required. |
| [Operating Etiquette](https://help.brandmeister.network/operating/operating-etiquette/){:target="_blank" rel="noopener noreferrer"} | "BrandMeister is a worldwide platform allowing Repeaters, Hotspots **and other applications** to centrally connect..." | **No.** Applications are named as welcome. |

In short, the USA statewide rules:

- **Do** say statewide talkgroups are DMR only.
- **Do** restrict cross-mode bridging.
- **Do** prohibit devices that are not DMR based.
- **Do not** require a physical DMR radio.
- **Do not** prohibit software DMR terminals.

## Where the rumor came from

Around 2020, DroidStar connected to BrandMeister by **pretending to be a Pi-Star hotspot** over the Homebrew/MMDVM protocol. BrandMeister blocked that, because that login is reserved for real RF hardware. That is how "BrandMeister bans apps" got started.

The ban was on **impersonating hardware**, not on software. Modern clients use ODTP instead:

- DroidStar (VU3LVO iOS build, ODTP since v0.45.04)
- Ham Voicing
- DVSwitch (STFU mode)
- QSO One

QSO One uses the **Open DMR Terminal (ODT) protocol**, not the RoIP-style connection that other apps used and that caused problems. You can see this on BrandMeister's own dashboard, which labels the connection **"Open DMR Terminal."**

## Is an app "true DMR"?

Yes. An ODTP app sends DMR voice straight to BrandMeister using your own DMR ID. It is not a bridge from another mode like YSF, D-STAR, AllStar, Zello, or Discord. The statewide rule is about stopping **cross-mode bridges**, and using a software DMR terminal is not the same thing as cross-mode bridging.

## Bottom line

| Connection | Follows BrandMeister's published rules? |
|---|---|
| App using ODTP with your own DMR ID and password | ✅ Yes |
| Radio through a hotspot or repeater | ✅ Yes |
| App pretending to be a hotspot (Homebrew/MMDVM login) | ❌ No |
| Bridge from another mode onto a statewide TG | ❌ No |

## Caveats

- The protocol wiki pages are older (2022/2023), and the ODTP page is marked DRAFT.
- QSO One's website does not name the protocol it uses. The ODT label comes from the BrandMeister dashboard (as reported by W9JAM) and matches QSO One's DMR ID and password setup.
- BrandMeister admins and net control operators may suggest that you must use a radio, but there is not a BrandMeister-wide ban as some may suggest.

## References

- Jeremiah, W9JAM: [Facebook post on QSO One and BrandMeister statewide talkgroups](https://www.facebook.com/share/p/1CYAVKWCdt/){:target="_blank" rel="noopener noreferrer"}
- BrandMeister wiki: [Homebrew repeater protocol](https://wiki.brandmeister.network/index.php/Homebrew_repeater_protocol){:target="_blank" rel="noopener noreferrer"}
- BrandMeister wiki: [Open DMR Terminal Protocol](https://wiki.brandmeister.network/index.php/Open_DMR_Terminal_Protocol){:target="_blank" rel="noopener noreferrer"}
- BrandMeister USA: [Statewide talkgroups](https://help.brandmeister.us/operating/statewide-talk-groups){:target="_blank" rel="noopener noreferrer"}
- BrandMeister wiki: [United States of America](https://wiki.brandmeister.network/index.php/United_States_of_America){:target="_blank" rel="noopener noreferrer"}
- BrandMeister: [Operating Etiquette](https://help.brandmeister.network/operating/operating-etiquette/){:target="_blank" rel="noopener noreferrer"}

