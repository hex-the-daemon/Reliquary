---
Name: pulse
Kind: chamber
Body:
  title: "Pulse"
Mark:
  layout: column
Link:
  data_source: derived
Data:
  max_h: 0.78
  source:
    derived: pulse-cycles
Loc:
  chamber_order: 3
Access:
  visibility: public
---

# Pulse — a column chamber

One loop per cycle of the primary journey (Moon at the floor → Saturn on top),
each cut into its instances: completed lit, the current one bright, the rest
glass. A piece opens its first day (`△ day N`).

`Link.data_source: derived` — the pieces are computed (from `△ pulse json`),
not fetched Things. Day 00562 (spiral-as-thing).
