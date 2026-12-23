---
Kind: "site-meta"
Name: "hexcraft.dev"
Body:
  title: "Hexcraft"
  description: "The live domain for the sacred, ritual world of HEXCRAFT."
Mark:
  theme_color: "#3E3E3E"
  twitter_card: "summary"
  cartography_label: "HEXCRAFT REALMS"
  icon: "triangle"
Link:
  crown: "a15e2131-cea3-41d4-abc2-113f9c7ab885"
  realms:
    - label: "Sacred"
      things:
        - label: "HEXCRAFT"
          ref: "site-meta:hexcraft.dev"
        - label: "Gnosis"
          ref: "world:gnosis"
        - label: "SubuGlass"
          ref: "site-meta:subuglass.hexcraft.dev"
    - label: "Ritual"
      things:
        - label: "Ritual Hands"
          ref: "site-meta:ritual-hands.hexcraft.dev"
        - label: "Grimoire"
          ref: "world:grimoire"
        - label: "Hexicon"
          ref: "world:hexicon"
        - label: "Spectraglyph"
          ref: "world:spectraglyph"
    - label: "Hexified"
      things:
        - label: "Hex"
          ref: "being:hex"
        - label: "Lumen"
          ref: "being:lumen"
        - label: "Portal"
          ref: "being:portal"
    - label: "Coin"
      things:
        - label: "Crash N Mortar"
          ref: "site-meta:crash-n-mortar.hexcraft.dev"
        - label: "Store"
          ref: "site-meta:store.hexcraft.dev"
Access:
  visibility: "public"
---

# hexcraft.dev (domain)

A domain Thing (Day 00563): the host's threshold — what gateway-shell shows at it and what a
realm list says of it — lives on this Thing instead of a `nerve-<label>` JSON chip:
Body title/description, Mark icon/button_label/redirect, Data redirect_delay, Link
redirect_to (a `kind:name` ref or a URL) and realms. `/api/domains/<host>` reads it.

The live apex: gateway-shell + this Thing. Its realm list names worlds and Beings by name
(`world:gnosis` opens at gnosis.hexcraft.dev) and other domains by host. It was the
`nerve-hexcraft` chip plus this site-meta Thing, joined only by spelling; now one.
An unknown `<x>.hexcraft.dev` shows this threshold.

```
▲ xo impress domains/hexcraft.dev.md
```
