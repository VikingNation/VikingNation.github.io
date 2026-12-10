---
layout: post
title: "What do VARA and VarAC send to the internet? I captured the packets (Updated 12/10/26 @ 0200 UTC)"
date: 2026-12-07
categories: [hamradio, modems]
tags: [vara, varac, wireshark, privacy, packet-capture]
description: "I ran Wireshark on my VARA HF 4.9.2 and 4.9.3 and VarAC test bench to see what each program sends over the internet. VarAC checks for a new version at start-up, and this check can be turned off. When a client (such as VarAC) connects, it sends the MYCALL TNC command, and VARA reports the call signs given to the modem over the internet (added 12/10/26). I did not observe VARA sending anything to the internet during or after a QSO."
image:
  path: /images/2026/what-vara-and-varac-send-to-the-internet/vara-phones-home-its-all-good.png
  alt: "El tío la Vara — a tongue-in-cheek take that the update checks observed from VARA are OK and no big deal."
---

**BLUF:** I captured every packet my test bench sent while I started, used and set up VARA HF 4.9.2/4.9.3 and VarAC. **VarAC** downloads a file that contains the latest version number. It is possible to disable this update check in VarAC. **VARA** sent two kinds of messages to a server under the developer's call sign (`EA5HVK.ddns.net`): a small UDP packet with **the version and your call sign**, and a short **update check** with only the version number when "check internet for updates" was on and VARA started. Like VarAC's, VARA's update check can be turned off by the user. **Client connects to VARA:** when a client (such as VarAC) connects to VARA, VARA reports the call sign(s) over the internet. **During a QSO connect, the QSO itself and a disconnect, neither program sent anything to the internet.** It does not look like there is anything to be concerned about. If community members have factual information with details, it is welcome, and I would be glad to update the post. Send it to the email address listed on this website.
{: .prompt-info }

## Why I looked

Someone posted online that VARA was reaching out to the internet, and it raised questions about what it was doing and why. Both VARA and VarAC are closed source, so the only way to answer is to watch the network.

## The test bench

- One Windows 11 PC.
- Two copies of **VARA HF 4.9.2**, one for each station.
- Two copies of **VarAC**, each connected to its VARA through my modem multiplexer. All of that traffic stays on the PC (127.0.0.1).
- The stations started under the test call signs N0CALL and N1CALL.
- **Wireshark's `dumpcap`** recorded every packet on the Wi-Fi, Tailscale and Hyper-V interfaces. I left out the loopback interface, since that only carries the traffic between the programs on the PC.
- A small PowerShell script recorded every network connection opened by the VARA and VarAC processes, every half second. That tells you *which program* opened a connection, which the packet capture alone can't.

The capture also picked up everything else on the PC: Windows, Office, Teams, my antivirus, backup and sync software. I left those out of the results below.

## What VARA sends to the internet (added 12/10/26)

The following diagram shows what information VARA sends to the internet, and when. It shows that when VARA loads, it checks whether there is a new software version.

*VARA TNC Commands 11-01-2026 (for developers)* documents the `MYCALL` command:

> `MYCALL Call1 Call2 Call3 Call4 Call5<cr>`: Set current call sign (maximum 5 call signs). Legitimate call signs include from 3 to 7 ASCII characters (A-Z, 0-9) followed by an optional `-` and an SSID of -1 to -15, -T, and -R.

Client applications such as VarAC are required to send this command when they connect to the modem. When the VARA modem receives this command, it sends the call signs provided to the internet.

![VARA internet traffic before, during and after a VarAC QSO: a start-up check-in to TCP port 8002, a registration report with the version and call signs to UDP port 8003 when VarAC sends MYCALL, and nothing during or after the QSO]({{ '/images/2026/what-vara-and-varac-send-to-the-internet/vara-internet-traffic-registered-modem.png' | relative_url }})

## What I found on VARA HF 4.9.2

### 1. VarAC at start-up

VarAC will check for a software update when the application starts. VarAC provides an option to allow the operator to turn update checking off.

Within two seconds of starting, each copy of VarAC made a handful of HTTPS connections:

| Host | What it probably is |
|---|---|
| `varac.hopp.to` | A service that is part of Wix and is used as part of the new-version check |
| `www.dropbox.com` | A Dropbox link |
| `*.dl.dropboxusercontent.com` | Downloads of one or two small files that contain the most recent version number and a link to download it |

Each connection was only 8 to 11 packets, so these are small requests, not a steady stream. It's all encrypted (good practice), so I can't see what was in them. I restarted VarAC later and it did the same thing again. After start-up, VarAC sent nothing else to the internet.

### 2. VARA at start-up: a name lookup

About two seconds after VarAC started, the PC looked up **`EA5HVK.ddns.net`**. EA5HVK is the call sign of VARA's developer, and `ddns.net` is a dynamic DNS service. Right after the lookup, each VARA opened a new UDP port. Nothing was sent yet.

Windows makes all DNS lookups through one shared service, so I can't prove which program made it. The timing, the call sign and VARA's later use of the same server make VARA the likely source.

### 3. A connect, a QSO and a disconnect: nothing

I made a VARA connection between the two stations, then disconnected. **No packets went to the internet from VARA or VarAC.** All the traffic stayed on the PC.

### 4. Changing the call sign: VARA reports it

Next, I changed the call sign in VarAC from N0CALL to my own call, K3JSJ, which has a VARA license for high-speed mode. Within seconds, that VARA sent **one UDP packet** to `EA5HVK.ddns.net` on port 8003. The whole packet is 22 bytes of plain text:

```
HF 4.9.2 K3JSJ K3JSJ-T
```

That's the VARA version and two call signs. It's not encrypted, and the server didn't answer. The other VARA, still on a test call sign, sent nothing.

The license key wasn't in the packet. It looks like a usage report: which call signs are running which VARA version.

This behavior is consistent with what is documented for a client issuing the `MYCALL` command.

### 5. Opening VARA's Setup: a license pop-up, but no network traffic

When I opened the Setup menu on that VARA, it showed a pop-up saying the modem needs a license. **No packets went out** when that happened. VARA checks the license on the PC itself, against the registration key stored with that copy of VARA. Each VARA install keeps its own settings, so a key entered in one copy doesn't carry over to another.

### 6. "Check internet for updates"

I turned on VARA's **check internet for updates** option on both copies. **Nothing was sent when I turned it on.** The check happens when VARA starts. The option can be turned off by the user: with it off, VARA made no update check at start-up (see section 2, where VARA only did a name lookup).

When I restarted both VARAs, each one made one short TCP connection to `EA5HVK.ddns.net` on port 8002. It's plain text again. VARA sent 16 bytes, and the server sent back 2 bytes and closed the connection:

```
VARA   -> server:  01 0D 0D 0D 0D 0D "4.9.2" 0D "HF" 0D 0E
server -> VARA:    05 0E
```

VARA sends its version and the band variant (HF), with five empty fields in front of them. There's no call sign this time. The 2-byte answer looks like "no update available", since neither VARA downloaded anything afterwards. The whole exchange took about a second.

### 7. VARA reports the call sign when a client first connects (added 12/10/26 @ 0200 UTC)

When a client program such as VarAC gives VARA its call sign (`MYCALL`), VARA appears to check the license key locally, then sends a UDP packet to port 8003 with the version and the call sign. A registered station sends its licensed calls (`HF 4.9.3 K3JSJ K3JSJ-T`). An unregistered one sends the call sign with a `*` (`HF 4.9.2 N1CALL*`). For an unregistered station, the `-T` call is not included.

The `MYCALL` command is documented in *VARA TNC Commands 11-01-2026 (for developers)*.

## VARA HF 4.9.3

Next, I closed both copies of 4.9.2 and ran **VARA HF 4.9.3** (the 2026-11-30 update), with the capture still running.

### Start-up: the same update check

VARA 4.9.3 made the same update check as 4.9.2, controlled by the same "check internet for updates" option, which the user can turn off. The only change is the version number:

```
VARA   -> server:  01 0D 0D 0D 0D 0D "4.9.3" 0D "HF" 0D 0E
server -> VARA:    05 0E
```

The server sent back the same two bytes it sent to 4.9.2. From the packets alone I couldn't tell whether `05 0E` meant "you're up to date" or just "got it". A later test (below) suggests it does carry an update status.

One small difference: 4.9.3 closes its end of the connection as soon as the answer arrives. 4.9.2 left its connections half-open until the program was closed, minutes later.

### Entering my call sign and license key: nothing

I entered my call sign and my VARA license key in the VARA Setup menu, and **no packets went out.** The license is checked on the PC.

### Turning on 500 Hz and KISS: nothing

I turned on 500 Hz connections and the KISS interface. **Nothing went out.** The KISS interface is a TCP port on your own PC that other programs connect to, so it doesn't need the internet.

Then I restarted VARA. It made the same 16-byte update check as before and nothing else. The settings aren't part of it.

### VARA 4.9.3 reports the call sign when a client first connects (added 12/10/26 @ 0200 UTC)

When a client program such as VarAC gives VARA its call sign (`MYCALL`), VARA appears to check the license key locally, then sends a UDP packet to port 8003 with the version and the call sign. A registered station sends its licensed calls (`HF 4.9.3 K3JSJ K3JSJ-T`). An unregistered one sends the call sign with a `*` (`HF 4.9.2 N1CALL*`). For an unregistered station, the `-T` call is not included.

The `MYCALL` command is documented in *VARA TNC Commands 11-01-2026 (for developers)*.

### What else showed up

- **My antivirus checked the new VARA program** the first time it ran. Avast sent a few packets to its file-reputation and sample-submission servers. That's the antivirus, not VARA.
- **Something set the clock over the internet**, using `pool.ntp.org`, shortly after I changed the 500 Hz and KISS settings. It didn't happen again when VARA restarted, so it was very likely another program on my PC.

## A follow-up: does the server's reply mean anything?

To see whether that 2-byte answer actually does anything, I set up a stand-in for the VARA server on my own PC — I pointed VARA's fixed server address at a small listener I wrote — and had it reply with different values while I restarted VARA.

Replying with the usual `05 0E` did nothing visible. But when the listener answered **`04 0E`**, VARA showed a **"new version available"** message at start-up. A few other values I tried (`00`, `01`, `02`, `03`) did nothing.

So the single byte in front of the `0E` looks like an **update status** from the server: `04` to say an update is available, `05` to say there is nothing new. That fits with this being VARA's update check.

I want to be clear about the limits here. I only tried this against 4.9.3, with a handful of values, and I did not map the full range or pin down exactly how the `04` message behaves. It is the developer's own update mechanism, working as intended. The one thing worth noting is that the exchange is plain text to a fixed address, with nothing to prove the server is genuine — so anyone able to answer in its place could make that message appear. I did not see the reply do anything beyond the pop-up.

## Summary

| Program | When | Server | What is sent |
|---|---|---|---|
| VarAC | Each start-up (the user can disable it) | `varac.hopp.to`, Dropbox | Encrypted HTTPS; small requests used as part of the software update check |
| VARA | Start-up | `EA5HVK.ddns.net` | DNS lookup only |
| VARA 4.9.2 and 4.9.3 | When the call sign is set or changed by the client via `MYCALL` | `EA5HVK.ddns.net`, UDP 8003 | Plain text: version and call signs |
| VARA 4.9.3 | Call sign and license key entered in VARA Setup | none | Nothing |
| VARA 4.9.2 and 4.9.3 | Start-up, with "check for updates" on (the user can disable it) | `EA5HVK.ddns.net`, TCP 8002 | Plain text: version and band variant |
| VARA's server (reply) | Answering the update check | `EA5HVK.ddns.net`, TCP 8002 | 2 bytes back: `04 0E` = update available, `05 0E` = nothing new (likely, not confirmed) |
| VARA 4.9.3 | 500 Hz and KISS turned on, then restart | `EA5HVK.ddns.net`, TCP 8002 | The same update check; the settings aren't sent |
| VarAC and VARA 4.9.2 and 4.9.3 | Connect, QSO, disconnect | none | Nothing |

What this means for you:

- **Your QSOs don't go to the internet.** The traffic between VarAC and VARA stays on your PC, and nothing went out during a session.
- **VARA HF 4.9.2 and 4.9.3 tell their developer your call sign and VARA version**, in plain text, when a client app connecting to VARA sets the call sign with the `MYCALL` command. Anyone on the network path can read it too.
- **Both update checks are optional.** VarAC's update check and VARA's "check internet for updates" option can each be turned off by the user.
- **Your license key never went over the network**, in either version. VARA checks it on your PC.
- **If you run VARA off-grid or on a network with no internet**, these checks simply fail. Nothing I saw needs the internet to make a contact.

I only tested what I could see on the wire. I don't know what VARA does with the information on the server side, or what other conditions might make it send something else.

**A note on method:** Everything in this post came from treating the VARA executable as a black box — watching the packets it sent and received, and watching how it reacted to a server I controlled. **No reverse engineering of the VARA executable was done:** I did not disassemble, decompile, patch or modify it, and none of the findings here come from inspecting its code.
{: .prompt-info }

## Change log
12/10/26 @ 0200 UTC: Updated to describe what VARA does when a client application connects. Added a swim-lane diagram showing what VARA sends to the internet.

## References

VARA TNC Commands 11-01-2026 (for developers) <https://mega.nz/file/SaRFmISC#A8wDxP293ggkHjngqkA6xED07c9R6fNBpQebv6TEg5E>

Jason, K3JSJ
