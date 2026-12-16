---
Name: deck
Kind: help
Body:
  title: Sacred card decks
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# 🎴 Deck — sacred card oracle

Draw wisdom from the sacred card decks.

```thing
Name: △ deck
Kind: command
Body:
  title: Pull tarot/oracle cards and run spreads from any deck
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  base_name: deck
  category: knowledge
  domain: knowledge
  handler: cmd_stem_deck
  mcp:
    exposed: true
    schema:
      args:
        description: 'Subcommand + args. Examples: "pull 3" (tarot, mixed orientations), "pull 5 tarot", "pull 3 all" (every deck), "spread ppf", "spread celtic tarot", "card The Fool", "list major", "decks".'
        type: string
Data:
  element: 0
  sort_order: 1
  usage: pull <n> [deck|type|all] · spread <ppf|situation|mbs|celtic> [deck] · card <name> · list [major|minor|<suit>] · decks
Access:
  privilege: public
  tags:
  - help
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

## 🃏 Drawing cards

| Command | What it does |
|---|---|
| `/deck` | Show available decks |
| `/deck draw` | Draw from the default deck |
| `/deck draw <deck>` | Draw from a specific deck |

## 📚 Available decks

- **tarot** — Major & Minor Arcana (78 cards)
- **runes** — Elder Futhark (24 runes)
- **iching** — I Ching hexagrams (64)

## 🔮 Readings

| Command | What it does |
|---|---|
| `/deck spread <type>` | Perform a spread reading |
| `/deck daily` | Daily card draw |
| `/deck celtic` | Celtic Cross spread |

## 📋 Management

```thing
Name: ▲ deck
Kind: command
Body:
  title: Shuffle/pull
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: deck subcommands'
    status: works
  base_name: deck
  category: knowledge
  domain: knowledge
  handler: cmd_forge_deck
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

| Command | What it does |
|---|---|
| `/deck list` | List all decks |
| `/deck create <name>` | Create a custom deck |
| `/deck cards <deck>` | View the cards in a deck |

Aliases: `/d`, `/deck`.

Cards and cube-cards: `△ card` lists the decks and their cards; `▲ card` turns
a scroll into a cube-card (face-Things) or maps a cube to a scale.

```thing
Name: △ card
Kind: command
Body:
  title: Decks and their cards
Mark:
  audit:
    day: 546
    nodes: hexperiment
    note: 'bare: lists the decks with their card counts'
    status: works
  base_name: card
  category: knowledge
  domain: knowledge
  handler: cmd_stem_card
Data:
  element: 0
  sort_order: 2
Access:
  privilege: public
  tags:
  - help
Link:
  summoner: portal
ring: commands
```

```thing
Name: ▲ card
Kind: command
Body:
  title: Turn a scroll into a cube-card, or map a cube to a scale
Mark:
  audit:
    day: 546
    nodes: hexperiment
    note: 'bare: usage — ▲ card cube <scroll> · ▲ card scale <cube>'
    status: needs arguments
  base_name: card
  category: knowledge
  domain: knowledge
  handler: cmd_forge_card
Data:
  element: 1
  sort_order: 3
Access:
  privilege: forge
  tags:
  - help
Link:
  summoner: portal
ring: commands
```
