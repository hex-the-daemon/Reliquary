---
Name: seed-segment-cube-deck-unification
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

# seed-segment-cube-deck-unification

Reseeds the `cube-deck-unification` segment and its 8 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `85b4b8d2-49bc-43cb-b323-bdbab4c6d9aa`.

```portal
▲ segment new cube-deck-unification cube-deck-unification
▲ segment gap add cube-deck-unification cdu-001 implementation 6 /api/worlds dual-read alias sapphire IN cube,deck so worlds API and 3D vessels keep working during the sapphire flip — must land before any world-ring migration. at_routes.rs:5114
▲ segment gap add cube-deck-unification cdu-002 implementation 60 Decouple the 6 card-ring cubes: migrate sapphire cube to deck, cube-face to card, diamond.cube to diamond.deck, add ruby.deck_type. 62 Things. Removes the hard face-to-cube binding so cards mix freely. No worlds dependency.
▲ segment gap add cube-deck-unification cdu-003 implementation 40 Repoint commands/card.rs find_cube and get_cube_faces and card roll to read deck/card and diamond.deck; card pull delegates to deck pull; roll becomes ordered card-by-index navigation.
▲ segment gap add cube-deck-unification cdu-004 implementation 30 Migrate the 4 world-ring cubes cosmostack/decks/dice to sapphire deck with deck_type world and dedupe the duplicate cosmostack cube. Gated behind cdu-001 alias.
▲ segment gap add cube-deck-unification cdu-005 implementation 8 Migrate stb in the dice ring to sapphire deck with deck_type dice; reconcile with the dice substrate model STB as sub-die of Continuum of Scales.
▲ segment gap add cube-deck-unification cdu-006 integration 50 Update Unreal vessel HX_CosmoStackActor and USD pipeline hexcube_to_usd to read sapphire deck, then drop the cube alias from /api/worlds. Final cutover.
▲ segment gap add cube-deck-unification cdu-007 implementation 20 Sweep remaining cube readers: at_routes.rs:6897 cube-face to card, and audit worlds.rs gaze.rs mesh.rs for sapphire cube references.
▲ segment gap add cube-deck-unification cdu-008 documentation 1 Write the GEMS Formula doc: deck equals die, card equals face, diamond.deck is soft membership not hard binding, any card mixes with any other; faces can dive into deeper decks/dice.
```
