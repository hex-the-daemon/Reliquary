---
Name: seed-segment-flags-as-things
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

# seed-segment-flags-as-things

Reseeds the `flags-as-things` segment and its 11 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `0734eb0b-d197-429a-a7cd-d41d96041e10`.

```portal
▲ segment new flags-as-things flags-as-things
▲ segment gap add flags-as-things command-flag-obsidian impl 30 Link command Things to flag Things via obsidian.flags
▲ segment gap add flags-as-things dns-discover-ignite impl 30 /mesh dns-discover: transmute --auto to -i ignite pattern
▲ segment gap add flags-as-things entomb-ignite impl 30 /entomb: require -i to actually delete/compress files
▲ segment gap add flags-as-things fid-list-realm-flags impl 30 /△ fid list: add realm flag support (-r, -l, -m)
▲ segment gap add flags-as-things fid-sync-ignite impl 30 /△ fid sync: remove --dry-run, require -i to persist changes
▲ segment gap add flags-as-things flag-db-resolver impl 30 db::get_flags_for_command(cmd_id) - query linked flags from Things
▲ segment gap add flags-as-things generic-flag-parser impl 30 Generic flag parser that resolves flags from Things at runtime
▲ segment gap add flags-as-things json-flag-thing impl 30 Create json flag Thing (-j, --json) for machine-readable output
▲ segment gap add flags-as-things quarantine-ignite impl 30 /quarantine mutations: require -i for state changes
▲ segment gap add flags-as-things scroll-realm-flags impl 30 /△ scroll list: add realm flag support (-r, -l, -m)
▲ segment gap add flags-as-things verbose-flag-thing impl 30 Create verbose flag Thing (-v, --verbose)
```
