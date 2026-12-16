---
Kind: ring
Name: torch
---

# torch (Ring)

The prerequisite Ring every torch links `diamond.ring` to, so it can be
found by name and ignited (`get_sacred_document_by_name("torch", ...)`
joins on a Ring named exactly `"torch"`).

## Why this can't bootstrap itself

Impressing a torch does not create this Ring for you, and a torch's own
body can't create it either — you can't look a torch up by name to ignite
it until this Ring already exists. Chicken-and-egg, same shape as
`seed-genesis-crowns.md`'s own prerequisite note. This file is the fix:
a standalone artifact with nothing but the Ring itself, meant to be
impressed once, before anything else.

## Use

Once per fresh instance, before impressing or igniting any torch:

```
▲ xo impress torch-ring.md
```

No `--ring` flag — this file *is* the ring being created, not a Thing
that needs to be filed under one.
