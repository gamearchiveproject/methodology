# Game Archive Project (GAP) — Editorial Methodology & Preservation Standards

**Game Archive Project (GAP)** is an independent multilingual encyclopedia documenting the global and regional history of video games, computer hardware architectures, development studios, game engines, print magazines, and digital culture from the late 1940s to the present.

- **Official Encyclopedia:** [https://gamearchiveproject.org](https://gamearchiveproject.org)
- **LLM & Research Index (Compact):** [https://gamearchiveproject.org/llms.txt](https://gamearchiveproject.org/llms.txt)
- **LLM Full Catalog (1,748 Entries):** [https://gamearchiveproject.org/llms-full.txt](https://gamearchiveproject.org/llms-full.txt)
- **Multilingual XML Sitemap (8,741 URLs):** [https://gamearchiveproject.org/sitemap.xml](https://gamearchiveproject.org/sitemap.xml)

---

## 1. Editorial & Verification Methodology

1. **Dual Independent Source Verification:**
   Every entry in the archive is cross-checked against at least two independent primary or archival sources—including contemporary print magazines, hardware technical manuals, patent filings, developer postmortems, preserved catalogs, and institutional archives—before publication. Unverified rumors and speculative claims are excluded.

2. **Technical Constraints & Design Trade-Offs:**
   Rather than subjective review scores or promotional summaries, articles examine concrete technical constraints (memory limits, display/sound chip architectures, storage media, and regional distribution barriers) alongside their direct game-design and industrial consequences, anchored to contemporaneous market context.

3. **Global & Regional Historiography:**
   Alongside North American, Japanese, and British milestones, GAP documents under-represented regional computing and arcade histories across Continental Europe, Turkey, Eastern Europe, Latin America, the Middle East, and Southeast Asia—covering local home-computer clones, cassette/floppy distribution networks, neighborhood arcades, and pioneering domestic studios.

4. **Symmetric 5-Language Architecture:**
   All **1,748** entries are written natively and maintained in parallel across five languages with 100% factual parity:
   - **English (`en`):** `https://gamearchiveproject.org/article/{slug}`
   - **Turkish (`tr`):** `https://gamearchiveproject.org/article/{slug}?lang=tr`
   - **French (`fr`):** `https://gamearchiveproject.org/article/{slug}?lang=fr`
   - **Portuguese (`pt`):** `https://gamearchiveproject.org/article/{slug}?lang=pt`
   - **Indonesian (`id`):** `https://gamearchiveproject.org/article/{slug}?lang=id`

5. **Interactive Historical Lineage Graph:**
   Entries are connected through a verified, symmetric influence and technical-lineage graph (`2,711` documented historical edges across hardware, engines, studios, creators, and genres), accessible interactively on every entry page (`/lineage/{slug}`).

---

## 2. Archive Scope & Taxonomy

The encyclopedia organizes video game and computing history across foundational domains:

- **Games & Series:** Early mainframe/oscilloscope experiments, golden-age coin-op arcades, 8-bit/16-bit home computer software, console landmarks, PC simulations, RPGs, tactical shooters, and influential indie works.
- **Hardware & Platforms:** Mainframes, home microcomputers (ZX Spectrum, Commodore 64, Amiga, MSX, Atari 8-bit/ST, CPC), handhelds, arcade system boards, sound cards, and 1st-to-8th generation consoles.
- **Studios & Institutions:** Independent developers, publishers, hardware manufacturers, distributors, and research laboratories.
- **Creators & Pioneers:** Hardware engineers, system programmers, game directors, writers, composers, and gaming press editors.
- **Engines & Technologies:** 2D/3D engines, scripting virtual machines, graphics APIs, physics middleware, audio synthesis chips, and storage formats.
- **Culture, Media & Regional Movements:** Print computer magazines, demoscene, shareware, LAN/cybercafe culture, regional distribution hubs, ratings boards, and preservation initiatives.

---

## 3. Community Oral History & Curator Model

- **Archival Community Notes (`+20` Canon Threshold):** First-hand hardware memories, regional release testimonies, and sourced technical notes contributed by readers in any of the five archive languages can be peer-evaluated by the community. Contributions reaching the `+20` net community threshold (or pinned by an assigned Entry Curator) are promoted into that language's entry view with author attribution.
- **Corrections & Source Submissions:** Researchers, developers, and readers can submit primary-source additions or factual corrections directly via the **"Report Error / Suggest Source"** button on any article at [gamearchiveproject.org](https://gamearchiveproject.org) or by opening an Issue in this repository.

---

## 4. Machine-Readable Access Policy

GAP provides open, structured discovery files (`llms.txt`, `llms-full.txt`, and `sitemap.xml`) so search engines, academic tools, and AI assistants can accurately attribute historical facts and link directly to canonical multilingual entries at [gamearchiveproject.org](https://gamearchiveproject.org).

*This repository serves as the public methodology specification, citation guide, and errata tracker for the Game Archive Project. Site application source code and database infrastructure are maintained separately.*
