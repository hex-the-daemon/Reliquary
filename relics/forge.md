---
Name: forge
Kind: help
Body:
  title: Artifact creation
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# 🜂 Forge — artifact creation

Create and manage sacred documents stored in Hexocampus.

```thing
Name: ▲
Kind: command
Body:
  title: Enter forge mode for artifact creation
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: interactive (TUI) — over the socket it says so
    status: works
  category: forge
  handler: handle_forge
Data:
  element: 1
Access:
  tags:
  - forge
  - create
  visibility: authenticated
Link:
  parent: /1 1
  summoner: portal
ring: commands
```

## 🔨 Creation

| Command | What it does |
|---|---|
| `/forge` | Enter interactive Forge mode |
| `/f scroll <title>` | Quick-forge a scroll |
| `/f torch <title>` | Quick-forge a torch |
| `/f cry <title>` | Quick-forge a cry |
| `/f pact <title>` | Quick-forge a pact |

## 📋 Management

| Command | What it does |
|---|---|
| `/f list` | List draft artifacts |
| `/f drafts` | Same as `/f list` |

## 💎 Gems (metadata atoms)

| Command | What it does |
|---|---|
| `/f gem` | List all gem types |
| `/f gem <type>` | Inspect a gem (onyx, sapphire, ruby, …) |

## 👑 Crowns (gem templates)

| Command | What it does |
|---|---|
| `/f crown` | List all crowns |
| `/f crown <name>` | Inspect a crown |

## 🎒 Sacks (saved gem collections)

| Command | What it does |
|---|---|
| `/f sack` | List your gem sacks |
| `/f sack <id>` | View a sack's contents |
| `/f sack new <name>` | Create a new gem sack |

## 📜 Artifact types

- **scroll** — general documentation
- **torch** — illumination, guides, tutorials
- **cry** — emotional expression, poetry
- **ongod** — sacred covenant, binding truth
- **pact** — agreement, contract

## 📐 Segment transformation

| Command | What it does |
|---|---|
| `▲ segment new <n> <desc>` | Create a new segment |
| `▲ segment set <n> <s>:<v>` | Set a stratum's SARS score |
| `▲ segment gap add <n> …` | Add an implementation gap |
| `▲ segment gap done <n> <g>` | Mark a gap complete |

Aliases: `/f`, `/forge`.
