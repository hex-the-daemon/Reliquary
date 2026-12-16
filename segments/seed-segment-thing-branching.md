---
Name: seed-segment-thing-branching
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

# seed-segment-thing-branching

Reseeds the `thing-branching` segment and its 8 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `0c3a7756-3814-4508-9fb9-5a6b8bb4d031`.

```portal
▲ segment new thing-branching thing-branching
▲ segment gap add thing-branching tb-001 specification 10 "Candidate Thing model — a candidate is a Thing with obsidian.branch_of pointing to the parent Thing, ruby.branch_name for identity, ruby.branch_status (candidate, live, archived). The parent Thing has obsidian.live_branch pointing to the active candidate UUID."
▲ segment gap add thing-branching tb-002 specification 10 "Branch history — each edit to a candidate creates a moon witnessing the change. Candidate accumulates edit moons. △ thing history <name> shows edits across all branches chronologically."
▲ segment gap add thing-branching tb-003 implementation 30 "Branch commands — ▲ thing branch <name> <branch> creates a candidate. ▲ thing promote <name> <branch> sets live. △ thing branches <name> lists candidates with status. △ thing diff <name> <a> <b> diffs two candidates."
▲ segment gap add thing-branching tb-004 implementation 20 "Boot protection — Things in the boot ring cannot have gem_values edited directly. Edits route to the live candidate. New candidate required for experimental changes. Promote-before-deploy ensures binary reads intentional state."
▲ segment gap add thing-branching tb-005 implementation 20 "Chip convergence — existing chip snapshots become branch candidates. snapshot-init-cosmostack-* Things get obsidian.branch_of pointing to init-cosmostack. The snapshot system IS the branching system, just for chips first."
▲ segment gap add thing-branching tb-006 specification 15 "Ring as composition manifest — a Ring is a pinned set of Thing candidates. Fork a Ring to create a new composition with mostly the same members but specific swaps. obsidian.members is an array of ❴thing_id, candidate_id❵ pairs. Promoting a Ring means all its pinned candidates become live simultaneously."
▲ segment gap add thing-branching tb-007 implementation 25 "Ring fork + swap — ▲ ring fork <ring> <new-name> creates a new Ring with the same member pins. ▲ ring swap <ring> <thing> <candidate> replaces one pin. △ ring diff <a> <b> shows which members differ between two Ring compositions."
▲ segment gap add thing-branching tb-008 implementation 20 "Atomic Ring promotion — ▲ ring promote <ring> swaps all pinned candidates to live in one transaction. The binary reload sees a consistent set — never half-old half-new. Moon witnesses the composition change with full manifest diff."
```
