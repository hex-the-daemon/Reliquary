---
Kind: torch
Name: seed-gem-definitions
Mark:
  rerun: halts
  rerun_note: "▲ thing new — second run stops at the first existing ring/definition."
---

# Seed Gem Definitions

Genesis: Day 432 -- proves Torches can generate foundational Things end
to end, not just describe them. Without these, every ▲ gem write on a
fresh instance is unvalidated (crippled, not broken -- see
validate_gem_from_def's graceful fallback) until this runs. Mutability
is left unset on purpose -- load_gem_definitions() already falls back
to each slot's compiled default (GemKind::default_mutability()) when a
definition's own mutability field is blank, so setting it here would
just be repeating logic that already exists correctly elsewhere.

Impress with: ▲ xo impress seed-gem-definitions.md --ring torch
(resolves the "torch" Ring by name -- its id differs per instance, so it
can never be hardcoded here. The Ring itself must already exist: run
▲ thing new ring torch once per instance before impressing this.)

```portal
▲ thing new ring gem
▲ thing new gem onyx
▲ thing new gem sapphire
▲ thing new gem pearl
▲ thing new gem ruby
▲ thing new gem topaz
▲ thing new gem citrine
▲ thing new gem emerald
▲ thing new gem amethyst
▲ thing new gem diamond
```
