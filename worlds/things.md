---
Kind: world
Name: things
Body:
  title: Things
Mark:
  feed:
    description: "Everything, from the top: the Grimoire, Primer and every other ring of HEXCRAFT."
    kinds: ['*']
    exclude: [gap, segment, command, command-history, snapshot, updated, moon, fingerprint, session, ring, deck, chip, flag, moment]
    hide_rings: ['^primordial-']
    render: text
    ring_tabs: true
Access:
  visibility: public
---

# things (world)

The things.<domain> world feed (ft-003, Day 00563): the server routes the subdomain here
because this world Thing carries a `Mark.feed`; the world-feed chip reads the same block
from the page (`window.WORLD_FEED_CONFIG`). Chamber worlds without a feed don't claim a
subdomain, and `▲ being new` refuses a feed world's name.

Every top-level ring — the Grimoire one designation among them, beside primer, muse-auguries… '*' = every kind minus the structural ones; primordial-* (the torches every Portal needs) is hidden (Hex, Day 00563).

```
▲ xo impress worlds/things.md
```
