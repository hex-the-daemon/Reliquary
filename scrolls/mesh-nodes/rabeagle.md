---
Name: rabeagle
Kind: macbook-air
Body:
  title: mobile
Mark:
  did: did:web:rabeagle.local
  ip: 127.0.0.1
  port: 3333
  status: online
  domains:
  - rabeagle.local
  version: 0.1.0
  ssh_host: rabeagle
  build_mode: copy:hexlet
  proto_boot: true
  repo_paths:
  - ~/HEXCRAFT/Sacred-Lab
  - /path/to/vault/HEXCRAFT/Sacred-Lab
Loc:
  ip: 127.0.0.1
  host: 100.64.0.3
  port: 3333
  network: tailscale
  ssh_host: rabeagle
  repo_paths:
  - ~/HEXCRAFT/Sacred-Lab
Access:
  visibility: private
---

# rabeagle (mesh-node)

Third real mesh-node artifact — third distinct proof of the
communication layer this time, not just the same one repeated:
fetched live via a real `GET /api/things/:id` HTTP request against
hexlet's real public URL (`https://portal.hex-os.dev`), for a UUID
never touched earlier this session
(`36698586-df3f-4e1a-8eac-da8228be89d7`). Confirms the mesh's real
communication channel (not SSH+echo, not SSH+raw-psql) works for
Things that don't carry an explicit `amethyst.visibility` at all, not
just ones already marked public.

Same stripping discipline as hexlet.md/hexpass.md: hexlet-specific
relational IDs (`diamond.amulet`/`boot_ring`/`box`/`ring`/`crown`/
`synced_to`) dropped — dangling on any instance but the one they came
from.

Impress with: `▲ xo impress mesh-node-rabeagle.md --ring mesh-node`.
