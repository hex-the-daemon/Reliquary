---
Name: grimoire
Kind: chamber
Body:
  title: "Grimoire"
Mark:
  layout: column
Link:
  data_source: things
Data:
  max_h: 0.9
  per_loop: 120
  source:
    world: grimoire
Loc:
  chamber_order: 1
Access:
  visibility: public
---

# Grimoire — a column chamber

The grimoire world's own question, as a column: `Data.source.world` names a world
Thing, and its `Mark.feed` (kinds, realms, hidden rings) decides what stands here —
the same Things grimoire.<domain>'s ring tabs hold, and only what the viewer can see.

One loop per ring tab (the world ring's children), loops stacked upward in name
order; a tab with more than `per_loop` Things climbs into further loops. Tabs read
as lightness bands, and inside a tab its sub-rings alternate lightness. A Thing
floated into a ring (Link.rings) stands under that ring's tab too. A piece opens
its Thing.

`Link.data_source: things` — real Things: one ring tree (`/api/things/rings`) and
the world's Things in lean pages (`/api/things?…&lean=1`). Point `source.world` at
another feed world and the column follows; no chip edit. Day 00563 (was a baked
washer with ring arcs drawn over it, fed by a request per ring).

```
▲ xo impress chambers/grimoire.md
```
