---
Name: seed-segment-gem-name-cleanup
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

# seed-segment-gem-name-cleanup

Reseeds the `gem-name-cleanup` segment and its 4 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `a6bc1dd4-2d0a-4a57-a300-ed47919da0fa`.

```portal
▲ segment new gem-name-cleanup gem-name-cleanup
▲ segment gap add gem-name-cleanup gnc-defval implementation 5 "Update the Name gem-def Thing value onyx->morganite (def 9d4ed4b8) so get_gem_def('morganite') resolves and validated gem writes / FID creation work."
▲ segment gap add gem-name-cleanup gnc-deploy integration 15 "Commit the sweep, deploy, rebuild the hexperiment adjacent tree so its binary carries the fix too."
▲ segment gap add gem-name-cleanup gnc-frontend integration 30 "Key-agnostic morganite||onyx reads across 6 chips + world-loader; forge chips. (shipped earlier this session.)"
▲ segment gap add gem-name-cleanup gnc-sql-reads implementation 60 "Convert ~20 literal ->>'onyx'/->'pearl' SQL reads across siphon, mcp, auto_things, bsky_mappers, bluesky, stem, at_routes(x8), and the gems.rs loaders (gem-def/ring/hearth/config-chip) to Gem::Name.key()/Gem::Body.key()."
```
