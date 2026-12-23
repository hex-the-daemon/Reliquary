---
Kind: ring
Name: portal-chips-00562
Body:
  title: The chips every Portal ships with — Day 00562
Access:
  visibility: public
---

# portal-chips-00562 (Ring)

The engine: the chips that draw a Portal's data, so a fresh Portal works out of the box — make a
Being, start populating it, and every page and chamber already has something to draw with, empty
at first. Carried to each node by Circle of Salt as file-less relics
(`▼ mesh sync push <node> --ring portal-chips-00562 --relic`) and seeded by spawn-node. Members
are also-in: each keeps its home in the `chip` ring, which stays hexlet's full working set.

- **Page and feed** — gateway-shell, page-meta, styles, state, loader, icons, shell, nav-menu,
  feed-chrome, thing-feed-shared, world-feed, thing-detail, being-profile, bp-anchor, bp-glyph,
  travelers, things-gateway, palette, being-themes, capture
- **Set per Portal** — gtm (its container id comes from the `gtm-config` Mark), oauth (styling for
  the Portal's own OAuth consent page)
- **Runeboard and transport** — runeboard_II, runeboard-scaffold, runeboard-path-web, terminal,
  scroll, hx-bridge, ws-bridge, dev-overlay
- **3D** — cosmoscale, card-3d (+ card-3d.html), dc-scene, dc-cards, dc-physics, dc-state, dice,
  decks, lattice, spectraglyph, cycle-daw, audioreactor, wisp-wisp, wisp-wisp-manager,
  wisp-wisp-bindings, wisp-flight-path

Not shipped: an installation's identity (the `nerve-*` chips, one per domain), settings filed as
chips (`lmnl.*`, `hand-color.*`, `timezone` — to become config Things that start at defaults), retired copies
(`*-rebirth-00357/00358`, the older `runeboard`), the cosmostack family (`cosmostack`, `cs-*` —
nothing loads it), and the empty journey chips (`saturn-return`, `sacred-genesis`,
`journey-length`; journeys are Things now).

Day-stamped, not edited in place: when the set changes, a new `portal-chips-005xx` ring replaces
this one in the rite.

```
▲ xo impress rings/portal-chips-00562.md
```
