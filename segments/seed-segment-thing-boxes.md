---
Name: seed-segment-thing-boxes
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

# seed-segment-thing-boxes

Reseeds the `thing-boxes` segment and its 15 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

**Merged from 2 duplicate segment Things on hexlet** (same real-duplication bug already seen on `init-runeboard`/`init-state`/`gateway-shell` this session) — gaps unioned by gap_id, not silently dropped.

Source: hexlet, segment `2ffb2e39-2e09-4c4b-9a32-f850a26f3a8e`, `3620e9dc-92d6-44de-8ca5-b2a8eec1d6cc`.

```portal
▲ segment new thing-boxes thing-boxes
▲ segment gap add thing-boxes all-box specification 80 All Box — implicit root container, every Thing belongs to All, the universal set
▲ segment gap add thing-boxes box-commands specification 120 Box commands — box list, box inventory, box add/remove, xo box: filter
▲ segment gap add thing-boxes box-data-model specification 50 Thing Box data model — sapphire=box, obsidian.ring containment, box-specific gems
▲ segment gap add thing-boxes inventory-box specification 100 Inventory Box — per-Being portable box, mirrors touched Things into Forest, survives disconnect
▲ segment gap add thing-boxes tb-006 implementation 20 HUD hand card — shrink held face cards to tile size when in hand. Currently cards are full-size sprites, should compress to small tiles with title-only visible
▲ segment gap add thing-boxes tb-007 implementation 20 Boot Thing Box physical size based on stacked objects — box dimensions should reflect the number of faces/cards inside, not a fixed 2x2x2 cube. More content = bigger box
▲ segment gap add thing-boxes tb-008 implementation 8 "▲ siphon move <thing> <node> — cross-node Thing relocation. Push to target via mesh receive, verify GET, patch citrine.box on destination, delete source."
▲ segment gap add thing-boxes tb-009 implementation 20 Spiral grouping density — more space between unrelated ring groups, tighter packing within the same ring parent. Category boundaries should be visually clear
▲ segment gap add thing-boxes tb-010 implementation 20 Thing Boxes react to wisp hover — when Head Wisp or cursor wisp passes near a box, it should glow/pulse subtly. Box as a living container that responds to attention.
▲ segment gap add thing-boxes touch-tracking-auto-mirror specification 150 Touch tracking + auto-mirror — read/write/reference triggers Forest sync, recency-weighted eviction
▲ segment gap add thing-boxes tb-001 implementation 15 Create Box Things: Reliquary Threshold Grid Forge Portal Beings Media
▲ segment gap add thing-boxes tb-002 implementation 30 Add forge box move command to reassign Things between Boxes
▲ segment gap add thing-boxes tb-003 implementation 25 Add forge box assign-bulk command for batch sapphire-type assignment
▲ segment gap add thing-boxes tb-004 implementation 1 Manifest-first query routing in xo sift. Before fanning out a cross-box search to all mesh nodes, fetch the box manifests (tb-002) from each node. Filter: only query nodes whose manifest includes the target sapphire type and any other gem facets that match. Routing table is just the manifest cache — no extra infrastructure. Degrades gracefully: if a manifest is stale or unreachable, fall back to querying that node directly. Makes 326k+ Things across the mesh searchable without hammering every node on every query.
▲ segment gap add thing-boxes tb-005 implementation 40 Add scope_box param to hexocampus search and get_context functions
```
