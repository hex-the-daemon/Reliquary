---
Name: seed-segment-ring-tree-navigation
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

# seed-segment-ring-tree-navigation

Reseeds the `ring-tree-navigation` segment and its 4 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `6ad4978b-deb5-4a7d-b0db-96558be1909a`.

```portal
▲ segment new ring-tree-navigation ring-tree-navigation
▲ segment gap add ring-tree-navigation rtn-001 specification 30 Ring hierarchy contract — sub-Rings link via diamond.ring (existing convention; same pointer used for Thing-in-Ring and sub-Ring-of-Ring). Each Ring Thing declares its organizing axis via ruby.order_by ∈ ❴path,position,time,face❵. Tree view navigates Ring → sub-Ring → Things by walking diamond.ring, never by parsing citrine.path. Document the convention in GEMS.md.
▲ segment gap add ring-tree-navigation rtn-002 implementation 80 API: Ring children — extend /api/being/:name/things to also return ring tree data, OR add /api/rings/:id/children. Returns: child Rings of a given Ring (Things where sapphire='ring' AND diamond.ring=parent_id), each with ❴ id, title, ring_count (sub-Rings), thing_count (non-Ring Things), order_by (from ruby.order_by) ❵. The chip uses this to lazy-load tree levels.
▲ segment gap add ring-tree-navigation rtn-003 implementation 200 Tree view chip — rebuild init-being-profile tree mode to use Ring hierarchy instead of parsed citrine.path. Top level: child Rings of the active tab Ring (or all Things tab roots). Each folder = a Ring Thing (click expand → fetch its children via the rings/children API). Leaves = Things in that Ring. Keep the existing flat/tree toggle. citrine.path stays only as gaze-tooltip metadata.
▲ segment gap add ring-tree-navigation rtn-004 implementation 40 Ring sorting axis — set ruby.order_by on each Ring Thing telling the tree how to sort children. Values: path | position | time | face. The tree view uses this when listing a Ring's children: 'path' sorts by citrine.path string, 'position' by diamond.position, 'time' by created_at, 'face' by face/cosmostack metadata. Default to 'time' when unset. Apply to existing Rings via SQL.
```
