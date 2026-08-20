# SatireCity — Asset Manifest (MVP sourcing pass)

**Status:** discovery and licence-verification only. Nothing has been downloaded, converted or
integrated. Every row below is a candidate to pull down in a later pass.

**Target style reference:** [`lo-th/3d.city`](https://github.com/lo-th/3d.city) — verified MIT
licensed, Three.js + micropolisJS, ships its world as a single `assets/models/world.glb` (plus
`cars.glb`) with Draco compression. Useful as a *tone and camera* reference; not usable as an asset
source, because the geometry is one monolithic world GLB rather than per-building models, and the
MIT licence covers the repo as a whole rather than stating asset provenance per model.

---

## How to read the "Verified" marker in Notes

This session runs behind an egress proxy that only permits `github.com`,
`api.github.com`, `raw.githubusercontent.com` and the web-search index. `kenney.nl`,
`quaternius.com`, `poly.pizza`, `opengameart.org`, `sketchfab.com`, `itch.io` and
`game-icons.net` were **all blocked at fetch time** (`EGRESS_BLOCKED`), including their API
subdomains. So verification comes in three strengths, and each row says which it got:

| Marker | Meaning |
|---|---|
| **[V1] direct** | I fetched the actual files/licence text and read them. Highest confidence. |
| **[V2] search** | Licence and contents confirmed from indexed search results for the official asset page, but I could not open the page myself. Re-confirm on the page before download. |
| **[V3] lead** | Plausible match found, licence **not** confirmed. Not approved for use — listed so the next pass knows where to look. Treated as a gap in `assets-gaps.md`. |

No [V3] row should be downloaded until someone opens the page and reads the licence.

---

## Manifest

| Category | Asset | Source URL | Licence | Format | Notes |
|---|---|---|---|---|---|
| Environment / tiles | `grass.glb` — flat grass ground tile | https://github.com/KenneyNL/Starter-Kit-City-Builder/tree/main/models | CC0 1.0 (assets); repo code MIT | **GLB** (ready, no conversion) | **[V1] direct.** README states verbatim: *"Assets included in this package (2D sprites, 3D models and sound effects) are CC0 licensed"*. 4,604 bytes — trivially cheap. This is the single best MVP starting point: it is Kenney City Kit geometry already exported to GLB. |
| Environment / tiles | `road-straight.glb`, `road-corner.glb` | https://github.com/KenneyNL/Starter-Kit-City-Builder/tree/main/models | CC0 1.0 (assets) | **GLB** | **[V1] direct.** 6,148 B and 11,096 B. Exactly the straight + corner the brief asks for. Bonus in the same folder: `road-intersection.glb` (13,140 B), `road-split.glb` (9,400 B), `road-straight-lightposts.glb` (18,216 B). |
| Environment / tiles | `pavement.glb` (+ `pavement-fountain.glb`) | https://github.com/KenneyNL/Starter-Kit-City-Builder/tree/main/models | CC0 1.0 (assets) | **GLB** | **[V1] direct.** 3,620 B / 14,076 B. Not requested, but a free second ground variant if grass alone reads flat. |
| Environment / tiles | Kenney — City Kit (Roads), 90 assets | https://kenney.nl/assets/city-kit-roads | CC0 1.0 | FBX + glTF | **[V2] search.** The full road set if the 5 GLBs above prove too thin. Kenney's own licence text (read verbatim from a mirrored `license.txt`, see Effects rows): *"You may use these graphics in personal and commercial projects. Credit (Kenney or www.kenney.nl) would be nice but is not mandatory."* |
| Environment / tiles | Water tile | — | — | — | **No match.** See `assets-gaps.md`. Kenney Nature Kit has waterfall/cliff pieces, not a flat square water tile; Hexagon Kit's water tiles are hex, wrong grid. Optional for MVP anyway. |
| Residential | `building-small-a/b/c/d.glb` — 4 house variants | https://github.com/KenneyNL/Starter-Kit-City-Builder/tree/main/models | CC0 1.0 (assets) | **GLB** | **[V1] direct.** 39,660 / 49,764 / 70,088 / 39,348 bytes. Four distinct variants covers the "2–3" ask with room to spare, and they are already silhouette-matched to `grass.glb` and the road tiles. Same folder also has `building-garage.glb` (19,204 B). |
| Residential | Kenney — City Kit (Suburban), 40 objects | https://kenney.nl/assets/city-kit-suburban (mirror: https://opengameart.org/content/city-kit-suburban) | CC0 1.0 | separate FBX, OBJ **and glTF** | **[V2] search.** The upstream pack the starter-kit buildings come from — go here if you want more residential variety later. Explicitly stated compatible with City Kit (Roads). |
| Residential | Quaternius — Downtown City MegaKit, 300+ modular pieces | https://quaternius.com/packs/downtowncitymegakit.html | CC0 — *"Free to use in personal, educational and commercial projects (CC0 License)"* | FBX, OBJ, **glTF** | **[V2] search.** **Caveat:** only *60–70% of the pack is free*; the remainder is behind Patreon. Use the free subset only, and check per-file before assuming. Denser/taller NYC-style blocks — likely too tall for a readable city-builder zoom, better as a post-MVP commercial zone. |
| Industrial | Kenney — City Kit (Industrial), 25 assets | https://kenney.nl/assets/city-kit-industrial | CC0 1.0 | glTF (per City Kit series) | **[V2] search.** Deliberate sibling of the Suburban/Roads kits, so it will grid-match the residential tiles — the single most important reason to prefer it over a prettier one-off. Released 2025; I could not read the per-model list (page blocked), so the exact silhouettes are unconfirmed. |
| Industrial | Kenney — Factory Kit, 140+ objects | https://kenney.nl/assets/factory-kit (mirror: https://opengameart.org/content/factory-kit) | CC0 1.0 | low-poly, Kenney standard multi-format | **[V2] search.** Described as *"factory items perfect for automation or puzzle games… 140+ objects"*. The parts bin: tanks, pipes, machinery. This is what you compose the power plants out of (see gaps). |
| Industrial | Kenney — Conveyor Kit | https://kenney-assets.itch.io/conveyor-kit | CC0 1.0 | Kenney standard multi-format | **[V2] search.** Supplementary industrial props. Lower priority than Factory Kit. |
| Industrial | OpenGameArt — "Low-Poly Warehouse" / "Warehouse building, low poly" | https://opengameart.org/content/low-poly-warehouse • https://opengameart.org/content/warehouse-building-low-poly | Listed as CC0 in search index — **not confirmed on page** | Blender + **glb** + texture skins (second one) | **[V3] lead.** OGA licences are per-upload, and I could not open either page. Only use if the page states CC0. The second one is Half-Life-inspired and ships a `.glb` + 3 skins, which is a good shape for an industrial variant. |
| Power — coal | — | — | — | — | **No usable CC0/CC-BY match found.** See `assets-gaps.md` for the compose-from-parts recipe. Honest gap, not a stretched row. |
| Power — gas | — | — | — | — | **No usable CC0/CC-BY match found.** See `assets-gaps.md`. |
| Power — solar | OpenGameArt — "Solar Panel" | https://opengameart.org/content/solar-panel | **Not confirmed** — page blocked, licence not visible in the search index | **glTF** + `.blend` + Material Maker source | **[V3] lead — but the best-shaped one found.** Described as a single low-poly solar panel supplied as glTF, which is exactly the *repeatable panel unit* the brief wants rather than one fixed array. Confirm licence on page; if CC0, this closes the solar row on its own. |
| Power — storage/battery | — | — | — | — | **No usable CC0/CC-BY match found.** See `assets-gaps.md`. |
| Effects — smog | Kenney — Smoke Particles (70 assets) | https://kenney.nl/assets/smoke-particles (mirror I read: https://github.com/ETdoFresh/kenney.nl/tree/master/smokeparticleassets) | CC0 1.0 — licence text read verbatim | PNG sprites (alpha) | **[V1] direct.** Read `license.txt` in full: *"Smoke particle pack by Kenney Vleugels (www.kenney.nl) — License (CC0) — You may use these graphics in personal and commercial projects. Credit (Kenney or www.kenney.nl) would be nice but is not mandatory."* Contains `PNG/Black smoke/` = **25 frames**, `blackSmoke00.png`–`blackSmoke24.png`, plus `White puff`, `Explosion`, `Flash`, `Fart`. Black smoke is the smog layer; white puff is the "reported" clean-steam read if you ever want the two visually opposed. |
| Effects — smog | Kenney — Particle Pack (80+ sprites) | https://kenney.nl/assets/particle-pack | CC0 1.0 | PNG sprites, light cookies, + Unity sample package | **[V2] search.** Broader set (fire, smoke, magic, sparks). Take it only if Smoke Particles proves too narrow. |
| Effects — smog | Haze/volume *layer* over the whole city | — | — | — | **Expect to build in code.** The per-tile chimney plume is covered by the sprites above, but the city-wide "truth layer" — density driven by the real-vs-reported gap — is a shader/fog job in Three.js, not an asset. Flagging per the brief. |
| Effects — protester | Kenney — Blocky Characters (20 assets) | https://kenney.nl/assets/blocky-characters (mirror: https://opengameart.org/content/blocky-characters) | CC0 1.0 | separate FBX, OBJ **and glTF**, + 18 PNG skins | **[V2] search**, folder structure **[V1] direct** (`Models/`, `Skins/`, `Faces/`, `License.txt`). 18 skins and 27 animations off one rig — one model, a crowd of visually distinct protesters by swapping the skin texture. `kenney_blocky-characters_2.0.zip` is 2.1 MB. Best fit in the list for the unrest visual. |
| UI icons | game-icons.net (all four categories) | https://game-icons.net — canonical repo: https://github.com/game-icons/icons | **CC-BY — needs attribution + commercial-use confirmed** | SVG (PNG via included `rasterize-svgs.sh`) | **[V1] direct** on the repo (licence stated as CC-BY there; icons organised per contributing artist). CC BY permits commercial use with credit. Covers all four HUD needs — coins/banknote (Cash), lightning bolt (Power), crowd/people (Population), thumbs-up (Approval) — in one consistent hand-drawn style. **Attribution obligation: yes, per-artist credit, and game-icons.net states CC BY 3.0 on-site — verify the exact version and the per-artist list before shipping, since I could not open the site itself.** |
| UI icons | Lucide | https://github.com/lucide-icons/lucide | **ISC** — *"Lucide is totally free for commercial use and personal use, this software is licensed under the ISC License."* | SVG (1600+) | **[V1] direct.** Not CC0, but ISC is *more* permissive in practice than CC-BY: commercial use, no visible attribution, only a licence-notice retention. Covers all four (`coins`/`banknote`, `zap`, `users`, `thumbs-up`) in one flat stroke style. **Recommended over game-icons.net if you want zero attribution burden on a monetised build**; game-icons.net wins on character. |
| UI icons | Kenney — Game Icons + Game Icons Expansion | https://kenney.nl/assets/game-icons • https://kenney.nl/assets/game-icons-expansion | CC0 1.0 | PNG (Black/White, 1x + 2x) + combined SVG + `.ai` | **[V1] direct — partial match, do not rely on alone.** I enumerated both icon sets. Base pack has `power.png`, `star.png`, `trophy.png`, `medal1/2.png`, `gear.png`; Expansion adds `coin.png`, `cpu.png`, `flag.png`, `figurine.png`. So **Cash ✔ (coin), Power ✔ (power), Population ✘, Approval ✘** — the pack is gamepad/UI-oriented and has no crowd or thumbs-up icon. Use as CC0 filler for two of four; the set cannot deliver a consistent four. |

---

## Recommendation in one line

Take `KenneyNL/Starter-Kit-City-Builder` wholesale for ground + roads + residential (it is CC0, already
GLB, mobile-cheap, and internally style-consistent), add Kenney City Kit (Industrial) + Factory Kit for
the industrial zone, Kenney Smoke Particles for the smog, Kenney Blocky Characters for protesters, and
Lucide or game-icons.net for the HUD. The power plants are the one category that does not fall out of
this — see the gaps file.
