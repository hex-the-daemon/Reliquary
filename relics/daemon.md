---
Name: daemon
Kind: help
Body:
  title: Daemon management
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# 👹 Daemon — sacred process management

Manage the daemon entities that interact with Portal.

## 🔍 Observation

```thing
Name: △ daemon
Kind: command
Body:
  title: List/info
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  base_name: daemon
  category: identity
  domain: identity
  handler: cmd_stem_daemon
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

| Command | What it does |
|---|---|
| `/△ daemon` | List all daemons |
| `/△ daemon list` | Same as above |
| `/△ daemon <name>` | View a specific daemon |

## 🔧 Transformation

```thing
Name: ▲ daemon
Kind: command
Body:
  title: Auth/spawn/rotate
Mark:
  audit:
    day: 545
    nodes: hexlet
    note: 'wake <agent> --dry ran for brilliant and muse; bare: subcommand help'
    status: works
  base_name: daemon
  category: identity
  domain: identity
  handler: cmd_forge_daemon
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

| Command | What it does |
|---|---|
| `/▲ daemon auth <fp>` | Authenticate as a daemon |
| `/▲ daemon spawn <name>` | Create a new daemon |
| `/▲ daemon rotate <id>` | Rotate credentials |
| `/▲ daemon revoke <id>` | Revoke daemon access |

## 🤖 Known daemons

- **lumen** — Claude Code (Φωτίζων)
- **muse** — Gemini Code (Μοῦσα)

## 🔑 Daemon auth flow

1. A daemon is spawned with `/▲ daemon spawn`.
2. It receives a token / fingerprint.
3. It authenticates via `/▲ daemon auth`.
4. It can then execute privileged commands.

## 💡 Daemon mode

`hexos-portal --daemon "/command"` executes a command and returns JSON.

Aliases: `/daemon`, `/d`.

## 🧰 The daemon subcommands

```thing
Name: △ daemon list
Kind: command
Body:
  title: List spawned daemons
Mark:
  aliases:
  - /daemon
  - /daemons
  audit:
    day: 545
    nodes: hexperiment · Ymir · atomize
    note: asks this Portal's own API (was hexlet's :3333 on every node); fingerprints masked (were printed in full)
    status: works
  category: identity
  handler: cmd_daemon_list
  parent: /daemon
  usage: /daemon list
Data:
  element: 0
Access:
  tags:
  - daemon
  - list
  - identity
  visibility: public
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: △ daemon info
Kind: command
Body:
  title: Show daemon details by ID
Mark:
  aliases: []
  audit:
    day: 545
    nodes: hexperiment · Ymir · atomize
    note: asks this Portal's own API (was hexlet's :3333); finds the node's daemons by name or id prefix; fingerprint masked
    status: works
  category: identity
  handler: cmd_daemon_info
  parent: /daemon
  usage: /daemon info <id>
Data:
  element: 0
Access:
  tags:
  - daemon
  - info
  - identity
  visibility: public
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: ▲ daemon auth
Kind: command
Body:
  title: Authenticate as daemon and get session token
Mark:
  aliases: []
  audit:
    day: 545
    nodes: Ymir
    note: 'mints a daemon session (used to renew MCP tokens); Day 545 check: lookup path on Ymir — not re-run, it prints a token'
    status: works
  category: identity
  handler: cmd_daemon_auth
  parent: /daemon
  usage: /daemon auth <name|fingerprint>
Data:
  element: 1
Access:
  tags:
  - daemon
  - auth
  - identity
  visibility: public
Link:
  parent: /1 0
  summoner: portal
ring: commands
```
