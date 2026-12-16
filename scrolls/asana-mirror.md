---
Kind: config
Name: asana-mirror
Body:
  title: "Asana mirror — the Spiral pushed and pulled every few days"
Mark:
  every_days: 3
  key: asana-right-hand
  last_day: 545
Access:
  visibility: private
---

# asana-mirror (config)

Turns on the every-few-days Asana mirror for **this** node: the daily tick
runs `▲ asana pull` then `▲ asana push` whenever `every_days` have passed
since `last_day`, and writes `last_day` / `last_result` back here.

Only the node that owns the Spiral should carry this Thing (hexlet). Dev
nodes hold copies of the same gaps — with this Thing they would push their
copies into the same Asana workspace. **Not part of bring-up** — impress it
by hand on the one node that mirrors:

```hx
▲ xo impress floppies/scrolls/asana-mirror.md
△ thing asana-mirror            # last_day / last_result after a run
```

`enabled: false` pauses it; `key` names the api-key reference (`△ key`).
Genesis: Day 00545.
