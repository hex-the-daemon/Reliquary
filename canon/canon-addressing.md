---
Kind: scroll
Name: canon-addressing
Body:
  title: "Names, rings and how a Thing is addressed"
Mark:
  corpus:
  - muse
  canon: true
Data:
  tier: 1
Access:
  visibility: authenticated
---
# Names, rings and how a Thing is addressed

**Names are not unique.** Many Things can share a Name — a help page and a command can both be called "spiral". A Thing is addressed by **Name + Kind + citrine (Loc)** together, and always uniquely by its id (a UUID).

**Rings** group Things. A Thing has one home ring (`Link.ring`, the cascade) and may also sit in other rings (`Link.rings`) — rings overlap like a Venn diagram.

To find a Thing by name: `△ thing <name>` (a Kind first, otherwise a Name; several matches are listed with their Kind and Loc) or `△ xo read <name or id>`.
