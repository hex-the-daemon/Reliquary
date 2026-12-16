---
Name: mesh
Kind: help
Body:
  title: Network mesh & tunnels
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# ⬢ Mesh — network consciousness

HEXLET is the central node; mesh commands reach out to satellites.

## 📡 Status

```thing
Name: △ mesh
Kind: command
Body:
  title: Status, topology, routes
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  base_name: mesh
  category: mesh
  domain: mesh
  handler: cmd_stem_mesh
Data:
  element: 0
  sort_order: 0
Access:
  privilege: authenticated
  tags:
  - help
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

| Command | What it does |
|---|---|
| `/mesh` | Mesh status overview |
| `/mesh status` | Same as `/mesh` |
| `/mesh list` | List constellation nodes & services |
| `/mesh <node>` | Quick ping a specific node |

## 🐚 Remote shell (mesh mode)

| Command | What it does |
|---|---|
| `/mesh connect <node>` | Enter mesh mode (commands via SSH) |
| `/mesh disconnect` | Exit mesh mode |

In mesh mode, shell commands execute on the remote node: `ls` → `ssh <node> ls`,
`git status` → `ssh <node> git status`.

## 🔗 Tunnels (port forwarding)

| Command | What it does |
|---|---|
| `/mesh tunnel <node> <service> --pull` | Access a remote service locally (ssh -L) |
| `/mesh tunnel <node> <service> --push` | Expose a local service to the remote (ssh -R) |
| `/mesh collapse` | Close all tunnels |

## 🔄 Data sync (distributed database)

```thing
Name: ▲ mesh
Kind: command
Body:
  title: Route/connect/configure
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: mesh subcommands'
    status: works
  base_name: mesh
  category: mesh
  domain: mesh
  handler: cmd_forge_mesh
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

| Command | What it does |
|---|---|
| `/mesh sync` | Show sync commands |
| `/mesh sync status` | Sync status overview |
| `/mesh sync push <node>` | Push local changes to the remote |
| `/mesh sync pull <node>` | Pull remote changes to local |
| `/mesh sync full <node>` | Bidirectional sync |

Reading from the mesh:

```thing
Name: ▼ mesh
Kind: command
Body:
  title: Sync mesh state
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: mesh sync help'
    status: works
  base_name: mesh
  category: mesh
  domain: mesh
  handler: cmd_earth_mesh
Data:
  element: -1
  sort_order: 0
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /-1 0
  summoner: portal
ring: commands
```

## 🎯 Nodes

- **hexlet, hexperiment, hexos** — Right Hand droplets
- **minihex, mini** — Mini Temple

## 📡 Services

- **muse** (11434) — Ollama LLM API
- **api** (8443→443) — HEXCRAFT Sacred API

## 💡 Examples

- `/mesh connect hexperiment` — enter a remote shell
- `/mesh tunnel minihex muse --pull`
- `/mesh hexperiment` — quick ping

Aliases: `/m`, `/m c`, `/m l`, `/m s`.

## 🔭 Mesh views

```thing
Name: △ mesh status
Kind: command
Body:
  title: Show mesh network status and active tunnels
Mark:
  aliases:
  - /m s
  - /mesh
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  category: mesh
  handler: cmd_mesh_status
  parent: /mesh
  usage: /mesh status
Data:
  element: 0
Access:
  tags:
  - status
  - mesh
  - network
  visibility: public
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: △ mesh constellation
Kind: command
Body:
  title: Show Portal nodes with domain ownership
Mark:
  aliases:
  - /m c
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  category: mesh
  handler: cmd_mesh_constellation
  parent: /mesh
  usage: /mesh constellation
Data:
  element: 0
Access:
  tags:
  - constellation
  - nodes
  - mesh
  visibility: public
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: △ mesh cosmos
Kind: command
Body:
  title: Show sacred database constellation
Mark:
  aliases: []
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  category: mesh
  handler: cmd_mesh_cosmos
  parent: /mesh
  usage: /mesh cosmos
Data:
  element: 0
Access:
  tags:
  - cosmos
  - database
  - mesh
  visibility: public
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: △ mesh nerves
Kind: command
Body:
  title: List domain nerve-node configurations
Mark:
  aliases:
  - /m n
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  category: mesh
  handler: cmd_mesh_nerves
  parent: /mesh
  usage: /mesh nerves
Data:
  element: 0
Access:
  tags:
  - nerves
  - domain
  - mesh
  visibility: public
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: △ mesh vessels
Kind: command
Body:
  title: List connected web vessels
Mark:
  aliases: []
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  category: mesh
  handler: cmd_mesh_vessels
  parent: /mesh
  usage: /mesh vessels
Data:
  element: 0
Access:
  tags:
  - vessels
  - web
  - mesh
  visibility: public
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

## 🔌 Reaching other nodes

```thing
Name: ▲ mesh connect
Kind: command
Body:
  title: Enter mesh mode - remote shell to another node
Mark:
  aliases: []
  audit:
    day: 545
    nodes: Ymir
    note: 'routed Day 545 (was unreachable); static target list is stale — connect hexperiment: unreachable'
    status: needs arguments
  category: mesh
  handler: cmd_mesh_connect
  parent: /mesh
  usage: /mesh connect <node>
Data:
  element: 1
Access:
  tags:
  - connect
  - remote
  - mesh
  visibility: public
Link:
  parent: /1 0
  summoner: portal
ring: commands
```

```thing
Name: ▲ mesh tunnel
Kind: command
Body:
  title: Establish SSH tunnel to mesh node
Mark:
  aliases:
  - /m t
  audit:
    day: 545
    nodes: Ymir
    note: routed Day 545 (was unreachable); targets come from a static list (TUNNEL_TARGETS), not mesh-node Things
    status: needs arguments
  category: mesh
  handler: cmd_mesh_tunnel
  parent: /mesh
  usage: /mesh tunnel <node> [service] [--push|--pull]
Data:
  element: 1
Access:
  tags:
  - tunnel
  - ssh
  - mesh
  visibility: public
Link:
  parent: /1 1
  summoner: portal
ring: commands
```

```thing
Name: ▼ mesh collapse
Kind: command
Body:
  title: Close active tunnel
Mark:
  aliases: []
  audit:
    day: 545
    nodes: Ymir
    note: routed Day 545 (was unreachable); closes the open SSH tunnel — none open on Ymir
    status: works
  category: mesh
  handler: cmd_mesh_collapse
  parent: /mesh
  usage: /mesh collapse
Data:
  element: -1
Access:
  tags:
  - tunnel
  - close
  - mesh
  visibility: public
Link:
  parent: /-1 0
  summoner: portal
ring: commands
```

```thing
Name: ▲ mesh route
Kind: command
Body:
  title: Manage route mesh - domain routing rules
Mark:
  aliases:
  - /m r
  audit:
    day: 545
    nodes: Ymir
    note: lists routes (none on Ymir)
    status: works
  category: mesh
  handler: cmd_mesh_route
  parent: /mesh
  usage: /mesh route [add|remove <name>]
Data:
  element: 1
Access:
  tags:
  - route
  - domain
  - mesh
  visibility: public
Link:
  parent: /1 0
  summoner: portal
ring: commands
```
