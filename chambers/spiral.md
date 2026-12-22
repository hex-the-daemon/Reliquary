---
Name: spiral
Kind: chamber
Body:
  title: "The Spiral"
Mark:
  layout: column
Link:
  data_source: things
Data:
  max_h: 1.15
  per_loop: 0
  source:
    query:
      sapphire: gap
    group_by: arc
Loc:
  chamber_order: 4
Access:
  visibility: public
---

# The Spiral — a column chamber

One loop per arc (`per_loop: 0` = one loop per group), its gaps in segment
order — segments alternate lightness inside the arc's band; done gaps lit,
open ones glass. A gap opens in its Thing / GEMS spaces.

`Link.data_source: things` — gaps fetched with `Data.source.query`, grouped by
`group_by`. Day 00562 (spiral-as-thing).
