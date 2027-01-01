---
layout: post
title: "No More Secrets: Where is X0rro?"
date: 2027-01-01 14:00:00 -0500
categories: [hamradio, modems]
tags: [vara, varac, xara, winlink, rosmodem, nomoresecrets]
description: "The next video in the \"No More Secrets\" series digs into the history of EA5HVK's ROS and VARA modems, the XARA/VARA controversy, and the question of where X0rro went."
image:
  path: /images/2026/no-more-secrets-where-is-x0rro/no-more-secrets-where-is-x0rro.jpg
  alt: "\"No More Secrets - VARA Mystery - Where is X0rro?\" video thumbnail: Jason, K3JSJ, holds a finger to his lips in front of a stormy sky and a woman making the same shush gesture."
---

It has been nearly two months since we last heard from X0rro, the XARA developer. In this next installment of the "No More Secrets" series, I dig deep into the history of the projects of Jose, EA5HVK (the VARA developer), the timeline of the ROS and VARA modems, and the XARA/VARA controversy.

<iframe id="x0rro-video" class="embed-video" src="https://www.youtube.com/embed/vGXtM3-HBFw?enablejsapi=1" title="No More Secrets - Where is X0rro?" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

<div id="x0rro-jump-row" class="d-none align-items-center gap-2 mb-3">
<span class="fs-3" aria-hidden="true">👉</span>
<select id="x0rro-jump" class="form-select" aria-label="Jump to a section of the video" style="background-color: var(--main-bg); color: var(--text-color); border-color: var(--btn-border-color);">
  <option value="">Jump to a section of the video...</option>
</select>
<span class="fs-3" aria-hidden="true">👈</span>
</div>

<a href="https://youtu.be/vGXtM3-HBFw" target="_blank" rel="noopener noreferrer">Watch on YouTube: No More Secrets - Where is X0rro?</a>

I researched X0rro's social media posts and source code, and found a clue that may identify where X0rro lives. You will need to check out the video for details.

This is one of my longer videos. Be sure to watch the whole thing, and keep an eye out for the QR code linking to a video that reveals the reason X0rro shuttered the XARA project. It is truly shocking!

## Jump to a section

Click a time below to play that part of the video in the player above. You can also pick a section from the drop-down list right below the video.

| Time | Section |
|---|---|
| [0:00](https://www.youtube.com/watch?v=vGXtM3-HBFw&t=0s){:target="_blank" rel="noopener noreferrer"} | Introduction |
| [1:16](https://www.youtube.com/watch?v=vGXtM3-HBFw&t=76s){:target="_blank" rel="noopener noreferrer"} | Who is EA5HVK (Jose)? |
| [1:40](https://www.youtube.com/watch?v=vGXtM3-HBFw&t=100s){:target="_blank" rel="noopener noreferrer"} | What is the ROS modem? Timeline and how it works |
| [4:40](https://www.youtube.com/watch?v=vGXtM3-HBFw&t=280s){:target="_blank" rel="noopener noreferrer"} | What is the VARA modem? Timeline and how it works |
| [9:30](https://www.youtube.com/watch?v=vGXtM3-HBFw&t=570s){:target="_blank" rel="noopener noreferrer"} | How did VARA get its name? |
| [11:30](https://www.youtube.com/watch?v=vGXtM3-HBFw&t=690s){:target="_blank" rel="noopener noreferrer"} | The Man from VARA gets a surprise! |
| [12:45](https://www.youtube.com/watch?v=vGXtM3-HBFw&t=765s){:target="_blank" rel="noopener noreferrer"} | X0rro and XARA appear! |
| [14:28](https://www.youtube.com/watch?v=vGXtM3-HBFw&t=868s){:target="_blank" rel="noopener noreferrer"} | XARA, the modem that changed everything |
| [18:40](https://www.youtube.com/watch?v=vGXtM3-HBFw&t=1120s){:target="_blank" rel="noopener noreferrer"} | Where is X0rro? Forensic analysis, and where X0rro "may" be living |
| [26:40](https://www.youtube.com/watch?v=vGXtM3-HBFw&t=1600s){:target="_blank" rel="noopener noreferrer"} | Message to X0rro and response (not really ... for entertainment) |
| [28:27](https://www.youtube.com/watch?v=vGXtM3-HBFw&t=1707s){:target="_blank" rel="noopener noreferrer"} | What do you think? |

<script>
  /* Time links and the drop-down (filled from the table of links) seek the embedded player. If YouTube's player API is unavailable, they open on YouTube. */
  (function () {
    var player = null;
    var ready = false;
    var target = null;

    window.onYouTubeIframeAPIReady = function () {
      player = new YT.Player('x0rro-video', {
        events: {
          onReady: function () { ready = true; },
          onStateChange: function (e) {
            /* Once playback starts, correct the position if YouTube resumed somewhere else. */
            if (e.data !== YT.PlayerState.PLAYING || target === null) { return; }
            if (Math.abs(player.getCurrentTime() - target) > 3) { player.seekTo(target, true); }
            target = null;
          }
        }
      });
    };

    var api = document.createElement('script');
    api.src = 'https://www.youtube.com/iframe_api';
    document.head.appendChild(api);

    var selector = 'a[href*="watch?v=vGXtM3-HBFw&t="]';

    function play(link) {
      target = parseInt(new URL(link.href).searchParams.get('t'), 10);
      player.loadVideoById({ videoId: 'vGXtM3-HBFw', startSeconds: target });
      document.getElementById('x0rro-video').scrollIntoView({ behavior: 'smooth', block: 'center' });
    }

    var links = document.querySelectorAll(selector);
    var jump = document.getElementById('x0rro-jump');
    links.forEach(function (link, i) {
      var section = link.closest('tr').cells[1].textContent.trim();
      jump.add(new Option(link.textContent + ' - ' + section, i));
    });
    document.getElementById('x0rro-jump-row').classList.replace('d-none', 'd-flex');
    jump.addEventListener('change', function () {
      if (jump.value === '') { return; }
      var link = links[jump.value];
      /* Back to the prompt, so the same section can be picked again. */
      jump.value = '';
      if (ready) { play(link); } else { window.open(link.href, '_blank', 'noopener'); }
    });

    document.addEventListener('click', function (e) {
      var link = e.target.closest(selector);
      if (!link || !ready || e.ctrlKey || e.metaKey || e.shiftKey) { return; }
      e.preventDefault();
      play(link);
    });
  })();
</script>

## 🚨 Spoiler alert 🚨

Watch my video first! Then see the [video from X0rro](https://www.youtube.com/watch?v=dQw4w9WgXcQ){:target="_blank" rel="noopener noreferrer"}.

The email from X0rro is for entertainment only. I am still waiting on a response to my emails. The rest of the video is based on an analysis of X0rro's posts and source code.
{: .prompt-info }

## Links

- [VARA Timeline, Fall 2026]({% post_url 2026-11-21-vara-timeline-fall-2026 %}): the VARA and XARA events in order
- [No More Secrets: the VARA mystery continues]({% post_url 2026-11-21-no-more-secrets-vara-mystery %}): the previous post in this series
- [XARA Project shuttered]({% post_url 2026-11-08-xara-project-shuttered %})

If you enjoy these videos, you can support the channel at [Buy Me a Coffee](https://buymeacoffee.com/k3jsj){:target="_blank" rel="noopener noreferrer"}.

Happy New Year, and enjoy the video everyone!

Jason, K3JSJ
