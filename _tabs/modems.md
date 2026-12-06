---
icon: fas fa-wave-square
order: 2.5
title: Modems
---

{% assign modems = site.modems | sort: 'number' %}
{% assign source_post = site.posts | where: 'slug', 'ham-modem-big-board-part2-modems' | first %}

This page tracks ham radio soundcard modems: who makes them, what licence they use, how far along they are, and, most importantly, who they can actually talk to on the air. Each modem has its own page with its full details, a change log, and related posts.

## Same plug ≠ same signal

- **Host interface** is how your software (Winlink Express, Pat, VarAC, Trimode) talks to the modem on your computer. VARA's is TCP ports **8300/8301**. Many new modems copy it, so your existing software works with them unchanged.
- **On-air waveform** is the signal that actually goes out over the radio. Two stations can only connect if they use the same waveform.

So a modem can be "VARA-compatible" on the host side and still be unable to talk to a VARA station on the air. The **On-air talks to** column tells you whether an existing VARA gateway can work you.

## The MODEMS BIG BOARD

The order of the modems in this list is not a ranking.

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Modem</th>
      <th>By</th>
      <th>Licence</th>
      <th>Band</th>
      <th>On-air talks to</th>
      <th>Host</th>
      <th>Status</th>
      <th>Updated</th>
    </tr>
  </thead>
  <tbody>
    {% for m in modems %}
      {% assign num = m.number | prepend: '0' | slice: -2, 2 %}
      <tr>
        <td>{{ num }}</td>
        <td><a href="{{ m.url | relative_url }}" target="_blank" rel="noopener noreferrer">{{ m.title }}</a></td>
        <td>{{ m.board.by }}</td>
        <td>{{ m.board.licence }}</td>
        <td>{{ m.board.band }}</td>
        <td>{% if m.talks_vara %}<strong>{{ m.board.on_air }}</strong>{% else %}{{ m.board.on_air }}{% endif %}</td>
        <td>{{ m.board.host }}</td>
        <td>{{ m.board.status }}</td>
        <td>{{ m.last_updated | date: '%Y-%m-%d' }}</td>
      </tr>
    {% endfor %}
  </tbody>
</table>

\* VardeFM's shipped 0.3.2 is GPL-3.0-or-later. Dual MIT/Apache licensing is only on the unreleased master branch.

{% if source_post %}
The board started as [{{ source_post.title }}]({{ source_post.url | relative_url }}), a snapshot as of 5 December 2026. This page is kept up to date as the modems change.
{% endif %}

## Community Testing
{: #community-testing }

Independent testing by members of the ham radio community.

- **Jeremy (VA3ZTF): hf-modem-bench.** A project testing modems with Winlink. Current report: [wgn-report.pdf](https://github.com/jjones9527/hf-modem-bench/blob/main/docs/wgn-report.pdf){:target="_blank" rel="noopener noreferrer"} · Project: [jjones9527/hf-modem-bench](https://github.com/jjones9527/hf-modem-bench){:target="_blank" rel="noopener noreferrer"}

## Help keep the board up to date
{: #submit-an-update }

The modem scene is moving fast, and the board is only as good as the information behind it. If you're a modem developer or a member of the community and you have a correction, a new release, on-air test results, or a modem that should be on the board, please send it in. Email me at [k3jsj@arrl.net](mailto:k3jsj@arrl.net?subject=MODEM%20BOARD%20UPDATE) with the subject line **"MODEM BOARD UPDATE"**.
