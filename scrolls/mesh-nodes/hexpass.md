---
Name: hexpass
Kind: auth
Body:
  title: Authentication node
Mark:
  host: cloud
  realm: portal
  status: planned
  ssh_host: hexpass
  build_mode: pull   # hch-015: Linux, no builder — takes the code, nothing is built or copied for it
  proto_boot: true
  repo_paths:
  - ~/HEXCRAFT/Sacred-Lab
  ritual_hand: right_hand
Loc:
  host: 100.64.0.2
  ssh_host: hexpass
  repo_paths:
  - ~/HEXCRAFT/Sacred-Lab
Access:
  visibility: private
---

# hexpass (mesh-node)

Second real mesh-node artifact, same discipline as `mesh-node-hexlet.md`
— extracted from hexlet's live DB, hexlet-specific relational IDs
(`diamond.box`/`ring`/`boot_ring`) stripped. Picked specifically because
it's a genuinely different hostname from Atomize's own identity
(`hexlet`), so `△ mesh ping` should actually exercise the SSH
reachability branch this time instead of self-identifying.

Impress with: `▲ xo impress mesh-node-hexpass.md --ring mesh-node`.
