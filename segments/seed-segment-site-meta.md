---
Name: seed-segment-site-meta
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

# seed-segment-site-meta

Reseeds the `site-meta` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `3baeef7e-bd71-4d03-b665-d06bdbefa162`.

```portal
▲ segment new site-meta site-meta
▲ segment gap add site-meta sm-001 specification 1 "site-meta Thing schema. Gem structure: onyx=domain (e.g. cocotrix.stream), sapphire=site-meta, pearl.title (og:title), pearl.description (og:description), pearl.image (og:image URL), ruby.twitter_card (summary/summary_large_image/player), ruby.theme_color. One Thing per domain."
▲ segment gap add site-meta sm-002 implementation 80 "Portal meta resolver. fn resolve_site_meta(host: &str) -> Option<SiteMetaRow>: strips subdomain to apex domain, queries sapphire=site-meta Thing by onyx=host. Returns struct with title, description, image, twitter_card. Called from serve_chip_by_name, serve_being_page, and the gateway shell."
▲ segment gap add site-meta sm-003 implementation 60 "Inject meta into chip serving. serve_chip_by_name receives host, calls resolve_site_meta, prepends OG tags into chip HTML response before </head>. Chips remain pure HTML — meta is layered in at serve time, not baked into the chip body."
▲ segment gap add site-meta sm-004 implementation 40 "Inject meta into being page. serve_being_page already receives host. Call resolve_site_meta(host) and add OG tags to <head>. Falls back to being name + hexcraft defaults if no site-meta Thing exists."
▲ segment gap add site-meta sm-005 integration 20 "Seed site-meta Things for existing domains: hexcraft.dev, hexperiment.dev, cocotrix.stream. Minimal values for now — title and theme_color. Image and description filled in per-domain as content develops."
```
