# Unbuilt commands

Command Things that have a help entry but no implementation behind them —
the Day 00544 command audit (hexlet · hexperiment · Ymir) found each one
answering **"Stem subcommand '…' not yet implemented"**.

They live here, not in `commands/`, so bring-up doesn't hand a fresh
Portal commands that only say they don't exist. Each page keeps its full
registry frontmatter, so building one is: implement it, move its floppy
back to `commands/` (or into its relic), impress.

| Command | Note |
|---|---|
| `△ asana` | Asana integration (the `▲ asana pull/push/sync` actions are unaudited) |
| `△ pillar`, `△ pillars`, `△ realms`, `△ spheres`, `△ tree` | hierarchy views (their `cmd_hierarchy_*` handlers don't exist) |
| `△ ssh` | SSH from the stem |

Existing nodes still hold these as command Things (hexlet, hexperiment,
Ymir); they keep answering "not yet implemented" there until entombed.

Retired Day 00545 rather than built: `△ fid`, `△ fid list`, `△ fid sync` (and `▲ fid`, `▲ fid assign`) — FID is the old name for a segment; `△ segment` / `▲ segment` do the work.
