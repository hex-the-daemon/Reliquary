---
Name: seed-segment-torch-executor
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

# seed-segment-torch-executor

Reseeds the `torch-executor` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `daa060e9-d20e-4c65-9f8c-ab2dc6a96d38`.

```portal
▲ segment new torch-executor torch-executor
▲ segment gap add torch-executor torches-as-things--sync--torch-files-to- implementation 20 # Torches as Things ## Status: COMPLETE .torch.md files synced to database as Things on torch ring. ## Implementation - torch Ring Thing exists - Torch content in body field - gem_values includes execution metadata - /torch command reads from Things ## Gem Schema - onyx: torch name - sapphire: language (bash, python, etc) - executable: boolean
▲ segment gap add torch-executor te-001 implementation 40 "Moon-per-step feedback: execute_torch_body (mod.rs:4779) buffers all output and returns one CommandResult only when the whole torch finishes, so long rites (Circle of Salt per-node builds, ~17m each) are silent until done. Emit a step moon (step k/n + command + ok/fail) before/after each executable line so progress is observable live in the moon log and pulse. Rides the es-002 event bus once it lands."
▲ segment gap add torch-executor tex-001 implementation 20 tex-001
▲ segment gap add torch-executor tex-002 implementation 80 tex-002
▲ segment gap add torch-executor tex-003 implementation 40 tex-003
▲ segment gap add torch-executor tex-004 integration 30 tex-004
```
