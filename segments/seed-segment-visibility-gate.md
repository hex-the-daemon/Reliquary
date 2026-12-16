---
Name: seed-segment-visibility-gate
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

# seed-segment-visibility-gate

Reseeds the `visibility-gate` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `b5625468-dd7b-40e1-8025-271dec74468d`.

```portal
▲ segment new visibility-gate visibility-gate
▲ segment gap add visibility-gate vg-001 implementation 20 Rust can_see() function — fn can_see(gem_values: &Value, viewer_being_id: Option<Uuid>, viewer_crown: Option<Uuid>) -> bool. Replaces SQL function as source of truth. Check amethyst.visibility, obsidian.amulet, obsidian.crown, being ownership.
▲ segment gap add visibility-gate vg-002 implementation 20 API response filter layer — all /api/* handlers pass results through Rust can_see() before returning JSON. Dice state, world state, ring tree, grimoire, subu, FID gaps.
▲ segment gap add visibility-gate vg-003 implementation 20 Wrap ring tree query in can_see() — ring parents only show if viewer can see at least one child
▲ segment gap add visibility-gate vg-004 implementation 20 Set amethyst.visibility on all decks — public: Temporal, Playing Cards, Tarot, Gnosis. Private: Hex, Souls
▲ segment gap add visibility-gate vg-005 implementation 20 World events SSE respect visibility — ThingMutated only emits for things the subscriber can see
▲ segment gap add visibility-gate vg-006 implementation 20 Communal dice_event validates visibility — only broadcast dice rolls for publicly visible dice
```
