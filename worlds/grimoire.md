---
Kind: world
Name: grimoire
Mark:
  feed:
    description: "Scrolls, chronicles and mystical decks — the grimoire world of HEXCRAFT."
    kinds: [scroll, chronicle, card, deck]
    realms: [grimoire]
    render: text
    ring_tabs: true
Access:
  visibility: public
---

# grimoire (world)

The grimoire.<domain> world feed (ft-003, Day 00563): the server routes the subdomain here
because this world Thing carries a `Mark.feed`; the world-feed chip reads the same block
from the page (`window.WORLD_FEED_CONFIG`). Chamber worlds without a feed don't claim a
subdomain, and `▲ being new` refuses a feed world's name.

Also the Runeboard's Grimoire chamber: this page adds only Mark.feed; impress merges it, the chamber's own gems stay.

```
▲ xo impress worlds/grimoire.md
```
