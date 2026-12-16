---
Kind: ring
Name: card
Body:
  title: "Cards"
Mark:
  order_by: path
Access:
  visibility: public
---

# card (Ring)

The home ring of every card — the 132 tarot and playing-card Things in `decks/` each
carry `ring: "card"`. On hexlet it sits inside the `deck` ring.

## Why it's its own relic

Impressing a deck page doesn't create this ring: each card block names `ring: card`,
and impress refuses a ring that doesn't exist yet (`Ring 'card' not found`). A fresh
node therefore needs this page impressed before any deck page.

## Use

```
▲ xo impress scrolls/card-ring.md
▲ xo impress decks/tarot/major-arcana.md      # then the decks
```
