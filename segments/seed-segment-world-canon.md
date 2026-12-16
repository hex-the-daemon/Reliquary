---
Name: seed-segment-world-canon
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

# seed-segment-world-canon

Reseeds the `world-canon` segment and its 9 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `94e6b481-1eda-49c4-9173-c15272764275`.

```portal
▲ segment new world-canon world-canon
▲ segment gap add world-canon wc-001 implementation 40 Make sapphire=world the single source of truth: reconcile the three world lists (cube-ring containers cosmostack/decks/dice, cosmostack zone-faces, and the 8 world Things) into canonical world Things.
▲ segment gap add world-canon wc-002 implementation 50 Fold the /api/worlds/<world>/state scene data (zone layout and positions, the deck-portal faces with ruby.decks) into the world Things so nothing is lost when the cube path retires.
▲ segment gap add world-canon wc-003 implementation 15 Migrate the web /api/worlds/<world>/chips call to /api/things with a citrine.world filter (chips are already Things); the last web dependency on the bespoke endpoint.
▲ segment gap add world-canon wc-004 implementation 30 Retire the cube-ring world population and the bespoke /api/worlds handlers once readers are off it. Unreal vessel ignored — slated for a from-scratch rewrite against /api/things.
▲ segment gap add world-canon wc-005 implementation 4 Dedupe the empty cosmostack world-cube 589a2c25 (0 faces); keep dd9066f8 which holds the 8 zone faces.
▲ segment gap add world-canon wc-006 documentation 1 Document the world model: worlds are Things sapphire=world served via /api/things universal API; /api/worlds and the cube-ring are retired legacy.
▲ segment gap add world-canon wc-007 implementation 20 /api/worlds (and the canonical reader) must resolve boot/branch pairs: cosmostack appears twice because dd9066f8 (boot) and its live_branch 589a2c25 both match ring+sapphire. Show only the live candidate. NOT a deletion.
▲ segment gap add world-canon wc-008 implementation 25 Repoint/retire the remaining sapphire=cube world-layer readers — gaze.rs:696 (world composition CID) and cmd_stem_worlds (△ worlds) — and fold stb (dice ring d1ce0031) into the sapphire=world model. Moved from cube-deck cdu-005/cdu-007.
▲ segment gap add world-canon world-geometry-things specification 60 "Decouple 3D world geometry constants from code into world-config Things. physics.rs: PUCK_RADIUS 1.0, DIE_SCALE 0.045, SLAB_SURFACE_Y 0.2*R, HOLE_RADIUS 0.12*R, seated_base_y 0.3*R, bob amplitude; db/world.rs: height_scale 0.25, base height 0.1. Today changing a world's physical layout (puck size, slab floor, hole zone, die scale) needs a recompile. Move to per-world geometry gems (sapphire=world topaz.* numerics) so worlds can differ without rebuild. Pairs with the colors-out work (world node colors already in things.* swatches Day 384)."
```
