---
Name: seed-segment-cube-cards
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

# seed-segment-cube-cards

Reseeds the `cube-cards` segment and its 15 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `3efb17e5-6863-445a-9f97-1cf3b0a8f675`.

```portal
▲ segment new cube-cards cube-cards
▲ segment gap add cube-cards cc-001 specification 50 Define 12-face schema — gem-to-face mapping for rhombic dodecahedron
▲ segment gap add cube-cards cc-002 specification 30 Write pull→roll spec — pull from deck, roll to view faces, card moon emission
▲ segment gap add cube-cards cc-003 implementation 40 Create cube-card ring + config Thing
▲ segment gap add cube-cards cc-004 implementation 100 Build card pull command — △ card pull <deck> [random|N]
▲ segment gap add cube-cards cc-005 implementation 80 Build card roll command — △ card roll [face|next|all]
▲ segment gap add cube-cards cc-006 implementation 200 Terminal renderer — face display with [N/M] indicator and nav hints
▲ segment gap add cube-cards cc-007 implementation 120 Web Vessel cube renderer — deferred until world-loading architecture exists
▲ segment gap add cube-cards cc-008 implementation 80 Card moon emission — pull events recorded as moons with ruby.details
▲ segment gap add cube-cards cc-009 integration 150 Integrate with atomic-content families — face 12 shows obsidian.thing siblings
▲ segment gap add cube-cards cc-010 documentation 40 Spec document — write formal cube-card pillar spec to pearl.body
▲ segment gap add cube-cards cc-011 implementation 60 Scale-index — Continuum cube as root topology, bidirectional face→Things wiring
▲ segment gap add cube-cards cc-012 implementation 40 Dual-sort — manual (ruby.category→face) vs metric (topaz magnitude→face), surface disagreements
▲ segment gap add cube-cards cc-013 implementation 100 Scroll→cube converter — count ## sections, extract face-Things, map ruby/topaz/obsidian from content
▲ segment gap add cube-cards cc-014 implementation 60 Deprecate source scrolls after cube conversion — mark sapphire=scroll-archived, preserve obsidian link to cube
▲ segment gap add cube-cards cc-015 implementation 50 Bind cube-card decks to Grimoire paths — obsidian.grimoire links cubes back to source citrine.path
```
