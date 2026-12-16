---
Name: seed-segment-terminal-capture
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

# seed-segment-terminal-capture

Reseeds the `terminal-capture` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `95e873fa-f943-4139-8dd9-de955dd06853`.

```portal
▲ segment new terminal-capture terminal-capture
▲ segment gap add terminal-capture tc-001 specification 100 "Shell hook layer — zsh preexec/precmd hooks to intercept command lifecycle: capture command string and cwd on execution, exit code and duration on completion"
▲ segment gap add terminal-capture tc-002 specification 80 "Event model — command, cwd, exit_code, duration_ms, timestamp; ephemeral stream while typing, committed record on Enter"
▲ segment gap add terminal-capture tc-003 specification 60 "Moon emitter — fire a moon on command commit with event payload; moon becomes the durable record in Portal's event stream"
▲ segment gap add terminal-capture tc-004 specification 120 "Thing creation — from moon payload, create a Thing with gems: ruby=command-type, citrine=cwd, topaz=duration_ms/exit_code"
▲ segment gap add terminal-capture tc-005 specification 50 "Muse feed — surface last N commands and cwd history as ambient context for Muse without requiring explicit query"
```
