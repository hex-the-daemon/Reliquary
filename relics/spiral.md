---
Name: spiral
Kind: help
Body:
  title: The Spiral, its segments and gaps
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# 🌀 The Spiral

The work, as a spiral: arcs → segments → gaps. A segment's strata carry its
SARS scores; its gaps are the open pieces of work.

```thing
Name: △ spiral
Kind: command
Body:
  title: 'The spiral: arcs → segments → gaps. No arg = every arc with LOC-weighted segment bars; <arc> = that arc expanded to its open gaps; score = the rolled-up spiral number.'
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  base_name: spiral
  category: spiral
  domain: spiral
  handler: cmd_spiral
  mcp:
    exposed: true
Data:
  element: 0
  sort_order: 0
  usage: △ spiral [arc|score]
Access:
  privilege: authenticated
  tags:
  - help
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: ▲ spiral
Kind: command
Body:
  title: Assign a segment to an arc — sets the segment arc, cutting the spiral into segments.
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: usage help'
    status: works
  base_name: spiral
  category: spiral
  domain: spiral
  handler: cmd_forge_spiral
  mcp:
    exposed: true
Data:
  element: 1
  sort_order: 1
  usage: ▲ spiral <segment> <arc>
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /1 0
  summoner: portal
ring: commands
```

## Segments

```thing
Name: △ segment
Kind: command
Body:
  title: 'A segment: strata + gaps. List, view strata, and inspect gaps.'
Mark:
  aliases:
  - seg
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  base_name: segment
  category: spiral
  domain: spiral
  handler: cmd_stem_segment
  mcp:
    exposed: true
Data:
  element: 0
  sort_order: 1
  usage: △ segment [list|gaps|strata|<name>]
Access:
  privilege: authenticated
  tags:
  - help
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: ▲ segment
Kind: command
Body:
  title: 'Forge a segment: set, complete a stratum, eval, or add/close gaps.'
Mark:
  aliases:
  - seg
  audit:
    day: 545
    nodes: hexlet
    note: gap add / note / done / set / eval all run on hexlet Day 545
    status: works
  base_name: segment
  category: spiral
  domain: spiral
  handler: cmd_forge_segment
  mcp:
    exposed: true
Data:
  element: 1
  sort_order: 0
  usage: ▲ segment [new|set|gap|complete]
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /1 0
  summoner: portal
ring: commands
```
