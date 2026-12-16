---
Name: seed-segment-deploy-rite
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

# seed-segment-deploy-rite

Reseeds the `deploy-rite` segment and its 4 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `fe0d6801-fd87-4b03-8cf7-056b499d27df`.

```portal
▲ segment new deploy-rite deploy-rite
▲ segment gap add deploy-rite cos-001 implementation 30 Torch executor recognizes bare elemental-glyph command lines (▲ ▼ △ etc.) as executable — no leading slash, no torch fence — mirroring how hx parses glyphs in the terminal. Today it requires /command lines or torch-fenced blocks.
▲ segment gap add deploy-rite cos-002 implementation 20 Fail-fast: halt torch execution on the first command that returns Error, report the failed step, and do NOT run subsequent lines — so a failed mesh deploy never lets chronicle witness a day that did not ship.
▲ segment gap add deploy-rite cos-003 documentation 1 Document the Circle of Salt rite and torch authoring: bare glyph lines, ❴param❵ substitution (msg=), fail-fast semantics. Relate to the hand-done Circle of Salt card.
▲ segment gap add deploy-rite cos-004 implementation 20 Param substitution regression: cos-001 routed fence-free torches through cmd_torch_ignite/execute_torch_body which do NOT substitute ❴param❵ (only the legacy fenced path did). Thread params through and substitute before execution so ❴msg❵ works. Maiden voyage committed with literal message ❴msg❵.
```
