---
layout: post
title: "Ham Radio Modem BIG BOARD, Part 1: The Networks"
date: 2026-12-05 12:00:00 -0500
categories: [hamradio, modems]
tags: [winlink, varac, speedbird, radiopost, tprfn, vara, mercury, aether, emcomm, big-board]
description: "Part 1 of the Ham Radio Modem BIG BOARD series. Five ham radio data networks, Winlink RMS, VarAC, SPEEDBIRD, RadioPost and TPRFN, compared side by side as cards: who runs them, how big they are, which modems they use, and what to watch out for."
image:
  path: /images/2026/ham-modem-big-board/ham-modem-big-board-part1-networks.png
  alt: "\"The Modem BIG BOARD, Part 1 - Networks\" title card: racing team transporters in a speedway paddock branded Winlink, VarAC, SPEEDBIRD and RadioPost, above a garage with pit crews and a 12-slot scoring pylon."
---

**BLUF:** Five networks now carry ham radio data traffic. **Winlink RMS** is the incumbent for radio email, with 1,588 stations. **VarAC** is the live-chat network, with 90,000+ operators. **SPEEDBIRD** is a new self-routing mesh, **RadioPost** is a new federated email system with no central server, and **TPRFN** is an RF-only HF backbone that links packet BBS systems without the Internet. Each one is built on a different model: central, peer-to-peer, mesh, federated or RF-only backbone. That model decides what happens when a modem breaks, as VARA's 1 January 2027 change shows.
{: .prompt-info }

{% include embed/youtube.html id='aOPcV7kn8yg' %}

<a href="https://youtu.be/aOPcV7kn8yg" target="_blank" rel="noopener noreferrer">Watch on YouTube: Modem BIG BOARD Part-1 The Networks</a>

## About the BIG BOARD series

A lot has changed in the ham radio data world since October. New open-source modems appear almost every week, and new networks are being built on top of them. The BIG BOARD puts every network and every modem on the same card, with the same stat line and the same characteristics, so you can compare them like a set of baseball cards.

- **Part 1: The Networks** (this post)
- [**Part 2: The Modems**]({% post_url 2026-12-05-ham-modem-big-board-part2-modems %})
- **Part 3: Keys to Success** (coming soon)

All figures are a snapshot as of **5 December 2026**.

## Networks vs. modems

A **modem** turns data into audio and back again. A **network** is the service built on top: who you can reach, how messages get routed, and who runs the servers (if any). Winlink can run over several modems. VarAC runs over one. Keep the two ideas separate and the rest of the series is much easier to follow.

## The networks at a glance
{: #the-networks-at-a-glance }

| Card | Network | Launched | Run by | Scale | Model |
|---|---|---|---|---|---|
| [↓](#card-winlink-rms) | [Winlink RMS](https://winlink.org){:target="_blank" rel="noopener noreferrer"} | 2000 | ARSFI / WDT | 1,588 stations · 2,115 SSIDs | Central CMS + gateways |
| [↓](#card-varac) | [VarAC](https://www.varac-hamradio.com){:target="_blank" rel="noopener noreferrer"} | Oct 2021 | 4Z1AC | 90,000+ ops · 100+ countries\* | Peer-to-peer |
| [↓](#card-speedbird) | [SPEEDBIRD](https://speedbird.io){:target="_blank" rel="noopener noreferrer"} | Alpha 2026 | Speedbird Foundation | No published total | Self-routing mesh |
| [↓](#card-radiopost) | [RadioPost](https://github.com/KK4ODA/RadioPost){:target="_blank" rel="noopener noreferrer"} | Nov 2026 | KK4ODA + operators | Pilot scale | Federated |
| [↓](#card-tprfn) | [TPRFN](https://www.tprfn.net){:target="_blank" rel="noopener noreferrer"} | Not stated (active by Jun 2025) | Volunteer hub operators | ~21 hubs (US + Quebec) | RF-only HF backbone |

Winlink count: K3JSJ count of Winlink Express channel lists, 11 Nov 2026. \*VarAC figure is the project's own homepage count. TPRFN hub count is from its hub profiles page, 6 Dec 2026.

## How to read a network card

Every card has the same layout:

- **Stat line:** launched, run by, scale, model
- **Job:** what the network is for
- **Modems:** which modems carry its traffic
- **Strength:** why you would use it
- **Watch-out:** the caveat

---

### Winlink RMS: Global Email
{: #card-winlink-rms }

![Winlink Global Radio Email logo](/images/2026/ham-modem-big-board/winlink-logo.png){: w="200" h="80" .normal}

**ARSFI · Winlink Development Team**

The incumbent. Your client connects by radio to a volunteer RMS gateway, the gateway passes the message over the Internet to the CMS, and the CMS delivers it as ordinary email. Hybrid mode forwards messages radio-only if the Internet goes down.

| Launched | Run by | Scale | Model |
|---|---|---|---|
| 2000 (roots 1983) | ARSFI / WDT | 1,588 stations | Central CMS |

- **Job:** Global radio email, including attachments, position reports, weather, ICS forms, P2P and radio-only.
- **Modems:** Mostly VARA HF/FM, plus PACTOR, ARDOP and packet. A growing minority run Mercury or Data2G.
- **Strength:** There is a gateway on almost every band. It carries millions of messages a year and supports EmComm, SHARES and MARS.
- **Watch-out:** **360 callsigns offer *only* VARA**, and the VARA modem has seen a lot of churn this fall.

Links: [winlink.org](https://winlink.org){:target="_blank" rel="noopener noreferrer"} · [RMS Radar](https://rmsradar.ku0hn.radio){:target="_blank" rel="noopener noreferrer"}

[↑ Return to NETWORK LIST](#the-networks-at-a-glance)

---

### VarAC: Live Chat
{: #card-varac }

![VarAC logo](/images/2026/ham-modem-big-board/varac-logo.png){: w="190" h="80" .normal}

**Irad Deutsch · 4Z1AC**

A full-featured application supporting chat, bulletin boards, file sharing, and email. You call CQ on a calling frequency, QSY to a slot, and chat keyboard-to-keyboard. You can send email to people on the Internet or park a message for another ham to pick up. Beacons, file transfer, and parked VMail are built in. VarAC stations beacon their capabilities and are discoverable on PSKReporter.

| Launched | Run by | Scale | Model |
|---|---|---|---|
| Oct 2021 | 4Z1AC | 90,000+ ops\* | Peer-to-peer |

- **Job:** Real-time chat and VMail, with a CQ/slot sniffer, beacons, file and image transfer, an Email Gateway and an EmComm mode.
- **Modems:** VARA HF / FM / SAT only, through the 8300/8301 host interface.
- **Strength:** Everyone can work everyone. VarAC now runs natively on Windows, macOS, and Linux. V16.1.8 and later include a Live Activity Map.
- **Watch-out:** Currently supports only one modem, VARA, which is closed source. VarAC is free but closed source. \*Project's own count.

Links: [varac-hamradio.com](https://www.varac-hamradio.com){:target="_blank" rel="noopener noreferrer"}

[↑ Return to NETWORK LIST](#the-networks-at-a-glance)

---

### SPEEDBIRD: Mesh
{: #card-speedbird }

![SPEEDBIRD logo](/images/2026/ham-modem-big-board/speedbird-logo.png){: w="202" h="46" .normal}

**Speedbird Foundation**

A station that runs many radios at once and relays traffic for others. SBP mesh routing picks paths by real throughput (time per 1 kB), not by hop count.

| Launched | Run by | Scale | Model |
|---|---|---|---|
| Alpha 2026 | Speedbird Fdn. | No total published | Self-routing mesh |

- **Job:** Mesh data and a multi-modem station. It is also a Winlink client/gateway and a Meshtastic gateway, all in one browser UI.
- **Modems:** SBP natively, plus VARA HF, ARDOP, Mercury, ALE, packet, D-RATS and PACTOR-I as modes.
- **Strength:** Mesh traceroute, bulletins (first sent 22 Nov 2026), SBQ queries and a multi-radio TX arbiter. Calling frequencies are 7.084 and 14.084 MHz.
- **Watch-out:** Still alpha (build 0.1.18, 29 Nov). There is no public GitHub yet; source is available through the downloads page, and the project says it is working on a GitHub presence.

Links: [speedbird.io](https://speedbird.io){:target="_blank" rel="noopener noreferrer"}

[↑ Return to NETWORK LIST](#the-networks-at-a-glance)

---

### RadioPost: Federated Email
{: #card-radiopost }

![RadioPost logo](/images/2026/ham-modem-big-board/radiopost-logo.png){: w="200" h="80" .normal}

**KK4ODA + federated operators**

Email by radio with no central server. Your address lives at your post office's domain, any gateway can serve any user, and clubs don't need anyone's permission to set one up.

| Launched | Run by | Scale | Model |
|---|---|---|---|
| Nov 2026 | KK4ODA + ops | Pilot scale | Federated |

- **Job:** Federated email. Post offices went live 11 Nov, the first mail went over the air 12 Nov, and specs RP-0 through RP-6 were declared stable 15 Nov 2026.
- **Modems:** Aether HF first, but by design not only Aether. Adapters exist for Mercury, VARA, Data2G, ARDOP, packet and TCP.
- **Strength:** Per-device keys, Internet-down handoff by radio, 18 forms including ICS, and P2P mail. Code is MIT/Apache in Rust; specs are CC BY 4.0.
- **Watch-out:** Beta / pilot only (KK4ODA-1 and radiopost.org). By its own README it is not a Winlink replacement, and one station can serve both.

Links: [GitHub: KK4ODA/RadioPost](https://github.com/KK4ODA/RadioPost){:target="_blank" rel="noopener noreferrer"}

[↑ Return to NETWORK LIST](#the-networks-at-a-glance)

### TPRFN: RF Forwarding
{: #card-tprfn }

![TPRFN PKTNET trophy: a faceted crystal globe engraved "TPRFN, The Packet Radio Forwarding Network, Multi Mode Digital Access" on a wooden stand reading "Keep the packets moving"](/images/2026/ham-modem-big-board/tprfn-logo.png){: w="128" h="160" .normal}

**The Packet Radio RF Forwarding Network · contact Glenn, N3MEL**

Links existing VHF/UHF packet systems and standalone BPQ nodes over HF, mainly with VARA HF on NVIS paths, so BBS mail and chat can move between regions with no Internet (AXIP) links. Full-time hub stations forward for part-time polling stations.

| Launched | Run by | Scale | Model |
|---|---|---|---|
| Not stated (active by Jun 2025) | Volunteer hub operators | ~21 hubs (US + Quebec) | RF-only HF backbone |

- **Job:** Store-and-forward BBS messaging, keyboard chat, file transfer and NTS traffic for EmComm when the Internet and cell networks are down. The site has guides for routing between the BBS network and Winlink or VarAC.
- **Modems:** VARA HF primarily, plus ARDOP and other modes. Local VHF/UHF AX.25 packet feeds the hubs.
- **Strength:** No Internet in the path. Each hub pairs with its nearest NVIS station at the lowest reliable power. Runs on BPQ32/LinBPQ, with a live hub map and a network health dashboard.
- **Watch-out:** Leans mainly on VARA HF, so the VARA churn this fall matters here too. The site gives no founding date or total station count, and asks for more hubs, especially in the Midwest and Central US.

Links: [tprfn.net](https://www.tprfn.net){:target="_blank" rel="noopener noreferrer"} · [Live hub status](https://tprfn.k1ajd.net/){:target="_blank" rel="noopener noreferrer"} · [Join TPRFN](https://www.tprfn.net/join-tprfn){:target="_blank" rel="noopener noreferrer"}

[↑ Return to NETWORK LIST](#the-networks-at-a-glance)

---

## Central, peer-to-peer, federated: why the model matters

- **Winlink** trades openness for reliability.
- **VarAC** is peer-to-peer for chat, file sharing, and message parking.
- **SPEEDBIRD** routes around a missing station with a mesh.
- **RadioPost** uses federation: many post offices, one published protocol, and no owner of the whole network.
- **TPRFN** keeps the Internet out of the path entirely: HF hubs forward BBS traffic to each other over RF.

## Finding a gateway: RMS Radar and PSKReporter

**RMS Radar** by Ben Kuhn, **KU0HN**, maps live Winlink RMS gateways filtered by modem, with VOACAP propagation estimates. If you want to find a Mercury or Data2G gateway in range, this is the place to start. The repo was created 16 Nov 2026 and reached v1.0.0 about three days later.

- [rmsradar.ku0hn.radio](https://rmsradar.ku0hn.radio){:target="_blank" rel="noopener noreferrer"}
- [github.com/ben-kuhn/rms-radar](https://github.com/ben-kuhn/rms-radar){:target="_blank" rel="noopener noreferrer"}

**PSKReporter** is a live map you can use to discover VarAC gateways. VarAC stations beacon and advertise the services they offer.

- [pskreporter.info](https://pskreporter.info/pskmap.html){:target="_blank" rel="noopener noreferrer"}

## Next up

[Part 2]({% post_url 2026-12-05-ham-modem-big-board-part2-modems %}) puts the twelve modems behind these networks on the BIG BOARD, from VARA to the newest open-source projects.

## Sources

Snapshot 5 Dec 2026. Sources: winlink.org, varac-hamradio.com, speedbird.io, github.com/KK4ODA/RadioPost, tprfn.net (TPRFN added 6 Dec 2026), RMS Radar, and the K3JSJ count of Winlink Express channel lists (11 Nov 2026). Where a project publishes no user total, the card says so.

## Related posts

- [How many Winlink RMS gateways the VARA 1/1/2027 change could affect]({% post_url 2026-11-14-winlink-rms-vara-exposure %})
- [VARA Timeline, Fall 2026]({% post_url 2026-11-21-vara-timeline-fall-2026 %})
- [FCC Part 97.221, automatic control, and location of WINLINK & VarAC gateways]({% post_url 2026-12-05-fcc-97-221-automatic-control-varac %})
