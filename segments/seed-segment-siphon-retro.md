---
Name: seed-segment-siphon-retro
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

# seed-segment-siphon-retro

Reseeds the `siphon-retro` segment and its 3 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `112ecb5c-a07e-4621-942a-8b6a3045f2a5`.

```portal
▲ segment new siphon-retro siphon-retro
▲ segment gap add siphon-retro batch-sizing impl 20 Implemented in siphon::apply_rule_batch (server/siphon.rs) — each rule processes in 1000-row batches via CTE-bounded UPDATE (WITH targets AS SELECT...LIMIT 1000). Loop continues until a batch returns <1000 rows. Avoids row-level lock contention on the 99k-Things table. Per-rule progress logged.
▲ segment gap add siphon-retro bootstrap-flag spec 15 Decision: opt-in via PORTAL_SIPHON_BOOTSTRAP env var. Default OFF so production daemon restarts never trigger a 99k-row UPDATE accidentally. Bootstrap is a separate tokio::spawn from the live worker — must explicitly set BOTH env vars (PORTAL_SIPHON_WORKER + PORTAL_SIPHON_BOOTSTRAP) to retro-pass on startup. Implemented in siphon::bootstrap_retro() which iterates registered rules and processes each in 1000-row batches (matches batch-sizing gap).
▲ segment gap add siphon-retro bulk-apply-command impl 40 Implemented as `△ siphon apply-rules` subcommand at commands/compress.rs cmd_stem_siphon. Routes through the same crate::server::siphon::bootstrap_retro() function used by PORTAL_SIPHON_BOOTSTRAP at server start — single source of truth for the retro pass. Loads all active rules from siphon_rules registry and runs each one in 1000-row batches. Per-rule counts emitted to daemon log.
```
