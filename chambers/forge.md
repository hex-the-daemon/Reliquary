---
Name: forge
Kind: chamber
Body:
  title: "Forge"
Mark:
  layout: column
Link:
  data_source: things
Data:
  max_h: 0.62
  per_loop: 48
  source:
    query:
      status: entombed
    group_by: kind
Loc:
  chamber_order: 0
Access:
  visibility: public
---

# Forge — a column chamber

The Things it holds — today the entombed ones, the sludge Things are made of —
stand inside a glass cylinder, `per_loop` to a loop, loops stacked upward; the
wall is as tall as the loops it holds, capped at `max_h` (the totem's headroom
is derived from it). Kinds read as lightness bands. A piece opens its Thing.

`Link.data_source: things` — the pieces are real Things, fetched with
`Data.source.query` (any `/api/things` filter). Change the query and the column
follows; no chip edit. Day 00562 (spiral-as-thing).
