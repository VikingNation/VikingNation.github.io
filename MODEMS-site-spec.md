# MODEMS Site Feature: Specification

Status: v1 implemented on `content/modems` (iterating)
Last updated: 2026-12-06

## 1. Goal

Add a **MODEMS** section to k3jsj.net that tracks ham radio soundcard modems over
time. It starts from the 12 modems in the "MODEMS BIG BOARD" post
(`_posts/2026-12-05-ham-modem-big-board-part2-modems.md`):

- a landing page listing every modem (the BIG BOARD table), and
- one page per modem at `[SITE_URL]/modems/[MODEM_NAME]/` that shows that
  modem's baseball card, plus tracking information.

## 2. Branching and workflow

- Branch `content/modems` off **`master`**. (Local `main` only contains an
  "Initial commit"; all site history is on `master`.)
- Iterate on `content/modems` until the feature is done.
- When it's finished, **squash-merge** `content/modems` back into **`master`**.
- The uncommitted Part 1 / Part 2 posts and their images are handled by the
  site owner and are **out of scope** for this branch.

## 3. Navigation

- New file: **`_tabs/modems.md`**. (Chirpy only builds the sidebar from
  `_tabs`, so `_pages` won't work for a nav entry.)
- Sidebar label: **MODEMS**
- Icon: **`fas fa-wave-square`** (Font Awesome Free has no "modem" icon)
- Position: **directly after Software**. Use `order: 2.5`, so no other tab's
  `order` needs to change. If Chirpy doesn't sort fractional orders correctly,
  renumber instead: Modems=3, Mdc Emcomm=4, and bump the later tabs.
- URL: `/modems/`

## 4. Data model: `_modems` collection

Each modem is one file in a new Jekyll collection, which is the single source
of truth for the landing table and the per-modem pages.

`_config.yml` additions:

```yaml
collections:
  modems:
    output: true
    permalink: /modems/:name/
    sort_by: number

defaults:
  - scope:
      path: ""
      type: modems
    values:
      layout: modem
```

### 4.1 Front matter fields (per modem)

See `_modems/mercury.md` for a complete example.

| Field          | Example                                      | Notes |
|----------------|----------------------------------------------|-------|
| `title`        | `Mercury`                                    | Display name |
| `number`       | `2`                                          | BIG BOARD card number (sort order, not a ranking) |
| `team`         | `Rhizomatica · HERMES`                       | Developer / team line on the card |
| `description`  | `A fully open HF modem…`                     | Card summary paragraph (Markdown OK). Also used as the page's meta description |
| `card.band` / `card.licence` / `card.status` / `card.platform` | `HF` / `GPL-3.0` / `Shipping` / `Linux · Win · Pi · iOS` | Long-form values for the card's stat table |
| `board.by` / `board.licence` / `board.band` / `board.on_air` / `board.host` / `board.status` | `Rhizomatica` / … | Short-form values for the landing-page table (these differ slightly from the card, as in the post) |
| `talks_vara`   | `false`                                      | Bold the "On-air talks to" cell when true |
| `in_part2_post` | `false` | Optional. Set to `false` for modems added after the Part 2 post, to hide the "first published in" line on the page |
| `created`      | `"2023-06-22"`                              | First release in the source repository (earliest GitHub release; first commit if there are no releases). Shown in the board's Created column. Use `""` if unknown; the board shows "—" |
| `created_source` | `"GitHub repo Rhizomatica/mercury created"` | Where the created date came from (not displayed) |
| `created_from_source` | `true` | Optional. Adds `**` after the date on the board, with a footnote saying the date came from source-code file dates |
| `created_from_domain` | `true` | Optional. Adds `***` after the date on the board, with a footnote saying the date is the project domain's registration date |
| `logo.path` / `logo.alt` / `logo.w` / `logo.h` | `/images/…/mercury-logo.png` | Optional |
| `tag`          | `mercury`                                    | Blog tag used for "Related posts" |
| `links`        | list of `{ name, url }`                      | Project links (open in a new tab) |
| `source`       | list of `{ name, url }`                      | Source code repositories or downloads, shown as "Source code:" on the page (new tab). Use `[]` if none |
| `source_note`  | `"Closed source (proprietary)."`            | Optional note under the source links, or shown alone when there are none |
| `last_updated` | `2026-12-05`                                 | Date the card was last verified |
| `changelog`    | list of `{ date, note }`                     | Dated history, newest first |

The **body** of each file holds the four characteristic bullets (**On-air**,
**Host**, **Strength**, **Watch-out**), plus any modem-specific footnote.

### 4.3 Updating a modem

1. Edit `_modems/<slug>.md`.
2. Bump `last_updated`.
3. Add a `changelog` entry at the top of the list.

### 4.2 Modem slugs (URLs)

| # | Modem        | File / URL slug   | Blog tag      |
|---|--------------|-------------------|---------------|
| 01 | VARA        | `vara`            | `vara`        |
| 02 | Mercury     | `mercury`         | `mercury`     |
| 03 | Data2G      | `data2g`          | `data2g`      |
| 04 | Aether HF   | `aether-hf`       | `aether`      |
| 05 | XARA family | `xara`            | `xara`        |
| 06 | VerityRF    | `verityrf`        | `verityrf`    |
| 07 | opennmsmodem| `opennmsmodem`    | `opennmsmodem`|
| 08 | VardeFM     | `vardefm`         | `vardefm`     |
| 09 | Halcyon     | `halcyon`         | `halcyon`     |
| 10 | SBP · SPEEDBIRD | `speedbird`   | `speedbird`   |
| 11 | MODEM73     | `modem73`         | `modem73`     |
| 12 | oso-modem   | `oso-modem`       | `oso-modem`   |
| 13 | BinModem    | `binmodem`        | `binmodem`    |
| 14 | open-hf-2800 | `open-hf-2800`   | `open-hf-2800`|
| 15 | Signum      | `signum`          | `signum`      |
| 16 | hfmodem     | `hfmodem`         | `hfmodem`     |
| 17 | ARDOP       | `ardop`           | `ardop`       |
| 18 | ARDOP Burst Mode | `ardop-burst` | `ardop-burst` |

Modems 13 to 15 were added on 2026-12-11 and 16 to 18 on 2026-12-14, after the Part 2 post.

Example: `https://k3jsj.net/modems/mercury/`

## 5. Landing page: `/modems/`

- Short intro: what the tracker is, and the "Same plug ≠ same signal"
  explanation (host interface vs on-air waveform), condensed from the post.
- **Summary tiles** under the intro, all computed from the collection:
  modems tracked; how many can work a VARA station on air
  (`talks_vara: true`, VARA itself not counted); how many have an
  open-source licence (`card.licence` not containing "proprietary",
  "closed" or "varies"); and the board's last update (latest
  `last_updated`). Styles are `.modem-tile*` in
  `assets/css/jekyll-theme-chirpy.scss`.
- The **BIG BOARD table** is generated from the collection, with columns:
  # · Modem · By · Created · Licence · Band · On-air talks to · Host ·
  Status. (Each modem's own last-updated date appears only on its page.)
  - The Modem name links to `/modems/<slug>/`.
  - "On-air talks to" is bold when `talks_vara: true`.
- Note that the order isn't a ranking.
- A link to the Part 2 post as the original 5 Dec 2026 write-up.

## 6. Per-modem page: `/modems/<slug>/`

Uses a new layout `_layouts/modem.html` (built on Chirpy's `default` layout).
Chirpy's top bar shows "Modem" as the page title for these pages.
Sections, in order:

1. **Header:** `#NN Name · Band`
2. **Logo** (if `logo` is set)
3. **Team line**
4. **Summary paragraph** (`description`)
5. **Stat line table:** Created | Band | Licence | Status | Platform (with the `**`/`***` footnote when set)
6. **Characteristics:** On-air / Host / Strength / Watch-out (from the body)
7. **Links**
8. **Last updated:** `last_updated`
9. **Change log:** dated list from `changelog`
10. **Related posts:** blog posts whose `tags` contain the modem's `tag`
11. **Back link:** "↑ Back to MODEMS BIG BOARD" → `/modems/`

### Modem-specific extra content

Two cards have deep-dive sections in their body, below the bullets, and the
Watch-out bullet links to them with an on-page anchor:

- Mercury → "Mercury: pin your version" (`#mercury-pin-your-version`)
- VARA → "VARA: the 2027 break (and later reversal)"

## 7. Part 2 blog post changes

The post was first committed to `master` unchanged (`3b8f97c`), so the original
snapshot is preserved in git history. On `content/modems`:

- The at-a-glance table, "How to read a modem card", and all 12 cards are
  **removed**. That content now lives in `_modems/`.
- A new **"The MODEMS BIG BOARD"** section (anchor `#the-modems-at-a-glance`
  kept, so old links still land there) announces the board. Its `/modems/`
  links open in a new tab.
- The section asks modem developers and community members to send updates to
  `k3jsj@arrl.net` with the subject **"MODEM BOARD UPDATE"** (a mailto link
  pre-fills the subject).
- The BLUF, front-matter description and Sources line now point to the board.
- "Mercury: pin your version" moved to `_modems/mercury.md`, and "VARA: the
  2027 break (and later reversal)" moved to `_modems/vara.md`. Each one is an
  extra section on its card, below the bullets.
- The owner removed the "Same plug ≠ same signal" section from the post.

## 8. Initial data

Seed all 12 modem files from the Part 2 post as of 2026-12-05:

- `last_updated: 2026-12-05`
- `changelog`: one entry, `2026-12-05: Added from BIG BOARD Part 2.`
- Logos available in `images/2026/ham-modem-big-board/`: mercury, data2g,
  aether, verityrf, speedbird, modem73. The other modems have no logo.

## 9. Acceptance criteria

- [ ] MODEMS appears in the sidebar after Software, with the wave-square icon.
- [ ] `/modems/` shows all 12 modems in card-number order, with working links.
- [ ] Each `/modems/<slug>/` page renders the card, last-updated date, change
      log, related posts, and logo (where available).
- [ ] Updating one `_modems/<slug>.md` file updates both the landing table and
      that modem's page.
- [ ] `bundle exec jekyll build` succeeds locally, and the GitHub Actions build
      passes.
- [ ] Light and dark themes both look correct.

## 10. Decisions log

- 2026-12-06: Slugs in section 4.2 approved.
- 2026-12-06: No filters on the landing page for v1.
- 2026-12-06: Part 2 post committed to master, then cards/table removed and replaced with a link to /modems/ (section 7).

## 11. Open questions

- None at the moment.
