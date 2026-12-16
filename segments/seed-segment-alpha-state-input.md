---
Name: seed-segment-alpha-state-input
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

# seed-segment-alpha-state-input

Reseeds the `alpha-state-input` segment and its 18 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `90aa1a90-4f7f-4ab7-a2f3-f91561ec9c78`.

```portal
▲ segment new alpha-state-input alpha-state-input
▲ segment gap add alpha-state-input asi-001 implementation 20 State cycle engine — S-hold cycles Void→Air→Fire→Earth→Void. State persists. Key Wisp polyhedra + State Die + runeboard S cell all reflect current state.
▲ segment gap add alpha-state-input asi-002 implementation 20 Board arm mode — after S-hold completes cycle, ALL keys light up (chargeGlow on every wisp). Next alpha keypress enters that command space. Timeout returns to armed-but-idle.
▲ segment gap add alpha-state-input asi-003 implementation 20 Alpha command space registry — Thing per command space (sapphire=command-space). ruby defines L/M/R grid behavior per state. 19 defined spaces + 7 open slots.
▲ segment gap add alpha-state-input asi-004 implementation 20 Command space resolver — when alpha is pressed after arm, look up the command-space Thing for that letter + current state. Set active command space. Remap L/M/R grids.
▲ segment gap add alpha-state-input asi-005 implementation 20 L/M/R grid context switching — within a command space, each grid has a role. L=camera/look varies per space. M=object/manipulate varies. R=movement/walk varies. Defined in the command-space Thing.
▲ segment gap add alpha-state-input asi-006 implementation 20 Void state as default — Portal loads in Void. All grids do basic nav (L=orbit, M=nothing, R=walk). No command space active. Pure movement.
▲ segment gap add alpha-state-input asi-007 implementation 20 [R]oll command space — Air: observe roll stats. Fire: execute roll. Earth: record/save rolls. L/M/R resolve per state.
▲ segment gap add alpha-state-input asi-008 implementation 20 [D]ice command space — Air: inspect faces. Fire: smash/enter/fold. Earth: lock/save die state. L/M/R resolve per state.
▲ segment gap add alpha-state-input asi-009 implementation 20 [C]amera command space — Air: browse camera presets. Fire: adjust focal/DOF/filters. Earth: save camera position. L/M/R resolve per state.
▲ segment gap add alpha-state-input asi-010 implementation 20 [G]ems command space — Air: browse 3x3 gem face (L=gem nav!). Fire: edit gem values. Earth: save/export. L/M/R resolve per state.
▲ segment gap add alpha-state-input asi-011 implementation 20 Remaining 15 alpha spaces — B/H/I/L/M/N/O/S/T/U/V/W/X/Y/K each get a command-space Thing with L/M/R definitions per state.
▲ segment gap add alpha-state-input asi-012 implementation 20 Refactor handleWand — replace monolithic switch with command-space lookup. Wand key tap dispatches to active command space action, not hardcoded per-key logic.
▲ segment gap add alpha-state-input asi-013 implementation 20 Refactor handleNav + handleRunes — within a command space, nav and rune grids read their role from the active space definition instead of hardcoded orbit/walk.
▲ segment gap add alpha-state-input asi-014 implementation 20 Visual feedback — active command space shown on runeboard header, HUD label, and State Die. Alpha letter glows on Key Wisp polyhedra. State color tints the board.
▲ segment gap add alpha-state-input asi-015 implementation 20 TUI parity — Ctrl+S cycles state in terminal. State+alpha prefix routes commands. Same 104 command spaces available in text mode.
▲ segment gap add alpha-state-input asi-016 implementation 20 Dual Void — first Void (on load) = pure nav, no command spaces. Cycled Void (returned from Air→Fire→Earth) = experienced Void with command spaces unlocked. Track _hasCompletedCycle boolean.
▲ segment gap add alpha-state-input asi-017 implementation 20 Void command spaces — Void+D = spatial dice (pure physics). Void+C = raw camera (no filters). Void+R = pure roll (no stats). Void strips the elemental flavor — just the mechanics.
▲ segment gap add alpha-state-input asi-018 implementation 20 First Void membrane — on load, membrane keys (RTYFGHVBN) offer direct object manipulation without needing a command space. G-held = grip, F = rotate, V = fold. Immediate, no S needed.
```
