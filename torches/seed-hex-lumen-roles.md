---
Kind: torch
Name: seed-hex-lumen-roles
Mark:
  rerun: spell
  rerun_note: "Only ▲ gem sets (idempotent). Also seeded at boot by migration 013."
---

# Seed Hex/Lumen primary_role

The actual privilege check (cmd_forge, forge/mod.rs) reads ruby.primary_role
on the Being Thing via ForgePrivilege::from_role -- NOT diamond.crown (that's
a separate, cosmetic linkage; 012_seed_hex_lumen_beings.sql set crown but
never touched primary_role). Without this field, primary_role falls through
to the legacy 'wanderer' default (db/bootstrap.rs), which maps to
ForgePrivilege::None -- "Insufficient privilege... Need Scribe crown or
higher." even for a session that legitimately resolves to Hex/Lumen.

`△ being aware <token>` showing "Role: god" for Hex comes from a DIFFERENT,
separate code path (being.sacred_relationship at login) that doesn't read
this field either -- that's why the display looked right while the actual
forge-privilege check still failed.

Idempotent -- safe to re-ignite on any instance (Atomize, Vacuum, hexlet
once promoted) without side effects beyond re-setting the same value.

Impress with: ▲ xo impress seed-hex-lumen-roles.md --ring torch
Then run:     ▲ torch seed-hex-lumen-roles -i
              (or: ▲ seed-hex-lumen-roles.torch -i)

```portal
▲ gem 1774a1fd-5aa4-4100-a882-dc9623f52e2a ruby.primary_role god
▲ gem 7a94cb87-410e-48b0-9c2f-c4761c75d83c ruby.primary_role daemon
```
