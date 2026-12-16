---
Name: seed-segment-tui-state-key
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

# seed-segment-tui-state-key

Reseeds the `tui-state-key` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `106bcfc8-d3f9-42f5-bed1-7db58eb21b0b`.

```portal
▲ segment new tui-state-key tui-state-key
▲ segment gap add tui-state-key ts-001 implementation 20 State variable in TUI — add _element: Option<Element> to the REPL state. Enum: Air, Fire, Earth, Stateless.
▲ segment gap add tui-state-key ts-002 implementation 20 S key intercept in TUI input — detect bare S keypress (not part of a word). Cycle state. Show glyph in prompt.
▲ segment gap add tui-state-key ts-003 implementation 20 Prompt prefix from state — PS1 shows △/▲/▼/○ before the input. Air=default stem, Fire=forge, Earth=earth, Stateless=raw.
▲ segment gap add tui-state-key ts-004 implementation 20 Command routing from state — if state is fire, bare input X becomes ▲ X. If earth, becomes ▼ X. Air = △ X. Stateless = pass through raw.
▲ segment gap add tui-state-key ts-005 implementation 20 Persist state in being preferences — save current element to ruby.tui_state on the being Thing. Restore on next session.
▲ segment gap add tui-state-key ts-006 implementation 20 Sync state with Web Vessel — if both TUI and browser are connected, S-cycle in one propagates to the other via /ws/presence world_command.
```
