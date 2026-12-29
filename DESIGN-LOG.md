# Design log: Coding Roadmap redesign (DADA-lite, Adaptive)

The previous version is kept on the branch `legacy-2026-10-29`: a single ASCII diagram in a file called `Roadmap`.

## Brief
Turn a one-file ASCII roadmap into a site that a newcomer can read at a glance and use as a reading list. It is multi-page: one page per line, plus home, About and 404.

## Anchors
- **Harry Beck's London Underground diagram.** Topology over geography, 45-degree diagonals, parallel lines that never cross, and stations as ticks.
- **Massimo Vignelli's NYC subway signage.** Coloured line bullets with a short identifier serve as the navigation.
- **Edward Tufte's data-ink ratio.** The map is the hero. There is no illustration and no marketing copy.

## Concept
Fundamentals is the trunk. At a "Change here" hub, Frontend, Backend, DevOps and Machine learning branch off in parallel. Each stage is a station. On a line page the route runs down the left edge, and every tool is a chip linked to its official documentation. About keeps the original ASCII diagram verbatim.

## Premortem (inline)
1. **The map would be unreadable on phones.** It scrolls sideways, opens at the interchange and says so, and the line cards below repeat it as plain links.
2. **Colour alone identifies the lines.** Every line also has a numbered bullet (0–4) and a written name.
3. **The metaphor implies a fixed order.** About says the lines are directions to specialise in, not a sequence.

## BREAK move
There is no hero image: the network map is the first thing under the title, and the whole roadmap fits in one glance at 1440.

## Panel R1 (Debord, Shklovsky, Beck/Garland, Krug, Cairo)
All five critics said "ship with fixes"; the full text is in `panel/R1/panel.md`. Must-fixes and how each was resolved:

| Must-fix | Resolution |
|---|---|
| Fundamentals and Frontend both used the bullet "F" | Explicit `bullet` per line in `roadmap.json`: 0 for the trunk, then 1–4 |
| Line names were in line colours, which failed in dark mode | Names are in ink and sit above the track, just after each bend; colour stays on the track |
| Map labels rendered at about 9 px | Station names are 19 viewBox units, the map runs wider than the text column (max 1680 px), and labels measure about 15.6 px on screen at 1440 |
| The phone map showed empty track | On narrow screens the map opens scrolled to the interchange, with a sideways-swipe hint and an edge fade |

"Should" items that were also done:
- The phone nav is one scrolling row.
- Duplicate station names are renamed ("Server code", "DB operations").
- The five line cards sit in one row at 1440.

The panel converged, so there was no R2. Before the panel, the dark-mode Fundamentals line (near-black on near-black) was fixed by using an ink variable that flips with the colour scheme.

## Measured after the last edit
- **Pages:** 8 pages × 2 widths × 2 colour schemes.
- **Horizontal overflow:** none.
- **AA contrast failures:** none.
- **Map label/track/stop overlap test:** `[]`.
- **Targets under 24 px:** only three inline text links inside sentences (Fundamentals, GitHub, Angular), which WCAG 2.5.8 exempts.
- **Doc links:** checked with curl. MySQL and Adobe XD refuse automated requests but are the official URLs.

## Open items
- The map's SVG text is not covered by the automated contrast check. Line names were moved to ink partly for that reason.
- Topics with no single official page (design systems, prototyping, 2FA, SSO) are shown as dashed, unlinked chips.

## 2026-11-11: Learn C and its family added
Added "Learn C and its family (hands-on)" (https://learnc.shadw.app) to Fundamentals › First languages, after C and C++. This matches the other hands-on links (Learn CSS, Learn Groovy, Learn Solidity). Measured: the chip is 299x58 px at 375 wide and 306x40 px at 1440, with no horizontal overflow at either size. The station's tool count went from 6 to 7.

## 2026-11-11: the portfolio's other developer sites linked
Owner asked for Kubernetes and any other developer site from the portfolio that the roadmap missed. Added beside the topic each one teaches:
- Backend: Learn Docker and Learn Kubernetes (Microservices), Learn Rust (Server-side languages), Learn Hypercore (APIs and protocols)
- DevOps: How the internet is run (Networking)
- ML and AI: UTCP and MCP compared, and shadw-MCP (Model deployment)
- Web3: Blockchain infrastructure explained (Beyond Ethereum)
- Fundamentals: HolyC and TempleOS, Microcontrollers, Learn Bash, Learn COBOL, Esoteric languages (First languages); Developer map (Algorithms and data structures)

Measured: 9 pages at 375 and 1440 wide, no horizontal overflow. "Developer map: how computers work" wrapped inside its chip at 375, so it was shortened to "Developer map".

## 2026-11-11: reorganised so no station is crowded
The owner said First languages held too much (10 chips) and asked for a more logical organisation. Every station now holds 0 to 5 topics, and each topic sits where its subject lives:
- **Fundamentals** (6 stations): First languages (C, Python, JavaScript); new **The command line** (Bash manual, Learn Bash); new **How computers work** (Developer map); then Algorithms, OOP and Version control.
- New line **6, Systems and languages** (teal #007d8a, 4.88:1 white on teal): Systems languages (C++, Rust, Learn C, Learn Rust), Operating systems (Linux kernel docs, HolyC and TempleOS), Hardware and microcontrollers (Arduino, ESP-IDF, Microcontrollers), Legacy languages (GnuCOBOL, Learn COBOL), Language curiosities (Esolang wiki, Esoteric languages). Teal rather than brown: brown sat beside Web3's orange on the map and the two read as one.
- **Backend**: Server-side languages (9) split into Dynamic languages (5) and Compiled languages (4); Microservices became Serverless (3) once containers moved.
- **DevOps**: new Containers and orchestration (Docker, Kubernetes and their hands-on guides).
- **ML and AI**: new Agents and tools (MCP docs, UTCP and MCP compared, shadw-MCP); Model deployment back to Flask and FastAPI.
- The map got short names for every new station, and the build now refuses a map label longer than 15 characters (the first build overlapped six labels). The line cards put Fundamentals across the full row, so the six lines fill two even rows of three.

Measured after the last edit: 10 pages at 375 and 1440, no horizontal overflow; no map labels overlap (screenshot).

## 2026-11-15: PHP and Learn PHP added
Added "PHP" (https://www.php.net/docs.php) and "Learn PHP (hands-on)" (https://github.com/SolutionsAsService/LearnPHP) to Backend > Dynamic languages, in teaching order before "Laravel (PHP)". The guide links to its repository because the rebuilt site is a Laravel app and a live address was not confirmed. Measured on the Backend page: the chips are 65x40 px and 201x40 px at both 390 and 1440 wide, with no horizontal overflow. The station's tool count went from 5 to 7. Open: every chip on the roadmap is 40 px tall, under the 44 px touch floor; it predates this change and applies to the whole site.

## 2026-12-28: Learn PHP link updated
"Learn PHP (hands-on)" now links to https://learnphp.shadw.app instead of the GitHub repo.
