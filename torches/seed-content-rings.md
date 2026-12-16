---
Kind: torch
Name: seed-content-rings
Mark:
  rerun: halts
  rerun_note: "▲ thing new ring chip — second run stops: already exists."
---

# Seed Content Rings

Companion to seed-gem-definitions -- creates the Rings that extracted
content needs to exist BEFORE `▲ xo impress <file> --ring <name>` can
resolve --ring by name. Without this, --ring silently fails to resolve
(no error), the file's OWN baked-in diamond.ring (from the source
instance) passes through unchanged, and imported content lands
ring-orphaned -- invisible to ring-membership lookups until someone
manually relinks it. Discovered Day 435 importing hexlet's chip Ring
into a freshly-reborn Atomize.

Impress with: ▲ xo impress seed-content-rings.md --ring torch
Run before impressing any extracted ring content.

NOTE: frontmatter keys here are literal, live gem labels (parse_frontmatter_file
stores verbatim, no translation) -- use "onyx", the compiled DEFAULT key for
the Name slot (forge/gems.rs Gem::Name::default_key). "morganite" is only
live on hexlet, where ▲ gem rename has actually run and been cached in
gem-slot Things -- writing it here would land as an orphaned raw field on
any fresh instance (confirmed Day 439 tearing down Vacuum: exactly this
happened, silently, until `▲ torch <name> -i` came back "not found").

```portal
▲ thing new ring chip
```
