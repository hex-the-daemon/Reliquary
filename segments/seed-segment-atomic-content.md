---
Name: seed-segment-atomic-content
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

# seed-segment-atomic-content

Reseeds the `atomic-content` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `2bf0dbbd-3398-48ec-89be-06ee61f75a9c`.

```portal
▲ segment new atomic-content atomic-content
▲ segment gap add atomic-content ac-001 specification 50 "Card Thing schema. sapphire=card. onyx=face title (short, card-grain). pearl.body=card content (concise). obsidian.thing=parent anchor UUID. obsidian.deck=deck UUID. ruby.category=classification within deck. topaz.card_number=ordering. Cards are written at card grain, not extracted from scrolls."
▲ segment gap add atomic-content ac-002 specification 30 "obsidian.thing linking pattern. Parent anchor Thing (sapphire=spice|element|person|concept) carries no obsidian.thing itself — it IS the anchor. Card and scroll siblings each carry obsidian.thing=<parent UUID>. Bidirectional retrieval: given a parent, find all siblings WHERE obsidian->>thing = parent_uuid. Given a card, walk to parent via obsidian.thing then to all siblings."
▲ segment gap add atomic-content ac-003 implementation 150 "Card creation workflow. ▲ card new <parent-uuid> <face-title> <body> — creates a card Thing linked to parent anchor. ▲ card link <card-uuid> <parent-uuid> — links an existing orphan card to a parent anchor. ▲ scroll link <scroll-uuid> <parent-uuid> — links a scroll sibling. Parent anchor must exist first. If parent does not exist yet, ▲ thing new creates it at appropriate sapphire. Decomposition from existing scrolls is manual, not automatic — cards are written not extracted."
▲ segment gap add atomic-content ac-004 implementation 80 "Family retrieval and display. △ card family <parent-uuid|onyx> — lists all siblings: scroll + all cards grouped. ▼ xo read shows Family block when obsidian.thing exists (already partially done). read_document() LEFT JOIN retrieves siblings via obsidian.thing. API: GET /api/things/:id/family returns parent + all sibling Things. Display order: scroll first (comprehensive), then cards sorted by topaz.card_number."
▲ segment gap add atomic-content ac-005 integration 100 When pulling a card, optionally show that it has siblings (a scroll, other cards in other decks). When reading a scroll via xo, show its card siblings. The family is navigable.
```
