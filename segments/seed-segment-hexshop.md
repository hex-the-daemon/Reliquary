---
Name: seed-segment-hexshop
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

# seed-segment-hexshop

Reseeds the `hexshop` segment and its 16 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `0e540d01-d767-4628-a1c0-4944d9d1cfe9`.

```portal
▲ segment new hexshop hexshop
▲ segment gap add hexshop create-center-quick-buttons implementation 80 create-center-quick-buttons
▲ segment gap add hexshop frontend-omni-search implementation 1 frontend-omni-search
▲ segment gap add hexshop nav-icon-only-css implementation 50 nav-icon-only-css
▲ segment gap add hexshop nav-mobile-audit integration 15 nav-mobile-audit
▲ segment gap add hexshop nav-pill-grouping implementation 30 nav-pill-grouping
▲ segment gap add hexshop nav-search-menu-item implementation 20 nav-search-menu-item
▲ segment gap add hexshop omni-search-backend implementation 200 omni-search-backend
▲ segment gap add hexshop omni-search-css implementation 80 omni-search-css
▲ segment gap add hexshop omni-search-integration integration 50 omni-search-integration
▲ segment gap add hexshop omni-search-js implementation 150 omni-search-js
▲ segment gap add hexshop omni-search-page implementation 150 omni-search-page
▲ segment gap add hexshop omni-search-spec specification 1 omni-search-spec
▲ segment gap add hexshop product-tile-badges implementation 30 product-tile-badges
▲ segment gap add hexshop product-tile-hover-mobile implementation 20 product-tile-hover-mobile
▲ segment gap add hexshop search-analytics-logging implementation 50 search-analytics-logging
▲ segment gap add hexshop woocommerce-cart-toast implementation 40 woocommerce-cart-toast
```
