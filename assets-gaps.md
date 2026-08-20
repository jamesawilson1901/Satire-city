# SatireCity — Asset Gaps

Everything from the MVP list that this pass could **not** close with a licence-confirmed CC0 (or
acceptable CC-BY) match. Ordered by how much it blocks the build.

---

## 1. Power plants — the hero assets — mostly unfilled

This is the honest headline: **three of the four power plants have no verified match.** I did not
stretch a bad model into the row.

| Asset | Status | What I found |
|---|---|---|
| **Coal plant** | **Gap** | No CC0 or confirmed-CC-BY low-poly coal plant found. Sketchfab has several plausible ones (e.g. "Low Poly Coal Plant stylized – animated" by ClimateHackerz, which even has animated stack smoke, and "Coal Power Station" by MRowa) — but **Sketchfab was unreachable from this environment, so no licence was confirmed for any of them.** Unapproved leads, not manifest entries. |
| **Gas plant** | **Gap** | Nothing found at any licence, CC0 or otherwise. Gas plants are a rare subject in free low-poly libraries; coal and nuclear dominate because they have iconic silhouettes. |
| **Solar** | **Conditional** | One well-shaped candidate: OpenGameArt's "Solar Panel" — a single low-poly panel supplied **as glTF**, which is the repeatable unit the brief asked for. Licence unconfirmed (page blocked). If it reads CC0 on the page, this row closes with no further work. |
| **Storage / battery** | **Gap** | No purpose-built low-poly battery/BESS structure at a confirmed free licence. Search surfaced Sketchfab BESS containers and various prop-scale batteries, licences unknown, and several explicitly restricted. |

### The pragmatic route, if you don't want four bespoke models

Kenney's **Factory Kit** (140+ objects, CC0) plus **City Kit (Industrial)** (25 assets, CC0) are a
parts bin of tanks, pipes, stacks and machinery in exactly the target style and, critically, on the
same grid and palette as the residential tiles. Composing the plants from those parts is likely
*faster and better-looking* than hunting for four one-off models that will all clash with each other
and with the city:

- **Coal** — squat block + 2–3 tall stacks + a coal heap. The dirty read comes from the stacks and the smog emitter, not from mesh detail.
- **Gas** — same footprint, different silhouette: horizontal cylindrical tanks + a single slim flare stack. Reads "cleaner but still fossil", which is the satirical point.
- **Battery** — a row of shipping-container-shaped boxes. Real grid batteries *are* containers, so a container model from the Industrial kit is not a compromise, it is accurate.
- **Solar** — one panel unit tiled across the plot, which is what the brief wanted anyway.

**Caveat on that route:** I could not open the Kenney pages, so I have not seen the per-model list of
either kit. Confirm the parts actually exist before committing to composition over bespoke modelling.

---

## 2. Water tile — gap (optional for MVP)

The brief marked this "only if trivial to find alongside the ground set" — it wasn't. The
Starter-Kit-City-Builder set has grass and pavement but no water. Kenney's Nature Kit has waterfall
and cliff pieces rather than a flat square water tile, and the Hexagon Kit's water tiles are hex, so
they don't fit a square grid. Cheapest fix if you want water later: a flat plane with a scrolling
shader, no asset needed.

---

## 3. UI icons — no single CC0 set covers all four

Kenney's icon packs, which would have been the ideal CC0 answer, cover only half the HUD. Enumerated
directly:

- **Cash** ✔ `coin.png` (Game Icons Expansion)
- **Power** ✔ `power.png` (Game Icons)
- **Population** ✘ nothing — no crowd/people icon in either pack
- **Approval** ✘ nothing — no thumbs-up or sentiment icon in either pack

So the four-icon set requires a non-CC0 decision:

- **Lucide (ISC)** — covers all four, permits commercial use, requires only licence-notice retention, no visible credit. Recommended.
- **game-icons.net (CC-BY)** — covers all four with more character, but **requires attribution, credited per contributing artist**. Flagged in the manifest as *"CC-BY — needs attribution + commercial-use confirmed"* per the brief's rule. Commercial use is permitted under CC BY; I verified the CC-BY designation on the project's own GitHub repo but could not open game-icons.net to confirm the exact licence version (the site states CC BY 3.0) or the artist list.

If a strict CC0-only line matters more than icon quality, the fallback is drawing four flat glyphs
by hand — they are four simple shapes.

---

## 4. Smog "truth layer" — expect to build, not source

Per-chimney plumes are covered: Kenney Smoke Particles is CC0 and verified, with 25 black-smoke
frames. But the city-wide haze whose density tracks the real-vs-reported emissions gap is a
Three.js fog/shader problem, not a purchasable asset. Budget code time, not sourcing time.

---

## 5. Method caveat that affects every "[V2] search" row

This session's network egress permitted only GitHub and the search index. **kenney.nl,
quaternius.com, poly.pizza, opengameart.org, sketchfab.com, itch.io and game-icons.net were all
blocked**, API subdomains included. Consequences worth knowing before anyone acts on the manifest:

1. Rows marked **[V1]** are solid — I read the files and the licence text.
2. Rows marked **[V2]** have licence and asset counts corroborated by search results for the official
   page, but nobody has opened those pages. Kenney's CC0 status is about as safe an assumption as
   exists in this space (and I did read Kenney's verbatim licence text from a GitHub mirror), but
   *per-pack* format availability and model lists are unconfirmed.
3. Rows marked **[V3]** are leads only and are repeated here as gaps.
4. Sketchfab and Poly Pizza — the two sources most likely to hold a one-off coal or gas plant — were
   the ones I could not reach at all. **A follow-up pass from an unrestricted network should search
   Sketchfab with the CC0 licence filter and Poly Pizza before concluding the power plants need
   bespoke modelling.** That is the single highest-value next action.
