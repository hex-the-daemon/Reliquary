---
Name: tomb
Kind: chamber
Body:
  title: "Tomb"
Mark:
  layout: column
Link:
  data_source: things
Data:
  max_h: 0.7
  per_loop: 48
  source:
    query:
      status: entombed
    group_by: kind
Loc:
  chamber_order: -1
Access:
  visibility: public
---

# Tomb — a column chamber

The entombed: every Thing retired with `Link.status: entombed` (reversible — out of
every list by default, still reachable by id), the sludge Things are made from. It
sits at the bottom of the totem, under the Forge — the Forge holds what was made
recently, the Tomb what was laid down. `per_loop` to a loop, Kinds as lightness
bands; a piece opens its Thing.

`Link.data_source: things` — real Things, `Data.source.query` (any `/api/things`
filter, `status=entombed` lifts the tomb's default exclusion). Day 00563 (was the
Forge's own stand-in content).

```
▲ xo impress chambers/tomb.md
```
