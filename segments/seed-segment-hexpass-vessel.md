---
Name: seed-segment-hexpass-vessel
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

# seed-segment-hexpass-vessel

Reseeds the `hexpass-vessel` segment and its 2 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `52443f30-88a3-4da5-a81b-67f7b3378902`.

```portal
▲ segment new hexpass-vessel hexpass-vessel
▲ segment gap add hexpass-vessel hpv-001 specification 30 "Vessel bridge spec: map WP content types (post, page, product) to Thing gem schema (sapphire, pearl.body, citrine) and define the WP-plugin to Portal /api/things sync direction. Mirror Left Hand vessel mapping."
▲ segment gap add hexpass-vessel hpv-002 implementation 40 "Portal auth/SSO in the WP plugin: WP login defers to Portal being identity (token), so hexpass users are Portal beings. No separate WP user store."
```
