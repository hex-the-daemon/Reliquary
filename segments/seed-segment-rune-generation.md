---
Name: seed-segment-rune-generation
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

# seed-segment-rune-generation

Reseeds the `rune-generation` segment and its 4 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `fa9fc9d8-2891-4f53-b1b7-90920a474bde`.

```portal
▲ segment new rune-generation rune-generation
▲ segment gap add rune-generation rg-001 implementation 80 Rune extraction algorithm: take a Face body and split into 50–100 char fragments preserving sentence boundaries where possible. Reuse the scroll-distillation DISTILL stage logic. Falls back to greedy windowing only when no sentence boundary is in range.
▲ segment gap add rune-generation rg-002 specification 80 Rune Thing schema: sapphire=rune, ruby=❴status, kind:"rune"❵, pearl=❴title, body❵, diamond=❴face: <face-thing-id>, kin: [<sibling rune ids>]❵, topaz=❴byte_weight, content_cid, ordinal❵. Define gem keys explicitly so the canon does not drift.
▲ segment gap add rune-generation rg-003 implementation 80 Add △ rune CLI command surface: list, view, sync, generate <face>. Mirror the △ scroll command shape. Wire to forge/commands and the registry.
▲ segment gap add rune-generation rg-004 integration 80 Display runes in the feed/card view: when a Face is opened in the web being page or 3D world, render its child runes as the content stream. Runes flow into the runeboard cells at face depth.
```
