---
Name: worlds
Kind: help
Body:
  title: 3D worlds & LMNL preferences
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# 🌍 Worlds — 3D spaces & LMNL

Manage 3D world configurations and LMNL preferences.

## 🌐 World navigation

```thing
Name: △ worlds
Kind: command
Body:
  title: List worlds + state
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  bare: false
  base_name: worlds
  domain: worlds
  handler: cmd_stem_worlds
Data:
  element: 0
  sort_order: 0
Access:
  privilege: public
  tags: []
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

| Command | What it does |
|---|---|
| `△ world` | List all worlds |
| `△ world <name>` | Switch to a world view |
| `△ world grimoire` | Fly to the Grimoire |
| `△ world subu` | Fly to SubuGlass |
| `△ world hexcube` | Fly to the HexCube |
| `△ world slab` | Fly to The Slab |
| `△ world pulse` | Fly to the Pulse rings |
| `△ world compress` | Compress the cosmostack |
| `△ world expand` | Expand the cosmostack |

```thing
Name: ▲ worlds
Kind: command
Body:
  title: Settings/preferences
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: worlds lmnl help'
    status: works
  base_name: worlds
  category: worlds
  handler: cmd_forge_worlds
Data:
  element: 1
  sort_order: 0
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /1 0
  summoner: portal
ring: commands
```

## ⚙️ LMNL preferences

| Command | What it does |
|---|---|
| `△ world lmnl` | Show LMNL settings |
| `△ world lmnl set <key> <value>` | Set an LMNL preference |

## 🎮 World types

- **cosmostack** — main cosmostack environment
- **dice** — Platonic dice field

Aliases: `△ world`, `△ worlds`.

## 🧩 LMNL modules and settings

```thing
Name: △ lmnl
Kind: command
Body:
  title: View modules/settings
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  bare: false
  base_name: lmnl
  domain: lmnl
  handler: cmd_stem_lmnl
Data:
  element: 0
  sort_order: 0
Access:
  privilege: public
  tags: []
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: ▲ lmnl
Kind: command
Body:
  title: Set preference value
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: shows worlds/LMNL settings
    status: works
  bare: false
  base_name: lmnl
  domain: lmnl
  handler: cmd_forge_lmnl
Data:
  element: 1
  sort_order: 0
Access:
  privilege: forge
  tags: []
Link:
  parent: /1 0
  summoner: portal
ring: commands
```
