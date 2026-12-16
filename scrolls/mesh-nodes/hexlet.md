---
Name: hexlet
Kind: live
Body:
  title: Primary production Portal instance - HEXLET
Mark:
  did: did:web:hexcraft.dev
  url: https://portal.hex-os.dev
  host: cloud
  port: 3333
  realm: portal
  status: online
  domains:
  - hexcraft.dev
  - '*.hexcraft.dev'
  - hex-os.dev
  - '*.hex-os.dev'
  ssh_host: hexlet
  build_mode: cargo
  proto_boot: true
  repo_paths:
  - /path/to/drive/Sacred-Lab
  ritual_hand: right_hand
Loc:
  ip: 97.182.156.9
  host: 100.64.0.1
  port: 3333
  network: public
  ssh_host: hexlet
  repo_paths:
  - /path/to/drive/Sacred-Lab
Access:
  visibility: private
---

# hexlet (mesh-node)

Hexlet's real self-registration on the `mesh-node` ring, extracted from
hexlet's own live DB (Day 438). First real mesh-node artifact — the
`▲ mesh node add` command the daemon's own error message references
doesn't actually exist yet, so this is hand-built the same way every
other artifact this session was, until a real registration command
gets built and promoted from Atomize (per the promotion gate: Atomize
proves the flow, hexlet doesn't change until it does).

Deliberately stripped from the real hexlet record: `diamond.being`,
`diamond.box`, `diamond.boot_ring`, `diamond.amulet` — all point at
UUIDs that only exist on hexlet itself; carrying them over would be
dangling references on any other instance. Same principle
`things/010_seed_portal_world.sql`'s own doc comment already names for
exactly this reason.

`node_name` (this Thing's Name — "hexlet") is used *literally* as the
SSH target by `cmd_mesh_ping_all`/`△ mesh ping` — this only works
because a real `ssh hexlet` alias already exists on the machine running
Atomize (same physical box, this whole session).

Impress with: `▲ xo impress mesh-node-hexlet.md --ring mesh-node`
(the mesh-node Ring must already exist — `▲ thing new ring mesh-node`
once per instance).
