---
Name: seed-segment-gem-key-cow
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

# seed-segment-gem-key-cow

Reseeds the `gem-key-cow` segment and its 2 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `e13f7008-172e-477d-8b88-55e4272ec2cf`.

```portal
▲ segment new gem-key-cow gem-key-cow
▲ segment gap add gem-key-cow kc-001 specification 30 "Decide return type: Cow<'static, str> (zero-cost when cached) vs owned String (simpler). Audit ~all key() call sites — most expect &str, Cow::Borrowed should drop in clean."
▲ segment gap add gem-key-cow kc-002 implementation 40 "Switch Gem::key() return → Cow<'static, str>. Remove Box::leak from cache loader. Update any call sites that need .as_ref() / &*."
```
