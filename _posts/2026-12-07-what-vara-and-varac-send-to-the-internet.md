---
layout: post
title: "What do VARA and VarAC send to the internet? I captured the packets"
date: 2026-12-07
categories: [hamradio, modems]
tags: [vara, varac, wireshark, privacy, packet-capture]
description: "I ran Wireshark on my VARA HF 4.9.2 and 4.9.3 and VarAC test bench to see what each program sends over the internet. VarAC checks for a new version at start-up, and this check can be turned off. VARA 4.9.2 reports your call sign when it changes, and both versions check for updates at start-up, a check the user can turn off. Entering a license key and making QSOs sent nothing."
image:
  path: /images/2026/what-vara-and-varac-send-to-the-internet/vara-phones-home-its-all-good.png
  alt: "El tío la Vara — a tongue-in-cheek take that the update checks observed from VARA are OK and no big deal."
---

**BLUF:** I captured every packet my test bench sent while I started, used and set up VARA HF 4.9.2 and VarAC. **VarAC** downloads a file that contains the latest version number. It is possible to disable this update check in VarAC. **VARA** sent two kinds of messages to a server under the developer's call sign (`EA5HVK.ddns.net`): a small UDP packet with **the version and your call sign** when I changed the call sign on 4.9.2, and a short **update check** with only the version number when "check internet for updates" was on and VARA started. Like VarAC's, VARA's update check can be turned off by the user. **VARA HF 4.9.3** sent only the update check: entering my call sign and license key, and turning on 500 Hz and KISS, sent nothing. **During a connect, a QSO and a disconnect, neither program sent anything to the internet.** It does not look like there is anything to be concerned about. If community members have factual information with details, it is welcome, and I would be glad to update the post. Send it to the email address listed on this website.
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

Next I changed one station from N0CALL to my own call, K3JSJ, which has a VARA license for high-speed mode. Within seconds, that VARA sent **one UDP packet** to `EA5HVK.ddns.net` on port 8003. The whole packet is 22 bytes of plain text:

```
HF 4.9.2 K3JSJ K3JSJ-T
```

That's the VARA version and two call signs. It's not encrypted, and the server didn't answer. The other VARA, still on a test call sign, sent nothing. Under N0CALL and N1CALL, neither VARA had sent anything like it.

The license key wasn't in the packet. It looks like a usage report: which call signs are running which VARA version.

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

## VARA HF 4.9.3

Next I closed both copies of 4.9.2 and ran **VARA HF 4.9.3** (the 2026-11-30 update), with the capture still running.

### Start-up: the same update check

VARA 4.9.3 made the same update check as 4.9.2, controlled by the same "check internet for updates" option, which the user can turn off. The only change is the version number:

```
VARA   -> server:  01 0D 0D 0D 0D 0D "4.9.3" 0D "HF" 0D 0E
server -> VARA:    05 0E
```

The server sent back the same two bytes it sent to 4.9.2. From the packets alone I couldn't tell whether `05 0E` meant "you're up to date" or just "got it". A later test (below) suggests it does carry an update status.

One small difference: 4.9.3 closes its end of the connection as soon as the answer arrives. 4.9.2 left its connections half-open until the program was closed, minutes later.

### Entering my call sign and license key: nothing

I entered my call sign and my VARA license key. **No packets went out.** There was no call-sign report like the one 4.9.2 sent on UDP port 8003, and nothing else went to the VARA server. The license is checked on the PC.

### Turning on 500 Hz and KISS: nothing

I turned on 500 Hz connections and the KISS interface. **Nothing went out.** The KISS interface is a TCP port on your own PC that other programs connect to, so it doesn't need the internet.

Then I restarted VARA. It made the same 16-byte update check as before and nothing else. The settings aren't part of it.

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
| VarAC | Each start-up (the user can disable it) | `varac.hopp.to`, Dropbox | Encrypted HTTPS; small requests used as part of software update checker |
| VARA | Start-up | `EA5HVK.ddns.net` | DNS lookup only |
| VARA 4.9.2 | When the call sign is set or changed | `EA5HVK.ddns.net`, UDP 8003 | Plain text: version and call signs |
| VARA 4.9.3 | Call sign and license key entered | none | Nothing |
| VARA 4.9.2 and 4.9.3 | Start-up, with "check for updates" on (the user can disable it) | `EA5HVK.ddns.net`, TCP 8002 | Plain text: version and band variant |
| VARA's server (reply) | Answering the update check | `EA5HVK.ddns.net`, TCP 8002 | 2 bytes back: `04 0E` = update available, `05 0E` = nothing new (likely, not confirmed) |
| VARA 4.9.3 | 500 Hz and KISS turned on, then restart | `EA5HVK.ddns.net`, TCP 8002 | The same update check; the settings aren't sent |
| VarAC and VARA 4.9.2 | Connect, QSO, disconnect | none | Nothing |

What this means for you:

- **Your QSOs don't go to the internet.** The traffic between VarAC and VARA stays on your PC, and nothing went out during a session.
- **VARA HF 4.9.2 tells its developer your call sign and VARA version**, in plain text, when the call sign is set. Anyone on the network path can read it too. I didn't see 4.9.3 do this.
- **Both update checks are optional.** VarAC's update check and VARA's "check internet for updates" option can each be turned off by the user.
- **Your license key never went over the network**, in either version. VARA checks it on your PC.
- **If you run VARA off-grid or on a network with no internet**, these checks simply fail. Nothing I saw needs the internet to make a contact.

I only tested what I could see on the wire. I don't know what VARA or VarAC do with the information on the server side, or what other conditions might make them send something else.

**A note on method:** Everything in this post came from treating the VARA executable as a black box — watching the packets it sent and received, and watching how it reacted to a server I controlled. **No reverse engineering of the VARA executable was done:** I did not disassemble, decompile, patch or modify it, and none of the findings here come from inspecting its code.
{: .prompt-info }

Jason, K3JSJ
