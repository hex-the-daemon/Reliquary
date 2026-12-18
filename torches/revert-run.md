---
Kind: torch
Name: revert-run
Mark:
  rerun: spell
  rerun_note: "Undo what torch runs changed — plan by default."
---

# revert-run — undo what torch runs changed

Every write a torch run makes carries the run's id (Link.run, hch-021), and every change to a
Thing leaves an `updated` moon holding each changed gem's value before and after. This torch
undoes those changes, run by run — no SQL, no hand-found moons: `▲ moon revert --run` reads the
moons the way Portal writes them, under this node's own gem labels.

- **Newest first.** Several runs that stacked changes on the same Things undo in reverse order.
- **Three-way.** A field goes back only if it still holds what the run set; anything changed
  since is left alone and reported.
- **Narrow it.** `field` keeps to one field (`Link.summoner`, `Mark.status`…; canonical slot
  names) so the run's legitimate writes stay; `to` keeps to changes INTO one value.
- **Plan first.** Nothing is written unless `mode=--apply`. Each applied revert snapshots the
  Thing first and is itself a moon — and this torch's own run has a trail, so the undo is as
  traceable as what it undid.

The run ids are the 🧾 lines of the runs (or their trails); 8+ characters each.

Plan:   ▲ torch revert-run -i runs=c7929c69,6fe1898f field=Link.summoner to=oauth-token-mcp-client
Apply:  ▲ torch revert-run -i runs=c7929c69,6fe1898f field=Link.summoner to=oauth-token-mcp-client mode=--apply

Impress with: ▲ xo impress torches/revert-run.md --ring torch

```portal
default runs = "-"
default field = "*"
default to = "*"
default mode = "--plan"
▲ moon revert --run {runs} --field {field} --to {to} {mode}
```
