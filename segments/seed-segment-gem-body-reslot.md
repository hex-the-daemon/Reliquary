---
Name: seed-segment-gem-body-reslot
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

# seed-segment-gem-body-reslot

Reseeds the `gem-body-reslot` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `22fd9f15-b8e9-4e8a-921b-5e63cf6c9c86`.

```portal
▲ segment new gem-body-reslot gem-body-reslot
▲ segment gap add gem-body-reslot gbr-bootstrap implementation 80 "Tier0: make build_gem_chain_map + load_gem_definitions/ring/hearth/config-chip loaders bootstrap-robust - fetch the 9 gem-slot Things by deterministic gem_slot_uuid, derive slot from UUID reverse-map (not pearl.slot), read chain from stable Link key with live+default fallback. The blocker: today loaders read pearl via default_key, so renaming Body empties them on next boot."
▲ segment gap add gem-body-reslot gbr-defval implementation 5 "Update the Body gem-def Thing name VALUE pearl->turquoise (def 6ab78906). Bulk rename moves keys not the def identity value, so validation rejects the new label until this row is updated (learned from gem-name-cleanup)."
▲ segment gap add gem-body-reslot gbr-execute integration 20 "Tier4: run bulk rename Body->turquoise (data+chain+index+cache), restart pm2 AND reboot-verify labels survive (proves Tier0), forge chips; hexlet first then DB_NAME=hexperiment."
▲ segment gap add gem-body-reslot gbr-frontend integration 50 "Tier3: key-agnostic pearl.title/body/cid across 5 chips (turquoise||pearl), then forge. VERIFY pearl.cid (content addressing) survives - higher stakes than display labels."
▲ segment gap add gem-body-reslot gbr-rust-reads implementation 30 "Tier1: route remaining literal ->'pearl' Body reads through Gem::Body.key() (gem.get_str('pearl') helpers gems.rs ~1817/2284/2389). Most SQL pearl reads already converted in gem-name-cleanup sweep."
▲ segment gap add gem-body-reslot gbr-trigger implementation 40 "Tier2: make moon_witness_update Body-key-agnostic - the 5 hardcoded 'pearl' (Name-resolver subquery + moon's own pearl structure) must resolve the current Body key via gem-slot UUID lookup."
```
