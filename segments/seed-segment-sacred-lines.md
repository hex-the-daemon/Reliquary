---
Name: seed-segment-sacred-lines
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

# seed-segment-sacred-lines

Reseeds the `sacred-lines` segment and its 9 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `4274a403-9bad-4d0a-be01-f50807bf2bed`.

```portal
▲ segment new sacred-lines sacred-lines
▲ segment gap add sacred-lines sl-001 implementation 20 Unified Line primitive — class SacredLine ❴ from, to, style, speed, visibility, highlight, color ❵. Replaces separate ring-line, smash-line, wisp-flight, fold-hinge code paths.
▲ segment gap add sacred-lines sl-002 implementation 20 Line style catalog — straight, bezier-high, bezier-low, bee-oscillate. Controlled by ruby.line_style on the connecting Thing or a global preference.
▲ segment gap add sacred-lines sl-003 implementation 20 Speed catalog — softball (slow lerp 0.02), baseball (fast lerp 0.15), instant (no animation). Wisp flights + card emerge use the same speed system.
▲ segment gap add sacred-lines sl-004 implementation 20 Visibility modes — always-visible, on-hover (show when wisp or cursor near), hidden (data-only, no render). Toggle via K context action or State+B tint.
▲ segment gap add sacred-lines sl-005 implementation 20 Color modes — inherit (Thing Box color), elemental (state tint), custom (ruby.line_color). Color pulses along the line from source to target.
▲ segment gap add sacred-lines sl-006 implementation 20 Replace ring parent lines with SacredLine — parent-to-child connections use the new primitive with configurable style.
▲ segment gap add sacred-lines sl-007 implementation 20 Replace wisp flight with SacredLine — faceWisp.flightPath becomes a SacredLine between current position and target.
▲ segment gap add sacred-lines sl-008 implementation 20 Replace fold hinges with SacredLine — the edges between net faces during fold/unfold are SacredLines with zero speed (static).
▲ segment gap add sacred-lines sl-009 implementation 20 Persistent line settings — save preferred line style/speed/visibility per Being in ruby.line_prefs. Load on boot.
```
