---
Name: asana
Kind: help
Body:
  title: Asana — the profane bridge
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# ☠️ Asana — the profane bridge

The bridge between Portal and Asana — the Spiral mirrored (Day 00545):
arc → project `Spiral · <arc>`, segment → section, gap → task. Portal is the
source; each gap remembers its task in `Loc.asana`, so re-runs update and
never duplicate. A task ticked done in Asana comes back with `▲ asana pull`.
The token is read through the api-key reference (`--key`, default
`asana-right-hand`) and never printed. The observing command (`△ asana`) is
unbuilt (see `floppies/unbuilt/`).

```thing
Name: ▲ asana pull
Kind: command
Body:
  title: Asana to Portal
Mark:
  audit:
    day: 545
    nodes: hexlet
    note: '--dry: 556 mirrored gaps checked, 0 done in Asana (no real close yet)'
    status: works
  base_name: asana pull
  category: asana
  domain: asana
  handler: cmd_forge_asana
Data:
  element: 1
  sort_order: 3
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /1 1
  summoner: portal
ring: commands
```

```thing
Name: ▲ asana push
Kind: command
Body:
  title: Portal to Asana
Mark:
  audit:
    day: 545
    nodes: hexlet
    note: mirrored the Spiral into Asana (16 projects); a second run reports every gap unchanged; --dry · --arc · --limit · --reorder
    status: works
  base_name: asana push
  category: asana
  domain: asana
  handler: cmd_forge_asana
Data:
  element: 1
  sort_order: 2
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /1 0
  summoner: portal
ring: commands
```

```thing
Name: ▲ asana sync
Kind: command
Body:
  title: Bidirectional sync
Mark:
  audit:
    day: 545
    nodes: hexlet
    note: '--dry: pull (556 checked) then push (556 in scope)'
    status: works
  base_name: asana sync
  category: asana
  domain: asana
  handler: cmd_forge_asana
Data:
  element: 1
  sort_order: 1
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /1 0
  summoner: portal
ring: commands
```
