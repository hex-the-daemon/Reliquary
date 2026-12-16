---
Kind: ring
Name: mesh-node
---

# mesh-node (Ring)

The node registry: every Portal node this instance knows — its own row
included — is a member, and `Mark.domains` on a node's row is what that
node serves (`db::get_hearth_domains`, by ring name `mesh-node`). A fresh
Portal has no registry; spawn-node impresses this ring before its rows.

```
▲ xo impress mesh-node-ring.md
```
