---
Name: artifacts
Kind: help
Body:
  title: Things and the artifacts made of them
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# 📦 Artifacts — Things and what they're made of

Everything in Portal is a Thing; these commands list, read, make and shape
them. Observing (△) lists and reads; forging (▲) makes and changes.

## Things and gems

```thing
Name: △ thing
Kind: command
Body:
  title: List/view Things
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  base_name: thing
  category: artifacts
  domain: artifacts
  handler: cmd_stem_thing
  mcp:
    exposed: true
Data:
  element: 0
  sort_order: 3
Access:
  privilege: public
  tags:
  - help
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: ▲ thing
Kind: command
Body:
  title: Create Thing
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: subcommand help (create <type> <name>)'
    status: works
  base_name: thing
  category: artifacts
  domain: artifacts
  handler: cmd_forge_thing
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
Name: △ gem
Kind: command
Body:
  body: |-
    Query any Thing by gem value. Searches the entire things table using JSONB.

    Examples:
      /△ gem sapphire=command     # All command Things
      /△ gem citrine.realm=left_hand  # Things in the left_hand realm
      /△ gem ruby.status=active   # Things with active status
  title: Query by gem value
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    note: △ gem <gem>[.key]=<value>
    status: needs arguments
  base_name: gem
  category: artifacts
  domain: artifacts
  handler: cmd_stem_gem
  mcp:
    exposed: true
Data:
  element: 0
  sort_order: 5
Access:
  privilege: public
  tags:
  - help
Link:
  parent: /0 1
  summoner: portal
ring: commands
```

```thing
Name: ▲ gem
Kind: command
Body:
  body: |-
    Transform any Thing by setting a gem value.

    Examples:
      /▲ gem my-segment citrine.realm left_hand
      /▲ gem hex-bridge ruby.status active
      /▲ gem my-thing pearl "New description"
  title: Set gem value
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: usage — ▲ gem <thing> <gem.path> <value>'
    status: needs arguments
  base_name: gem
  category: artifacts
  domain: artifacts
  handler: cmd_forge_gem
  mcp:
    exposed: true
    min_role: creator
Data:
  element: 1
  sort_order: 5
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
Name: ▲ visibility
Kind: command
Body:
  title: Set public/private/auth
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: help for bulk visibility updates'
    status: works
  base_name: visibility
  category: artifacts
  domain: artifacts
  handler: cmd_forge_visibility
Data:
  element: 1
  sort_order: 6
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /1 0
  summoner: portal
ring: commands
```

## Scrolls

```thing
Name: △ scroll
Kind: command
Body:
  title: List/view scrolls
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  base_name: scroll
  category: artifacts
  domain: artifacts
  handler: cmd_stem_scroll
Data:
  element: 0
  sort_order: 0
Access:
  privilege: public
  tags:
  - help
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: △ scroll list
Kind: command
Body:
  title: List scrolls with realm filtering
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  category: observation
  examples:
  - /△ scroll
  - /△ scroll list -r
  - /△ scroll -l
  pattern: /△ scroll [list] [-r|-l|-m]
Data:
  element: 0
Access:
  tags:
  - scroll
  - list
  visibility: public
Link:
  parent: /0 1
  summoner: portal
ring: commands
```

```thing
Name: ▲ scroll
Kind: command
Body:
  title: Create scroll
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: create help'
    status: works
  base_name: scroll
  category: artifacts
  domain: artifacts
  handler: cmd_forge_scroll
Data:
  element: 1
  sort_order: 0
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /1 1
  summoner: portal
ring: commands
```

## Torches

Rites: steps that run. Their floppies are literate pages (see `torches/`).

```thing
Name: △ torch
Kind: command
Body:
  title: List/view torches
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  base_name: torch
  category: artifacts
  domain: artifacts
  handler: cmd_stem_torch
Data:
  element: 0
  sort_order: 1
Access:
  privilege: public
  tags:
  - help
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: ▲ torch
Kind: command
Body:
  title: Create/ignite torch
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: lists torches; ignition proven by spawn-node/bring-up'
    status: works
  base_name: torch
  category: artifacts
  domain: artifacts
  handler: cmd_forge_torch
Data:
  element: 1
  sort_order: 1
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /1 1
  summoner: portal
ring: commands
```

## Runes and chips

```thing
Name: △ rune
Kind: command
Body:
  title: List/view runes
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  base_name: rune
  category: artifacts
  domain: artifacts
  handler: cmd_stem_rune
Data:
  element: 0
  sort_order: 2
Access:
  privilege: public
  tags:
  - help
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: ▲ rune
Kind: command
Body:
  title: Create/invoke rune
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: lists runes (none on a fresh Portal)'
    status: works
  base_name: rune
  category: artifacts
  domain: artifacts
  handler: cmd_forge_rune
Data:
  element: 1
  sort_order: 2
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
Name: ▲ chip
Kind: command
Body:
  title: Forge/manage chips
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: lists chips (32 on Ymir)'
    status: works
  base_name: chip
  category: artifacts
  domain: artifacts
  handler: cmd_forge_chip
Data:
  element: 1
  sort_order: 7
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
Name: ▲ swatch
Kind: command
Body:
  title: Point swatches at new Color values
  body: |
    `▲ swatch set <swatch>=<L>,<C>,<H> [<swatch>=<L>,<C>,<H> …]` — L in percent, C 0–0.5, H in degrees.

    A Color is a value, named by its OKLCh coordinates (072_84-0_000-000_0 = L 72.84 %, C 0, H 0°),
    and many swatches share one, so a Color is never edited. The new value becomes a Color (the
    existing one, or a new one) and the swatch's Mark.linked_color is re-pointed at it. All pairs
    are checked before anything is written; each change is a moon, so ▲ moon revert undoes it.

    The Runeboard's color set saves through this: groups → palettes → swatches → LCH, and the
    edit is saved when you leave the swatch. An anchor's nudge saves its whole family.
Mark:
  audit:
    day: 556
    nodes: atomize, hexperiment
    note: 'page.accent → new Color and back (reused); unknown swatch and L out of range refused; Traveler refused'
    status: works
  base_name: swatch
  category: artifacts
  domain: artifacts
  handler: cmd_forge_swatch
Data:
  element: 1
  sort_order: 8
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /1 1
ring: commands
```

## Moons — the event log

```thing
Name: △ moon
Kind: command
Body:
  title: Event witness log
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  base_name: moon
  category: artifacts
  domain: artifacts
  handler: cmd_stem_moon
Data:
  element: 0
  sort_order: 4
Access:
  privilege: public
  tags:
  - help
Link:
  parent: /0 -1
  summoner: portal
ring: commands
```

## Ouija

```thing
Name: ▲ ouija
Kind: command
Body:
  title: Ouija operations
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: draws a symbol; ▲ ouija binary / letter / digit / session
    status: works
  base_name: ouija
  category: identity
  domain: identity
  handler: cmd_ouija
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
