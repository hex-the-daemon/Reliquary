# Tarot — suit relics

The 78 cards live in **5 relics**, one per suit, each a single page: the suit's deck Thing as the
page, every card as a ```thing block. Impressing a relic upserts the deck and its cards by address
and links them both ways; `▼ extract relic "<deck>" <dir>` writes it back from the live node.

| Relic | Deck | Cards |
|---|---|---|
| [major-arcana.md](major-arcana.md) | Major Arcana | 22 |
| [wands.md](wands.md) | ❀ Wands | 14 |
| [cups.md](cups.md) | ☕ Cups | 14 |
| [swords.md](swords.md) | ⚔ Swords | 14 |
| [pentacles.md](pentacles.md) | ⭐ Pentacles | 14 |

```hx
▲ xo impress floppies/decks/tarot/swords.md      # the deck + its 14 cards
▼ extract relic "⚔ Swords" floppies/decks/tarot/   # the same file back
```
Note: a relic carries every gem (the 3D layout in Loc/Time too) — impress matches by Name + Kind + Loc
and replaces, so a trimmed relic would duplicate or erase. Edit, then extract; don't hand-trim.
