---
Name: seed-segment-git-mesh-integration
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

# seed-segment-git-mesh-integration

Reseeds the `git-mesh-integration` segment and its 7 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `887f4ea2-753e-4eef-a7bb-f48546c34fb4`.

```portal
▲ segment new git-mesh-integration git-mesh-integration
▲ segment gap add git-mesh-integration git-chronicle implementation 200 git-chronicle
▲ segment gap add git-mesh-integration gmi-001 specification 15 "Add ruby.repo_paths gem field to mesh node Things. Each node stores array of absolute repo paths to monitor."
▲ segment gap add git-mesh-integration gmi-002 implementation 30 "Implement cmd_mesh_repo_status in mesh.rs. SSH into each reachable node, run git log/status on repo_paths, return table: node | branch | HEAD | dirty | ahead/behind."
▲ segment gap add git-mesh-integration gmi-003 implementation 30 "Implement cmd_mesh_repo_pull in mesh.rs. SSH into nodes, stash if dirty, git pull, stash pop. Report per-node success/conflict/stash. Wire as forge command."
▲ segment gap add git-mesh-integration gmi-004 implementation 30 "Register mesh repo subcommands in stem.rs and forge.rs. Add help text to mesh help output. Wire routing for observation and transformation."
▲ segment gap add git-mesh-integration gmi-005 integration 40 "Post-push hook broadcasts pull to mesh nodes via Portal event. Moon logs each sync for audit trail. Phase 3 stretch goal after manual commands work."
▲ segment gap add git-mesh-integration gmi-test implementation 30 "Test gap to verify the sapphire bug fix works end to end"
```
