---
Name: seed-segment-hexpass-commerce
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

# seed-segment-hexpass-commerce

Reseeds the `hexpass-commerce` segment and its 1 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `79c57930-2b99-481e-8861-0eae27a4bf09`.

```portal
▲ segment new hexpass-commerce hexpass-commerce
▲ segment gap add hexpass-commerce hpc-001 implementation 40 "Products and orders as Things: sync WP/Woo products to sapphire=product Things and orders to Things; price in topaz, settle checkout against Portal .coin economy."
```
