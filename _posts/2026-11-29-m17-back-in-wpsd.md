---
layout: post
title: "Welcome back! M17 returns to WPSD"
date: 2026-11-29 21:40:00 -0500
categories: [hamradio]
tags: [m17, wpsd, hotspot, opensource, dmr]
description: "WPSD announced on November 28, 2026 that M17 is back in WPSD Classic. What changed, how to get started, and how to move from the M17 community fork."
image:
  path: /images/2026/m17-back-in-wpsd/m17-back-in-wpsd.png
  alt: "Video thumbnail: a smiling person in a brown corduroy jacket and plaid tie gestures at a chalkboard reading \"Welcome Back, M17\", with the caption \"WPSD adds M17 back\"."
---

**BLUF:** On **November 28, 2026**, WPSD [announced](https://w0chp.radio/articles/m17-support-removed/){:target="_blank" rel="noopener noreferrer"}: **"M17 is back in WPSD Classic."** WPSD now maintains the M17 code itself instead of relying on the upstream MMDVM Project.
{: .prompt-tip }

The ham radio community gets great news this weekend. Check out the video to learn about M17 and see a demonstration of it in action.

{% include embed/youtube.html id='oZ0eFgqhNug' %}

<a href="https://youtu.be/oZ0eFgqhNug" target="_blank" rel="noopener noreferrer">Watch on YouTube: M17 is back in WPSD! Welcome Back!</a>

## The WPSD announcement

[W0CHP's update](https://w0chp.radio/articles/m17-support-removed/){:target="_blank" rel="noopener noreferrer"} says the following have been restored in WPSD Classic:

- M17 mode
- M17Gateway
- The M17 Manager
- The M17 hosts editor

Existing WPSD Classic installs get M17 through the normal automatic updates, and new disk images include it.

## Getting started

1. Make sure your WPSD is up to date. You can also use the update button on the dashboard.
2. Enable M17 on the Configuration page.
3. Pick a reflector from the M17 reflector list or the M17 Manager on the dashboard.

The M17 Project also recommends [flashing your modem](https://manual.wpsd.radio/maintenance_items/#how-to-update-modem-firmware){:target="_blank" rel="noopener noreferrer"} to the latest firmware. SMS needs the current firmware.

## SMS support

The [M17 Project's post](https://m17project.org/2026/11/29/m17-is-back-in-wpsd-including-sms/){:target="_blank" rel="noopener noreferrer"} on November 29 says its packet mode (SMS) support is now included in mainline WPSD. It thanks Chip, W0CHP, for restoring M17 and working with them to add SMS.

## Why M17 was removed

M17 is an open-source digital voice and data mode for amateur radio. WPSD removed it on July 12, 2025, after the MMDVM Project, whose code WPSD uses for its core functions, [dropped M17 support](https://groups.io/g/OpenDV/message/2311){:target="_blank" rel="noopener noreferrer"}. A group of operators led by Michael, DK1MI, then prepared the WPSD-M17 Community Fork to keep M17 available.

## If you run the M17 community fork

The M17 Project is retiring the fork. It will receive fixes through the end of 2026, then stop being updated. To move to mainline WPSD:

1. [Back up your configuration](https://manual.wpsd.radio/maintenance_items/#backup-and-restore-configuration){:target="_blank" rel="noopener noreferrer"} from the fork.
2. Install a [fresh mainline WPSD image](https://w0chp.radio/wpsd-project/#download-wpsd){:target="_blank" rel="noopener noreferrer"}.
3. Restore your configuration.
4. Flash your modem to the latest firmware.

The M17 Project says it will continue to maintain its MMDVM-related GitHub forks, including MMDVMHost, M17Gateway and modem firmware.

## Join the conversation

Are you trying M17 on your hotspot? Leave a comment on the video.

Jason, K3JSJ

## Sources

- WPSD (W0CHP), M17 Support Removed (Now Restored): <https://w0chp.radio/articles/m17-support-removed/>
- M17 Project, M17 is back in WPSD, including SMS: <https://m17project.org/2026/11/29/m17-is-back-in-wpsd-including-sms/>
- M17 Project, WPSD-M17 Community Fork (July 2025): <https://m17project.org/2025/07/21/wpsd-m17-community-fork/>
- MMDVM Project, announcement of M17 removal: <https://groups.io/g/OpenDV/message/2311>
- Video: <https://youtu.be/oZ0eFgqhNug>
