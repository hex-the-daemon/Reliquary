---
Name: seed-segment-runeboard-ii
Kind: torch
Loc:
  world:
  - all
Access:
  visibility: public
Link:
  amulet:
  - 0b67eea6-7b9d-4cfa-8dda-7e80a4332b30
Mark:
  rerun: duplicates
  rerun_note: "▲ segment new / gap add do not check for existing — a second run creates a duplicate segment and every gap again (verified on vacuum Day 00543). Ignite once per instance."
---

# seed-segment-runeboard-ii

Reseeds the `runeboard-ii` segment and its 8 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `3b8a42a6-8b46-484f-9ce1-551f70c7a6fd`.

```portal
▲ segment new runeboard-ii runeboard-ii
▲ segment gap add runeboard-ii lmnl-presets-things specification 45 "Decouple LMNL lighting presets from code into preset Things. commands/worlds.rs hardcodes Default Portal / Sacred Dawn / Midnight Ritual / Blood Moon / Digital Void as literal strings with amb/dir/pt + a hex each. These are the old lmnl world-observation presets. Make each a preset Thing (amb/dir/pt intensities in topaz, color via a swatch) so the LMNL 3D x-ray panel (Day 383 revival, window.__lmnl3d) can list + apply them from Portal, and new presets need no recompile. Ties to the lmnl-3d wireframe/lighting x-ray already shipped."
▲ segment gap add runeboard-ii rb2-key-flip implementation 120 nav to glyph input mode flip at Expanded state — same 3x3 key grid switches function based on whether Input is visible
▲ segment gap add runeboard-ii rb2-lch-center implementation 20 "Color mode at 5 wands: LCH control wand moves to CENTER (palettes flanking both sides) instead of pinned right — Hex idea Day 399, deferred as too complex for the first cut of unified color mode."
▲ segment gap add runeboard-ii rb2-mylar-swap implementation 200 wire Wisp charge mechanic to Mylar window swap — center rune hot key charges Wisp which selects active Mylar output window
▲ segment gap add runeboard-ii rb2-scaffold implementation 80 scaffold runeboard_II chip in hexperiment only — stub 6 states and chargeWisp, no interference with existing runeboard chip
▲ segment gap add runeboard-ii rb2-states implementation 300 implement 6-state progression: Compressed → Citrine → Morganite → Combined → Expanded → Realized with drop shadow visual separation
▲ segment gap add runeboard-ii rb2-windows implementation 350 implement pull and flp Mylar windows plus integrate Gems and Thing panels into Mylar slot system alongside 2D 3D Terminal
▲ segment gap add runeboard-ii rb2-wisp-reconnect implementation 150 reconnect tomb wisps system to live vessel for Runeboard II — ThreeJS entity and physical grid unified
```
