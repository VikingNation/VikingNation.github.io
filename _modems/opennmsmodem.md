---
title: "opennmsmodem"
number: 10
team: "No More Secrets group"
description: "A from-scratch C11 implementation of VARA HF and FM. Linux and Pi-first (Pi Zero to Pi 5), and it can also be built for Windows. The GUI is a separate, optional program."
card:
  band: "HF / VHF (FM) / UHF (FM)"
  licence: "MIT"
  status: "Development · 0.1.5 (1 Dec 2026), bench tested"
  platform: "Linux · Raspberry Pi · Windows (build from source)"
board:
  by: "No More Secrets"
  licence: "MIT"
  band: "HF / VHF (FM) / UHF (FM)"
  on_air: "VARA"
  host: "8300/8301 + KISS"
  status: "Development"
talks_vara: true
created: "2026-11-30"
created_source: "No GitHub releases. First commit: nmsgroup/opennmsmodem on GitLab, 2026-11-30 (already version 0.1.5). The No More Secrets VARA specification was published 2026-11-21."
source:
  - name: "nmsgroup/opennmsmodem (GitLab, the original)"
    url: "https://gitlab.com/nmsgroup/opennmsmodem"
  - name: "hb9tob/opennmsmodem"
    url: "https://github.com/hb9tob/opennmsmodem"
  - name: "hiperiondev/opennmsmodem"
    url: "https://github.com/hiperiondev/opennmsmodem"
source_note: "The original is on the No More Secrets Group's GitLab; the hiperiondev copy names it as its source. All three hold version 0.1.5."
tag: "opennmsmodem"
links: []
last_updated: 2027-01-01
changelog:
  - date: 2027-01-01
    note: "Added the original repository, on the No More Secrets Group's GitLab. Still at 0.1.5. Checked FM support in the README and source: added the Narrow/Wide, digipeater and test details, and corrected \"Linux only\" (it can also be built for Windows)."
  - date: 2026-12-05
    note: "Added from BIG BOARD Part 2."
---

- **On-air:** **VARA, true compatibility** (project claim): HF 4.9.0 to 4.9.3, FM 4.4.0 to 4.4.3. On FM it has both Narrow and Wide modes, answers VARA FM's ping and autotune, and can act as a digipeater (one or two hops).
- **Host:** 8300/8301, KISS on 8100. Drops onto gateway and go-box Pis.
- **Strength:** Tested against the real VARA HF and VARA FM programs on an automated bench. Spec PDFs were published 21 Nov 2026.
- **Watch-out:** A bench claim at this stage: the tests run on one computer over virtual audio cables, with nothing sent over a radio, and on-air reports are still to come. Its FM side reuses the HF busy detector, which the project lists as a limitation. Encrypted (AES) VARA links are refused by design. Developed by an anonymous group that has not revealed its members' identities.
