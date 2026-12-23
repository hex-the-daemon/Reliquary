---
Kind: world
Name: grimoire
Body:
  description: "The Grimoire is the sacred prologue of HEXCRAFT—a living preamble that unveils its mythos, architecture, and divine intent. It’s where the journey begins, a place of orientation and initiation, offering seekers the first glimpse into the ritual lattice and guiding them toward deeper layers of the system."
Mark:
  icon: "books"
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

Its threshold identity (Day 00563) — Body.description, Mark.icon/button_label — is what a
domain's realm list (Link.realms, `world:grimoire`) says of it; it was a nerve chip's entry.

```
▲ xo impress worlds/grimoire.md
```
