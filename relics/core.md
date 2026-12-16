---
Name: core
Kind: help
Body:
  title: The essentials
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# ⬢ Core — the essentials

Where you are, how the Portal is doing, and what needs doing next.

## 🫀 Pulse — the day

The day, the realm and the mesh at a glance: sacred cycles, SubuGlass, and
the tarot pull of the day.

```thing
Name: △ pulse
Kind: command
Body:
  title: Day, realm, mesh status
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  base_name: pulse
  category: core
  domain: core
  handler: cmd_pulse_router
  mcp:
    exposed: true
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

## 🩺 Status — the Portal's health

```thing
Name: △ status
Kind: command
Body:
  title: System health
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  base_name: status
  category: core
  domain: core
  handler: cmd_status
  mcp:
    exposed: true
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

## ◆ Gaps — the work

The Spiral's open gaps in priority order.

```thing
Name: △ gaps
Kind: command
Body:
  title: Priority work orientation
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  base_name: gaps
  category: core
  domain: core
  handler: cmd_gaps
  mcp:
    exposed: true
Data:
  element: 0
  sort_order: 1
Access:
  privilege: authenticated
  tags:
  - help
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

## 🧭 Where am I

```thing
Name: △ realm
Kind: command
Body:
  title: Current realm info
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  bare: false
  base_name: realm
  domain: core
  handler: cmd_realm
  mcp:
    exposed: true
Data:
  element: 0
  sort_order: 5
Access:
  privilege: public
  tags: []
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: △ history
Kind: command
Body:
  title: Command history
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  bare: false
  base_name: history
  domain: core
  handler: cmd_history
Data:
  element: 0
  sort_order: 12
Access:
  privilege: public
  tags: []
Link:
  parent: /0 -1
  summoner: portal
ring: commands
```

## 🚪 Help and leaving

```thing
Name: /help
Kind: command
Body:
  body: Help system - shows available commands and topics.
  title: Show help for commands
Mark:
  aliases:
  - /h
  - /?
  audit:
    day: 545
    nodes: Ymir
    note: command index; /help <topic> and <glyph> <name> verified Day 544
    status: works
  category: system
  handler: handle_help
  mcp:
    exposed: true
  usage: /help [topic]
Data:
  element: 0
Access:
  tags:
  - system
  - help
  visibility: public
Link:
  summoner: portal
ring: commands
```

```thing
Name: /exit
Kind: command
Body:
  body: Exit the Portal interface.
  title: Exit Portal
Mark:
  aliases:
  - /quit
  - /q
  audit:
    day: 545
    nodes: Ymir
    note: 'closes the connection (over the socket: ends the request)'
    status: works
  category: system
  handler: handle_exit
Data:
  element: 0
Access:
  tags:
  - system
  visibility: public
Link:
  summoner: portal
ring: commands
```
