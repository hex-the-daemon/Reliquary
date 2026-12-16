---
Name: being
Kind: help
Body:
  title: Authentication & identity
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# 🔑 Being — authentication & identity

Who you are to this Portal: create a Being, become aware with a session
token, check where you stand.

```thing
Name: △ being
Kind: command
Body:
  body: Being identity management.
  title: Being identity and authentication
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  category: identity
  handler: handle_being
  usage: /being [status|create|aware]
Data:
  element: 0
Access:
  tags:
  - identity
  - auth
  visibility: public
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: △ being status
Kind: command
Body:
  title: Show current authentication status
Mark:
  aliases:
  - /being
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  category: identity
  handler: cmd_being_status
  parent: /being
  usage: /being status
Data:
  element: 0
Access:
  tags:
  - status
  - auth
  - identity
  visibility: public
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

To authenticate with a session token from the web portal:

```thing
Name: ▼ being aware
Kind: command
Body:
  title: Authenticate with session token from web portal
Mark:
  aliases:
  - /being login
  audit:
    day: 545
    nodes: Ymir
    note: prints the Being login steps
    status: works
  category: identity
  handler: cmd_being_aware
  parent: /being
  usage: /being aware <token>
Data:
  element: -1
Access:
  tags:
  - auth
  - login
  - identity
  visibility: public
Link:
  parent: /-1 0
  summoner: portal
ring: commands
```

Logging in and out, and the session itself:

```thing
Name: ▲ being
Kind: command
Body:
  title: Login/logout/session
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: Being awareness steps (login is web-side)'
    status: works
  base_name: being
  category: core
  domain: identity
  handler: cmd_being
Data:
  element: 1
  sort_order: 3
Access:
  privilege: public
  tags:
  - help
Link:
  parent: /1 0
  summoner: portal
ring: commands
```

## 🪙 Balance, messages and keys

```thing
Name: △ balance
Kind: command
Body:
  body: Display sacred .coin balance.
  title: Coin balance + economy
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    note: '"Not authenticated" from the daemon socket — needs a Being session'
    status: needs a session
  bare: true
  base_name: balance
  domain: identity
  handler: handle_balance
Data:
  element: 0
  sort_order: 10
Access:
  privilege: authenticated
  tags: []
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: △ msg
Kind: command
Body:
  title: Read messages / inbox
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    note: needs a Being name
    status: needs arguments
  base_name: msg
  domain: identity
  handler: cmd_stem_msg
  mcp:
    exposed: true
Data:
  element: 0
  sort_order: 6
Access:
  privilege: public
  tags: []
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

API keys are kept as references — the key's name, its service, its hand,
and the name of the environment variable that holds it; never the value.

```thing
Name: △ key
Kind: command
Body:
  title: Key observation
Mark:
  audit:
    day: 545
    nodes: hexperiment · Ymir · atomize
    note: lists API-key references (names, services, env var names — no values); △ key get shows only set · N chars; a Portal with no api-key ring says no keys (bring-up now makes the ring)
    status: works
  base_name: key
  category: mesh
  domain: mesh
  handler: cmd_key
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
