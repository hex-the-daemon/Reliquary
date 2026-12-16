---
Name: gaze
Kind: help
Body:
  title: Observe Things through gem filtering
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# 👁 Gaze

Gaze (`/△` or `/0`) observes Things through gem filtering.

```thing
Name: △ gaze
Kind: command
Body:
  title: Crown/staff-scoped view of routes, rings, and sacred documents by archetype
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  base_name: gaze
  category: core
  domain: core
  handler: cmd_gaze
  mcp:
    exposed: true
Data:
  element: 0
Access:
  privilege: public
  tags:
  - help
Link:
  summoner: portal
ring: commands
```

## Basic usage

- `/△ scroll` — list scrolls
- `△ segment` — list segments
- `△ segment strata <name>` — view a segment's strata
