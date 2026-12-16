---
Name: seed-segment-mesh-repo-paths
Kind: torch
Loc:
  world:
  - all
Access:
  visibility: public
Link:
  amulet:
  - 0b67eea6-7b9d-4cfa-8dda-7e80a4332b30
Mark:
  rerun: duplicates
  rerun_note: "▲ segment new / gap add do not check for existing — a second run creates a duplicate segment and every gap again (verified on vacuum Day 00543). Ignite once per instance."
---

# seed-segment-mesh-repo-paths

Reseeds the `mesh-repo-paths` segment and its 1 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `87a8797c-e44c-40dc-b0a6-f6232db4429c`.

```portal
▲ segment new mesh-repo-paths mesh-repo-paths
▲ segment gap add mesh-repo-paths no-repo-paths-error implementation 40 "hexlet: hexlet:/path/to/drive/Sacred-Lab is a live node-index Thing with citrine.repo_paths correctly set, yet both mesh repo commit and mesh repo push fail with No repo_paths for this node when invoked remotely via HX_TOKEN over hx CLI. The Circle of Salt torch reported its mesh deploy sub-step as a green checkmark but its implicit git add -A plus commit silently no-op-ed -- same commit hash, same dirty files, before and after a full torch run. Worked around by hand: git add -A / commit / push on hexlet plus pull on hexpass, hexperiment, rabeagle. Root cause unconfirmed -- node-identity resolution likely picks a different node context over a remote HX_TOKEN session than locally, even though the live node Thing (sapphire=live, onyx=hexlet, id 7b675728-079d-4803-8cec-5fab625dba5f) has repo_paths set. Needs: trace the lookup path these three commands use to resolve this node, and make the torch deploy step fail loudly instead of reporting success when its own commit does nothing.
```
