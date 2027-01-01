---
icon: fas fa-wave-square
order: 2.5
title: Modems
---

{% assign modems = site.modems | where_exp: 'm', 'm.other_type != true' | sort: 'number' %}
{% assign other_modems = site.modems | where: 'other_type', true | sort: 'title' %}
{% assign source_post = site.posts | where: 'slug', 'ham-modem-big-board-part2-modems' | first %}

This page tracks ham radio soundcard modems: who makes them, what licence they use, how far along they are, and, most importantly, who they can actually talk to on the air. Each modem has its own page with its full details, a change log, and related posts.

{% assign vara_on_air = modems | where: 'talks_vara', true | size %}
{% assign open_count = 0 %}
{% for m in modems %}
  {% assign lic = m.card.licence | downcase %}
  {% unless lic contains 'proprietary' or lic contains 'closed' or lic contains 'varies' %}
    {% assign open_count = open_count | plus: 1 %}
  {% endunless %}
{% endfor %}
{% assign latest = site.modems | sort: 'last_updated' | last %}

<div class="modem-tiles">
  <div class="modem-tile"><span class="modem-tile-value">{{ modems.size }}</span><span class="modem-tile-label">Ham radio modems tracked</span></div>
  <div class="modem-tile"><span class="modem-tile-value">{{ vara_on_air }}</span><span class="modem-tile-label">Can work a VARA station on air (besides VARA)</span></div>
  <div class="modem-tile"><span class="modem-tile-value">{{ open_count }} / {{ modems.size }}</span><span class="modem-tile-label">Open-source licence*</span></div>
  <div class="modem-tile"><span class="modem-tile-value">{{ latest.last_updated | date: '%-d %b %Y' }}</span><span class="modem-tile-label">Board last updated</span></div>
</div>

<p class="modem-tiles-note">* Not counted: modems whose licence is proprietary, closed for now, or varies by implementation (ARDOP).</p>

## Same plug ≠ same signal

- **Host interface** is how your software (Winlink Express, Pat, VarAC, Trimode) talks to the modem on your computer. VARA's is TCP ports **8300/8301**. Many new modems copy it, so your existing software works with them unchanged.
- **On-air waveform** is the signal that actually goes out over the radio. Two stations can only connect if they use the same waveform.

So a modem can be "VARA-compatible" on the host side and still be unable to talk to a VARA station on the air. The **On-air talks to** column tells you whether an existing VARA gateway can work you.

## The MODEMS BIG BOARD

There are no solid criteria for ranking modems yet. For now, the order is based on each modem's status, adoption and performance. Firmer criteria will come in the coming weeks.

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Modem</th>
      <th>By</th>
      <th>Status</th>
      <th>Band</th>
      <th>Created</th>
      <th>License</th>
      <th>On-air talks to</th>
      <th>Host</th>
    </tr>
  </thead>
  <tbody>
    {% for m in modems %}
      {% assign num = m.number | prepend: '0' | slice: -2, 2 %}
      <tr>
        <td>{{ num }}</td>
        <td><a href="{{ m.url | relative_url }}" target="_blank" rel="noopener noreferrer">{{ m.title }}</a></td>
        <td>{{ m.board.by }}</td>
        <td>{{ m.board.status }}</td>
        <td>{{ m.board.band }}</td>
        <td>{% if m.created and m.created != "" %}{{ m.created }}{% if m.created_from_source %}**{% endif %}{% if m.created_from_domain %}***{% endif %}{% else %}—{% endif %}</td>
        <td>{{ m.board.licence }}</td>
        <td>{% if m.talks_vara %}<strong>{{ m.board.on_air }}</strong>{% else %}{{ m.board.on_air }}{% endif %}</td>
        <td>{{ m.board.host }}</td>
      </tr>
    {% endfor %}
  </tbody>
</table>

**What the Status column means.** These are my own groupings, not labels from the developers. Version numbers and details are on each modem's page.

- **Production:** established or regularly released, and in everyday use.
- **Pre-production (beta testing):** usable on the air, but still in beta or field test, or still settling.
- **Development:** software exists, but it's still being built: alpha, experimental, changing quickly, or not yet proven on the air.
- **Design:** a specification or plan, with no working software yet.

\*\* Created date taken from the file dates in the project's source code.

\*\*\* Created date is the date the project's website domain was registered. The project publishes no release history, so this is the earliest public date available.

## Other types of modems
{: #other-modems }

These aren't ham radio modems. They're listed separately because they may still interest people who follow software modems, and they aren't counted in the totals above.

<table>
  <thead>
    <tr>
      <th>Modem</th>
      <th>By</th>
      <th>Status</th>
      <th>Used on</th>
      <th>Created</th>
      <th>License</th>
      <th>Talks to</th>
      <th>Host</th>
    </tr>
  </thead>
  <tbody>
    {% for m in other_modems %}
      <tr>
        <td><a href="{{ m.url | relative_url }}" target="_blank" rel="noopener noreferrer">{{ m.title }}</a></td>
        <td>{{ m.board.by }}</td>
        <td>{{ m.board.status }}</td>
        <td>{{ m.board.band }}</td>
        <td>{{ m.created | default: '—' }}</td>
        <td>{{ m.board.licence }}</td>
        <td>{{ m.board.on_air }}</td>
        <td>{{ m.board.host }}</td>
      </tr>
    {% endfor %}
  </tbody>
</table>

{% if source_post %}
The board started as [{{ source_post.title }}]({{ source_post.url | relative_url }}), a snapshot as of 5 December 2026. This page is kept up to date as the modems change.
{% endif %}

## Community Testing
{: #community-testing }

Independent testing by members of the ham radio community.

- **Jeremy (VA3ZTF): hf-modem-bench.** A project testing modems with Winlink. Current report: [wgn-report.pdf](https://github.com/jjones9527/hf-modem-bench/blob/main/docs/wgn-report.pdf){:target="_blank" rel="noopener noreferrer"} · Project: [jjones9527/hf-modem-bench](https://github.com/jjones9527/hf-modem-bench){:target="_blank" rel="noopener noreferrer"}
- **K5CG and K3JSJ: Data2G and ARDOP Burst Mode.** Successfully validated [Data2G]({{ '/modems/data2g/' | relative_url }}) and [ARDOP Burst Mode]({{ '/modems/ardop-burst/' | relative_url }}) through QSOs and VMails using VarAC and SafecomLink.
- **N4TYS and members of the MDC Digital EMCOMM group: ARDOP Burst Mode.** Have been testing [ARDOP Burst Mode]({{ '/modems/ardop-burst/' | relative_url }}) with Winlink HF P2P on 40 m, and have given feedback to the developer.

## Help keep the board up to date
{: #submit-an-update }

The modem scene is moving fast, and the board is only as good as the information behind it. If you're a modem developer or a member of the community and you have a correction, a new release, on-air test results, or a modem that should be on the board, please send it in. Email me at [k3jsj@arrl.net](mailto:k3jsj@arrl.net?subject=MODEM%20BOARD%20UPDATE) with the subject line **"MODEM BOARD UPDATE"**.

## Updates
{: #updates }

- **2027-01-01:** The Status column now uses four groups: Production, Pre-production (beta testing), Development and Design, and the Band column now shows FM modems as VHF (FM) / UHF (FM). Moved [BinModem]({{ '/modems/binmodem/' | relative_url }}), a dial-up phone line modem, to a new [Other types of modems](#other-modems) section. Added [Venus_digimode]({{ '/modems/venus/' | relative_url }}) (DF4IAH's open HF modem for Winlink, not yet proven on the air). Reordered the board and checked the other 18 modems for new releases and links. **[Aether HF]({{ '/modems/aether-hf/' | relative_url }}) betas broke on-air compatibility**: 0.3.0-beta.45 and later can't connect to older versions, including stable 0.2.0. [Data2G]({{ '/modems/data2g/' | relative_url }}) 1.0 is out (now 1.0.5) and can't talk to 0.x. [ARDOP Burst Mode]({{ '/modems/ardop-burst/' | relative_url }}) is now a public beta in the Winlink programs, with ARDOP2 for macOS and Linux. [Mercury]({{ '/modems/mercury/' | relative_url }}) 1.9.29 works with 1.9.28. [oso-modem]({{ '/modems/oso-modem/' | relative_url }}) has been redesigned and now runs over a cable with Winlink Express. New versions for [hfmodem]({{ '/modems/hfmodem/' | relative_url }}), [Signum]({{ '/modems/signum/' | relative_url }}), [open-hf-2800]({{ '/modems/open-hf-2800/' | relative_url }}) and [BinModem]({{ '/modems/binmodem/' | relative_url }}), and new links for [VARA]({{ '/modems/vara/' | relative_url }}), [ARDOP]({{ '/modems/ardop/' | relative_url }}), the [XARA family]({{ '/modems/xara/' | relative_url }}), [opennmsmodem]({{ '/modems/opennmsmodem/' | relative_url }}) and [MODEM73]({{ '/modems/modem73/' | relative_url }}).
- **2026-12-18:** Updated seven modems for new releases. **[Mercury]({{ '/modems/mercury/' | relative_url }}) broke on-air compatibility twice**: 1.9.27 refuses 1.9.26 and older, and 1.9.28 refuses 1.9.21 to 1.9.27, so upgrade every station together. [Data2G]({{ '/modems/data2g/' | relative_url }}) 1.0 betas can't talk to 0.x (final 1.0.0 due 27 Dec). [Aether HF]({{ '/modems/aether-hf/' | relative_url }}) now runs FM in beta. [VardeFM]({{ '/modems/vardefm/' | relative_url }}) 0.3.3 is MIT OR Apache-2.0. [MODEM73]({{ '/modems/modem73/' | relative_url }}) is at v2.5.0, and new versions for [Signum]({{ '/modems/signum/' | relative_url }}), [open-hf-2800]({{ '/modems/open-hf-2800/' | relative_url }}) and [BinModem]({{ '/modems/binmodem/' | relative_url }}).
- **2026-12-14:** Added three modems: [hfmodem]({{ '/modems/hfmodem/' | relative_url }}) (W9SSJ's open PACTOR, VARA and ARDOP modems in one station, a developer prerelease), [ARDOP]({{ '/modems/ardop/' | relative_url }}) (Winlink's open protocol, now with ARSFI's cross-platform ARDOP_CPP in beta) and [ARDOP Burst Mode]({{ '/modems/ardop-burst/' | relative_url }}) (W4PHS's new OFDM/LDPC link inside ARDOP, in field test).
- **2026-12-11:** Added three modems: [BinModem]({{ '/modems/binmodem/' | relative_url }}) (a dial-up softmodem for phone lines, not radio), [open-hf-2800]({{ '/modems/open-hf-2800/' | relative_url }}) (NT7S's open 2.8 kHz HF modem, in beta) and [Signum]({{ '/modems/signum/' | relative_url }}) (a software P1/P2/P3 modem that works with PACTOR Winlink gateways).
- **2026-12-06:** Added a Created column with first-release dates, source code links on every modem page, and the Community Testing section; SPEEDBIRD now shows VARA HF + SBP on air.
