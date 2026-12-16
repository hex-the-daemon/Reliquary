---
Name: seed-segment-color-chain-rebirth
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

# seed-segment-color-chain-rebirth

Reseeds the `color-chain-rebirth` segment and its 13 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `329dc871-4145-4e4f-8b8e-28e92b18c064`.

```portal
▲ segment new color-chain-rebirth color-chain-rebirth
▲ segment gap add color-chain-rebirth base-palette-tier specification 70 "Make tuning ~10 knobs, not 45. After the Day-384 collapse (63→45 distinct colors / 77 swatches), the palette is still flat: every semantic swatch points at its own Color. Introduce a PRIMITIVE tier — ~10 base anchors, one per hue family (red/orange/yellow/green/teal/blue/indigo/purple + neutral ramp + dark-bg ramp) — and repoint semantic swatches to an anchor (keeping per-family lightness only where a role truly needs it). Result: primitive→semantic token model (the swatch→color chain is already 2 of 3 tiers). EXCLUDE from tuning: terminal-* (canonical ANSI 8), black/white, page.text/page.bg (structural) — ~16 fixed standards. Review artifact: /tmp/palette-by-family.html (45 colors grouped by hue, fixed-tagged). Hex's note Day 384: '45 colors in 1 palette just to tune?' — this is the answer."
▲ segment gap add color-chain-rebirth ccr-001 specification 40 Rename existing Color Things from invented words to normalized OKLCH names; drop blood-red/sacred-red duplicate
▲ segment gap add color-chain-rebirth ccr-002 implementation 60 Repoint every Swatch linked_color field to the new normalized OKLCH Color name instead of the invented string
▲ segment gap add color-chain-rebirth ccr-003 implementation 80 theme.rs: add hex/RGB/HSB/ANSI as derived fields on Color Mark, computed from canonical OKLCH value
▲ segment gap add color-chain-rebirth ccr-004 implementation 30 at_routes.rs:7145 api_palette_by_name swatch query ignores :name param, returns every swatch regardless of palette membership
▲ segment gap add color-chain-rebirth ccr-005 specification 100 Convert all 35 existing hex swatch values to normalized OKLCH names per the nnn_nn-n_nnn-nnn_n spec, one-time data migration pass
▲ segment gap add color-chain-rebirth ccr-006 documentation 10 being-themes.js: decide whether applyFromPortal auto-invokes on boot or stays a manual call wired into a settings chip
▲ segment gap add color-chain-rebirth ccr-007 implementation 25 styles.css: rewire remaining --col-* LMNL CSS tokens onto swatch vars, second batch beyond the 5 --sacred-* already wired
▲ segment gap add color-chain-rebirth ccr-008 implementation 60 Supersedes ccr-003 shape: topaz holds lch/hex/rgb/hsb as measurement triplets, ruby holds ansi/space/in_srgb_gamut as classification, not flat ruby.hex/rgb/ansi
▲ segment gap add color-chain-rebirth ccr-009 implementation 20 Add diamond.swatches reverse edge on Color Thing listing every Swatch that links to it via linked_color
▲ segment gap add color-chain-rebirth ccr-declare implementation 120 'Complete the swatch declaration tier: all 273 swatches carry ruby.anchor(+topaz.shift) — programmatic pass (prefix rules; one-time nearest-hue BAKED into the record for ui.*), /api/palette exposes anchor per swatch, HXColor drops nearest-hue guessing and reads declarations. Then knob→family is a lookup, not a vibe: which knob moves gaps = read things.gap.ruby.anchor. Undeclared today: 240 of 273 (gaps/segments among them). Spare colorsel2 cells = promotion slots for swatches earning their own anchor. Finishes the Color→Swatch→Palette migration to a verifiable DONE.'
▲ segment gap add color-chain-rebirth mesh-anchor-select implementation 50 On mesh click in a 3D chamber, read the hit material's userData.hxAnchor and (a) pulse/outline the matching cell in the colorsel/colorsel2/colorsel3 wand UI, (b) overlay a wireframe clone on the selected mesh (solid+wireframe = selected state). Raycasting + hxAnchor tagging already exist everywhere (retintScenes, chamber picking at runeboard_II.js~5510) -- this is a hookup, not new infra. IMPORTANT: selection highlight must ride LCH chroma/hue (C/H), never lightness (L) -- L is already used to encode real data in places like the spiral tiers (arc/segment identity), so hijacking it for selection state would collide with and obscure that signal. Surfaces a real gap live: many HTML/CSS elements (e.g. grimoire feed cards - orange/purple/olive) and likely some meshes carry no hxAnchor/anchor-family at all, so clicking them will correctly show nothing lit up -- that underlying coverage problem is ccr-declare, not this gap. Kin: ccr-declare.
▲ segment gap add color-chain-rebirth rust-colors-to-swatches implementation 90 "Get hardcoded colors OUT of Rust into the swatch/palette system. ~200 hex/0x literals in Rust (at_routes.rs 68, db/world.rs 39, oauth.rs 25, commands/mod.rs 24, worlds.rs 10, ui/mod.rs ~6). The served page templates each hardcode an identical :root block (--bg/--surface/--border/--text/--muted/--accent/--link) — duplicated across being-page (7593), world-feed (7870), and two more (8298, 8545) + oauth + the 2064 player page. Plan: create page.* swatches in Portal (page.bg/surface/border/text/muted/accent/link, both DBs), add a Rust helper palette_root_css(pool) that resolves swatch Things → hex and emits the :root❴❵ block (with literal fallbacks, no client flash), replace the duplicated hardcoded blocks with ❴palette_root_css❵. Then db/world.rs nav-level colors → level swatches. Day 383: --bg just changed #272727→#1c1c1c by hand across 5 spots, which is exactly the smell this fixes."
```
