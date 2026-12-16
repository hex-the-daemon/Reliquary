---
Name: node
Kind: mesh
Body:
  title: Portal node
Mark:
  template: true
  kind: node
  realm: portal
  status: online
  build_mode: cargo
  proto_boot: true
  domains: []
Loc:
  network: tailscale
Access:
  visibility: private
---

# Mesh-node template

One row per Portal node in the registry (`mesh-node` ring). Impress with
`--name` and `--set` — spawn-node does:

```
▲ xo impress scrolls/mesh-nodes/node.md --ring mesh-node --name ymir \
   --set Loc.host=100.64.0.1 --set Loc.port=3337 --set Loc.ssh_host=hexlet \
   --set 'Loc.repo_paths=["/path/to/drive/Ymir"]' \
   --set 'Mark.domains=["ymir.example","*.ymir.example"]' --set Mark.hearth=hexlet
```

`Mark.domains` is what the node serves (its Being subdomains spawn under
the wildcard); `Mark.hearth` is the machine it runs on.
