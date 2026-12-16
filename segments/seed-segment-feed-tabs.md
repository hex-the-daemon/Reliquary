---
Name: seed-segment-feed-tabs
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

# seed-segment-feed-tabs

Reseeds the `feed-tabs` segment and its 3 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `7b3102ac-574f-4bed-a2fe-4e322b39f4e1`.

```portal
▲ segment new feed-tabs feed-tabs
▲ segment gap add feed-tabs ft-001 implementation 80 'Extract ONE ring-tab component into thing-feed-shared.js (fetch /api/things/rings, anchor at a named root ring, tabs + nested drill row, active-ancestor lighting). being-profile and world-feed both consume it; .bp-*/.wf-* tab DOM+CSS collapse to one. Tabs-only on public world feeds; folder tree stays being-page-only.'
▲ segment gap add feed-tabs ft-002 integration 30 'being-profile.js tab renderer swapped for the shared component; nested ring tabs keep identical behavior (regression: tab counts, drill, All).'
▲ segment gap add feed-tabs ft-003 implementation 20 'World tab config read from the world Thing (sapphire=world gem schema) instead of WORLD_CONFIG literal in world-feed.js — worlds declare their kinds/realms, chip reads them.'
```
