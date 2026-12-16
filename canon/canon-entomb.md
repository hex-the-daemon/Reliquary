---
Kind: scroll
Name: canon-entomb
Body:
  title: "Entombing — retiring a Thing, reversibly"
Mark:
  corpus:
  - muse
  canon: true
Data:
  tier: 1
Access:
  visibility: authenticated
---
# Entombing — retiring a Thing, reversibly

**Entombing** retires a Thing without deleting it: its `Link.status` becomes `entombed`. An entombed Thing is **left out of every list and search** — `/api/things`, rings, `△ gem`, the Muse's context — but it is **still reachable by its id** and can be **restored** (resurrected) by clearing the status. Lists can include it on request (`?entombed=include`, or `?entombed=only` for the tomb view).

Entombing is how duplicates, retired commands and superseded agents are put away: reversible, never destructive.
