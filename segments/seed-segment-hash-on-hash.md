---
Name: seed-segment-hash-on-hash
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

# seed-segment-hash-on-hash

Reseeds the `hash-on-hash` segment and its 3 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `6651f61e-1197-4418-9ab2-308c4cdeeeb0`.

```portal
▲ segment new hash-on-hash hash-on-hash
▲ segment gap add hash-on-hash hoh-001 specification 300 'CID-URL resolver spec. Define /cid/<topaz.cid> route: fetch Thing by content hash from gem_immutable.topaz.cid, gate on amethyst.visibility=public, return raw Thing payload (gem_values only, respecting amethyst.encryption). Read-only, no composition walking yet. Establishes the hash-address layer. Later gaps layer composition (walk child CIDs referenced in gem_values), citrine-path routing, inline chip-in-chip CID resolution during render. Depends on gcb-005 for CID location (gem_immutable.topaz.cid).'
▲ segment gap add hash-on-hash hoh-002 specification 400 'World-as-Thing chord-spec. Worlds today are only citrine values on chips — composition is emergent, no page Thing exists. Mint sapphire=world chord. Required gems: citrine.world=<slug> (unique path identifier), pearl.composition = ordered [chip_cid, ...] committing child chips by hash, topaz.cid (gem_immutable) = this world Thing own hash, amethyst.visibility = public|private. Triggers: when any chip with citrine.world=X changes, rebuild world Thing X composition array and recompute its CID. This elevates page from query-time assemblage to first-class Merkle node. Prerequisite for CID-pinned page URLs in hoh-001.'
▲ segment gap add hash-on-hash hoh-003 specification 350 'World-Cube composition formalization. Worlds are already Things — sapphire=cube tagged [world] (cosmostack, decks, dice, etc.). Composition is currently emergent: chips claim citrine.world=<slug>, no parent Thing stores the set. For hash-on-hash the world-Cube must commit its composition to its own CID. Add pearl.composition = ordered [chip_cid, ...] on each world-Cube, populated by DB trigger: when any chip changes and has citrine.world pointing at a world-Cube, rebuild that Cube pearl.composition from the sorted-by-topaz.load_order set of chips claiming it. Cube CID (gem_immutable.topaz.cid, post-gcb) then commits the whole page. Supersedes hoh-002 which wrongly proposed a new sapphire=world.'
```
