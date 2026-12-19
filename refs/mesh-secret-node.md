---
Name: mesh-secret-node
Kind: secret-ref
Body:
  title: Per-node mesh secrets — how one Portal reaches a sovereign node over the mesh
  body: |
    A pointer, not a secret. Nodes that share a hearth's HEXCRAFT_MESH_SECRET need nothing.
    A sovereign node (spawn-node generates its own secret) is reached with ITS secret, kept in
    ~/.hexcraft/secrets/mesh-secret-<node> (chmod 600) on each hearth that pushes or pulls to it.
    Portal reads it with server::extractors::mesh_secret_for(node). Never put a value in this
    Thing, a floppy, or git.
Mark:
  file: ~/.hexcraft/secrets/mesh-secret-<node>
  env: HEXCRAFT_MESH_SECRET   # the shared fallback
  used_by:
  - ▼ mesh sync push <node>
  - ▼ mesh sync pull <node>
  - ▼ mesh sync push <node> --relic
  scope: the receiving node's own HEXCRAFT_MESH_SECRET, one file per sovereign node
  pattern: hearth-key   # same as ~/.hexcraft/secrets/veil-map
Access:
  visibility: private
---

# Per-node mesh secrets

The mesh authenticates every node-to-node write with `X-Mesh-Auth`. Most nodes on a hearth share
one secret. A node made by `spawn-node` is a stranger with its own. To push to it, the sender
needs that secret:

    mkdir -p ~/.hexcraft/secrets && chmod 700 ~/.hexcraft/secrets
    $EDITOR ~/.hexcraft/secrets/mesh-secret-<node> && chmod 600 ~/.hexcraft/secrets/mesh-secret-<node>

The file holds the node's secret alone. A file readable by group or others is refused, and the
sender falls back to the shared secret, which the sovereign node will refuse.
