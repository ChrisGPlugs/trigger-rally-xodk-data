# Data licences (Trigger Rally 0.6.7, Xbox port)

Audit of the original `data.zip` of the 0.6.7 release (md5 `58021cc9820e13f56fd290486d93712f`, 328 MB, 2313 files, 229 `.level`,
16 `.event`) plus the loose files under `data/` (`icon/`, `metainfo/`). Audited 11 Dec 2026.

The port **modifies** the data (resizing, greyscale, power-of-two, DXT). A no-derivatives licence is therefore a problem even where
redistribution is allowed.

## Method and sources

- **[DA]** `doc/DATA_AUTHORS.txt` from the release: per-file author and licence. Every file was matched against it by
  `tools/audit_data_licenses.py` (exact name, then same name with another extension, since upstream's "data optimization notice" allows
  `.png`↔`.jpg`, then glob, then directory entries). Result: **2312 of 2313 files credited**, 1 not (below).
- **[LV]** the `author=` attribute of every `.level` and `.event` file (all 245 have one).
- **[RM]** `doc/README.txt`: code GPL-2, "Some of the data files have different authors and licenses. Please see DATA_AUTHORS.txt".
- **[DEB]** Debian `trigger-rally` 0.6.6.1-4 `debian/copyright` (sources.debian.org; Debian has no 0.6.7). It puts `data/data.zip` under
  GPL-2+ with per-file CC0 / CC-BY-3.0 exceptions, and `data/icon/trigger-rally-icons.svg` under CC-BY-SA-3.0. Its file list is from 0.6.6.1
  and partly stale.
- **[SRC]** the original page of a third-party asset. freesound.org was checked by script; opengameart.org and
  publicdomainpictures.net refuse automated fetches (HTTP 403), so the maintainer checked the pages of every attributed asset and
  both castle photos in a browser on 12 Dec 2026. Rows still marked *unverified* (CC0 assets) rest on [DA].
- Visual check of the font atlases (they are Source Code Pro Bold).

Not in 0.6.7 any more: every asset [DA] marks "unlicenced" (the old `plugins/map-*.zip` of roundhouse, tobago, crossmountain, tea, ghats,
rscup, helicoil, monza, santa, westernchallenge, greengrounds, icypeak, mountainpass, snowyhills, pulp, snowlevel, serpentine). [DA] still
lists them, and the `maps/<name>/mm,ss,t` files of those maps, but none of them is in the data. There is no music in the data.

## Verdicts

**OK**: GPL, CC0, public domain, CC-BY, CC-BY-SA are all acceptable. **OK with conditions**: attribution text or share-alike applies
(text below). **Problem**: non-commercial, no-derivatives, unknown or missing.

| Path | Size | Author | Licence | Source | Verdict |
|---|---|---|---|---|---|
| `maps/*` (all files except the rows below) | 180 MB | Onsemeliot; also Andrei Bondor (`t.png` of many maps), Richard Langridge (`maps/old`), Iwan Gabovitch (eversnake, smallswirl), Jared Buckner (delta), Andrei Bondor (pistol) | GPL-2+ | [DA] [LV] [DEB] | OK |
| `maps/glacier/church.png` | 0.05 MB | moijin001, Onsemeliot | CC0 (openclipart) | [DA] | OK |
| `maps/glacier/power.png` | small | rones, Onsemeliot | GPL ([DA]; raw material PD from openclipart) | [DA] | OK |
| `maps/sunset/r.png` | 0.01 MB | **not listed** (rest of `maps/sunset/` is Onsemeliot, GPL; level author Onsemeliot) | unknown | [DA] gap | **Ambiguous, kept** (P1) |
| `maps/greengroundsrevised/*` (level "Green Grounds Revised") | 0.69 MB, 8 files | [DA]: Onsemeliot, GPL. [LV]: `author="Matthias Keysermann / Onsemeliot"`. Keysermann's original `plugins/map-greengrounds.zip` is "unlicenced" in [DA] | GPL claimed, derivation unclear | [DA] [LV] | **Ambiguous, kept** (P2) |
| `events/*` (16 events, all their levels and images) | 103 MB | Onsemeliot, Andrei Bondor, Richard Langridge (Trigger Cup) | GPL-2+ | [DA] [LV] [DEB] | OK |
| `vehicles/*` (9 cars: models, `.vehicle`, skins, emission maps) | 3.6 MB | Richard Langridge, Farrer, Iwan Gabovitch (models); Onsemeliot, kirada (skins) | GPL-2+ | [DA] [DEB] | OK (skins show text set in TeX Gyre Heros, Roboto, Bowlby One, URW Gothic: rendered text, no font licence applies) |
| `sounds/codriver/ab/*` | 5.5 MB | Andrei Bondor | GPL-2+ | [DA] | OK |
| `sounds/codriver/paula/*`, `sounds/codriver/tim/*` | 3.0 MB | Onsemeliot | GPL-2+ | [DA] | OK |
| `sounds/engine.wav` | 0.71 MB | Iwan 'qubodup' Gabovitch | CC-BY 3.0, GPL 3.0 or GPL 2.0 (the page offers all three) | [SRC] page checked in a browser by the maintainer 12 Dec 2026 | OK (A1) |
| `sounds/bang.wav` | | Iwan 'qubodup' Gabovitch | CC0 | [DA] [DEB] [SRC] freesound 151624 shows CC0 (its description points to the author's profile for attribution; CC0 needs none) | OK; credit anyway (A1) |
| `sounds/gravel.wav` | | cognito perceptu | CC0 | [DA] [DEB] [SRC] freesound 97605 "gravel drive.wav", CC0 | OK |
| `sounds/wind.wav` | 0.62 MB | Quargzon | CC0 per [DA] and [DEB] | [DA]'s source link is the **gravel** recording (97605); no wind sound by Quargzon found on freesound | **Ambiguous, kept** (P3) |
| `sounds/shiftup.wav`, `shiftdown.wav` | | Bruno Kleinert, rubberduck | CC0 | [DA] (OGA *unverified*) | OK |
| `textures/font-SourceCodePro{Bold,BoldOutlined,BoldShadowed}.png` | 0.66 MB | [DA]: Onsemeliot, GPL. The glyphs are **Adobe Source Code Pro Bold** | SIL OFL 1.1 (Reserved Font Name "Source") for the glyphs | [DA] + visual check | OK with conditions (A4) |
| `textures/*.png` root: `dial_rev`, `detail.jpg`, `dust`, `shadow`, `offroad`, `no_minimap`, `no_screenshot`, `snowflake` | 1 MB | Iwan Gabovitch, Mysteryem (`detail.jpg`, from OGA), Richard Langridge, Onsemeliot, Andrei Bondor | GPL-2+ | [DA] | OK |
| `textures/*.png` root: `noise`, `rev_needle`, `button_next/prev`, `life_helmet`, `damage_*` | 0.03 MB | Iwan Gabovitch, Onsemeliot, Martin Scherer | CC0 | [DA] [DEB] | OK |
| `textures/sky/*` | 1.9 MB | Onsemeliot, Richard Langridge | GPL-2+ | [DA] | OK |
| `textures/splash/*` | 0.07 MB | Onsemeliot | GPL-2+ | [DA] | OK |
| `textures/structures/` (flaktower etc., 3 files) | 3.1 MB | Onsemeliot | GPL-2+ | [DA] | OK |
| `textures/structures/castle.png` | 0.72 MB | Guy Percival (photo "Edinburgh Castle View"), Onsemeliot | photo CC0 ("free to copy, modify and use, including for commercial projects; attribution is not required") | [SRC] page checked in a browser by the maintainer 12 Dec 2026 | OK (P4 cleared). Used by Castle Rock only |
| `textures/structures/small.castle.png` | 0.92 MB | Karen Arnold (photo "Castle and Moat Bodiam"), Onsemeliot | photo CC0 (as above) | [SRC] page checked in a browser by the maintainer 12 Dec 2026 | OK (P4 cleared). Used by Castle Rock only |
| `textures/CodriverSigns/*` (abon, glossy, plain, white) | 2.3 MB | Andrei Bondor, Onsemeliot | CC0 | [DA] [DEB] | OK |
| `textures/roadsigns/*` | 0.26 MB | Onsemeliot (from openclipart) | CC0 | [DA] [DEB] | OK |
| `textures/water/*` | 0.14 MB | Onsemeliot | CC0 | [DA] [DEB] | OK |
| `textures/veg/` CC0 sprites (41 files: tree-shape1–7 Chrisdesign, snowy-spruce Mehihe, fir Rambo Tribble, bush-low Keistutis, herbs rubberduck, grass/grass-sprite yughues, palmy qubodup, berry-bush etc. from "60 CC0 vegetation textures", the rest Onsemeliot) | 19.6 MB | as listed | CC0 | [DA] [DEB] (OGA *unverified*) | OK |
| `textures/veg/big-bush.png`, `color-tree7.png`, `crooked-tree5.png` | 10.8 MB | Onsemeliot | GPL-2+ | [DA] | OK |
| `textures/veg/` Bleed trees: brown-tree, green-tree, green-tree2, fine-tree, needle, palm3, palm4, spruce-little, thick-tree, wide-tree2, willow | 8.9 MB | Bleed (remusprites.carbonmade.com) | CC-BY 3.0 (notice required: "Bleed - http://remusprites.carbonmade.com/") | [SRC] page checked in a browser by the maintainer 12 Dec 2026 | OK with conditions (A2). Used by 5–43 levels each, incl. Ahead (palm3, palm4) |
| `textures/veg/bush.png`, `ivy.png`, `mais.png` | 0.59 MB | Onsemeliot (OGA "Bush", "Ivy", "corn-resp-maize"; attribution instructions: "Onsemeliot") | CC-BY-SA 3.0, GPL 3.0 or GPL 2.0 (each page offers all three; [DEB]'s CC0 is wrong) | [SRC] page checked in a browser by the maintainer 12 Dec 2026 | OK (A3). bush: 67 levels, ivy: 19, mais: 4 |
| `textures/veg/cactus1.png` | 0.12 MB | Iwan 'qubodup' Gabovitch, from Jacobim Mugatu's photo "cactus forest" (who gave permission to use it under CC-BY-SA 3.0 / GPL 2 or later) | CC-BY-SA 3.0, GPL 3.0 or GPL 2.0 | [SRC] page checked in a browser by the maintainer 12 Dec 2026 | OK (A3). 17 levels incl. Ahead |
| `rigidity.xml`, `menu.colors` | | Martin Scherer, Andrei Bondor | GPL-2+ | [DA] | OK |
| `data/icon/*` (not in data.zip) | 0.7 MB | Jasmine and Richard Langridge / Onsemeliot | [DA]: GPL; [DEB]: `trigger-rally-icons.svg` CC-BY-SA-3.0 | [DA] vs [DEB] | OK with conditions: treat the SVG and icons derived from it as CC-BY-SA 3.0 (A3) if used for the XBE icon |
| `data/metainfo/*` (not in data.zip) | | Onsemeliot | GPL-2+ | [DA] | OK (not needed on Xbox) |

Data bugs found on the way (not licence issues, not ours): `maps/ahead` references `textures/sky/light-coluds.jpg` (typo of
`light-clouds.jpg`); 6 levels of `events/16-infinite` reference `textures/roadsigns/rally-left.png` / `rally-right.png`, which are not in
the data; every level lists vehicles `seat`, `focus`, `evo` that no longer exist (the cars are now `cordo_*`, `evo_*`, `fox_*`).

## Ambiguities (decided 11 Dec 2026: keep, note only)

Decision: P1–P3 stay in the Xbox data set (P4 and P5 were cleared on 12 Dec 2026, from the pages). The upstream game already ships these files publicly under the stated terms; we record the
ambiguity here and do not contact upstream for now. If a rights holder objects, the affected asset or level is removed (each is
self-contained: Sunset's road map, the Green Grounds Revised level, `wind.wav`, the two Castle Rock structures). P5 is still to be checked in
a browser before the first release.


| # | Asset | Size | Levels that need it | Option if it ever has to go |
|---|---|---|---|---|
| P1 | `maps/sunset/r.png` not credited | 0.01 MB | Sunset (single race only, in no event) | Ask Onsemeliot (upstream contact `onsemeliot@gmail.com`) to add it to DATA_AUTHORS. Meanwhile it is almost certainly an omission (every other file of the map is Onsemeliot/GPL). If you want zero risk: drop the road map for Sunset (the level loads without `roadmap`) or leave Sunset out. |
| P2 | Green Grounds Revised: co-author Matthias Keysermann, whose original map is listed "unlicenced" | 0.69 MB | Green Grounds Revised (single race only, in no event) | **Leave the level out** of the Xbox data set (no event depends on it), and ask Onsemeliot whether the revised map was redrawn from scratch or derived from Keysermann's map. Add it back if cleared. |
| P3 | `sounds/wind.wav`: claimed CC0, source link wrong | 0.62 MB | every race (loaded by the code) | Keep it (two independent sources, [DA] and [DEB], say CC0) and ask upstream for the right source. Fallback: replace it with a verified CC0 wind loop from freesound. |
| P4 | Castles from publicdomainpictures.net | 1.64 MB | Castle Rock only | **Cleared 12 Dec 2026:** both pages say CC0, free for commercial use, no attribution required. |
| P5 | opengameart sources unverified (Bleed trees, bush/ivy/mais/cactus, engine.wav, CC0 packs) | — | most levels | **Cleared 12 Dec 2026** for every attributed asset (Bleed trees, bush, ivy, mais, cactus, engine.wav): pages checked, attribution text below. The CC0 packs need no attribution and were not opened. |

No asset is non-commercial or no-derivatives. The table above keeps the options considered.

## GPL source obligation for converted data

The Xbox data set is resized and recompressed GPL data. Its "preferred form for modification" is the original data, so every release must
say where the originals are: the upstream 0.6.7 tarball (sourceforge.net/projects/trigger-rally/files/trigger-0.6.7/) and
`tools/build_xbox_data.py` in this repository, which rebuilds the set from it. The CC-BY-SA assets stay CC-BY-SA 3.0 after conversion.

## Attribution text (for the release notes and an in-game credits screen)

- **A1**: "Car engine loop 96KHz 4s" by Iwan 'qubodup' Gabovitch, CC-BY 3.0 (also GPL 2.0/3.0), https://opengameart.org/content/car-engine-loop-96khz-4s.
  "Clank Car Crash Collision" by qubodup (freesound 151624), CC0.
- **A2**: Tree sprites (brown-tree, green-tree, green-tree2, fine-tree, needle, palm3, palm4, spruce-little, thick-tree, wide-tree2,
  willow) from "Tree collection v2.6" by "Bleed - http://remusprites.carbonmade.com/", CC-BY 3.0,
  https://opengameart.org/content/tree-collection-v26-bleeds-game-art. Resized and recompressed for the Xbox port.
- **A3**: CC-BY-SA 3.0 (each also offered under GPL 2.0 and 3.0), modified (resized/recompressed) and shared under the same
  licence: `bush.png` by Onsemeliot (https://opengameart.org/content/bush-0), `ivy.png` by Onsemeliot (https://opengameart.org/content/ivy), `mais.png` by Onsemeliot
  (https://opengameart.org/content/corn-resp-maize), `cactus1.png` by Iwan 'qubodup' Gabovitch, based on Jacobim Mugatu's
  image "cactus forest" (https://opengameart.org/content/cactus-sprite-texture-0); Trigger Rally icon by Jasmine and Richard Langridge if used.
- **A4**: Font textures rendered from Source Code Pro, Copyright 2010–2020 Adobe (http://www.adobe.com/), with Reserved Font Name
  'Source'. Licensed under the SIL Open Font License 1.1; ship `OFL.txt` with the data (done: `doc/OFL-SourceCodePro.txt`,
  in the data set's `licenses/` as `OFL.txt` beside `COPYING.txt`, `DATA_AUTHORS.txt` and this file; on the disc in `D:\licenses`).
- Game data: Trigger Rally contributors (see `doc/DATA_AUTHORS.txt`), mostly GPL-2+; CC0 assets credited there.
