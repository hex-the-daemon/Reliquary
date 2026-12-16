---
Name: seed-segment-command-taxonomy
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

# seed-segment-command-taxonomy

Reseeds the `command-taxonomy` segment and its 13 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `637d9da6-e85d-4a1f-9b09-4ed13e3a48c8`.

```portal
▲ segment new command-taxonomy command-taxonomy
▲ segment gap add command-taxonomy being-session-alignment implementation 50 being-session-alignment
▲ segment gap add command-taxonomy cmd-pillars implementation 18992 cmd-pillars
▲ segment gap add command-taxonomy command-categories-as-rings implementation 40 command-categories-as-rings
▲ segment gap add command-taxonomy command-grammar-audit specification 30 command-grammar-audit
▲ segment gap add command-taxonomy command-grammar-torch documentation 40 command-grammar-torch
▲ segment gap add command-taxonomy ct-001 implementation 20 Define the forge/cast semantic split — forge creates new Things/structures, cast alters existing ones. Document canonical examples of each.
▲ segment gap add command-taxonomy ct-002 implementation 20 Move infrastructure commands to ▼ — daemon, gc, vacuum, backup, status, log-tail. ▼ = earth = maintenance/grounding tier.
▲ segment gap add command-taxonomy ct-003 implementation 20 Consolidate redundant subcommands — audit all ▲/△/▼ subcommands for overlap, propose merges (e.g., fid gap add vs fid add, card pull vs deck pull).
▲ segment gap add command-taxonomy ct-004 implementation 20 Update Rust command routing — split CommandKind::Forge into Forge + Cast, add Cast handler, update dispatch in commands/forge.rs and commands/cast.rs
▲ segment gap add command-taxonomy ct-005 implementation 20 Update init-terminal help/autocomplete for new taxonomy — ▲=forge/cast glyphs, ▼=infrastructure tier, △=query tier
▲ segment gap add command-taxonomy ctax-001 specification 50 "Air commands (△) currently hand-wire pretty-vs-JSON output as two separate function bodies per command (cmd_spiral/cmd_spiral_json, cmd_pulse_cosmic/cmd_pulse_json) — copy-pasted convention, not shared machinery. Subu has only the JSON form, no pretty renderer at all. Build a real compute-once-render-either-way wrapper in the command dispatcher: commands produce one canonical data structure, a shared layer chooses pretty-print vs JSON serialize (via a universal json flag/subcommand), instead of every command author hand-wiring both forms. Same class of problem as die-wisp-convergence one layer down — CLI output instead of 3D render."
▲ segment gap add command-taxonomy daemon-elemental-alignment implementation 50 daemon-elemental-alignment
▲ segment gap add command-taxonomy earth-realm-import implementation 60 earth-realm-import
```
