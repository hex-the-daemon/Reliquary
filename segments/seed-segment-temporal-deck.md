---
Name: seed-segment-temporal-deck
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

# seed-segment-temporal-deck

Reseeds the `temporal-deck` segment and its 21 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `390c3dcf-e0ed-428e-9c14-385ad0de472e`.

```portal
▲ segment new temporal-deck temporal-deck
▲ segment gap add temporal-deck actual-deck implementation 100 actual-deck
▲ segment gap add temporal-deck alignment-analysis implementation 30 alignment-analysis
▲ segment gap add temporal-deck cards-as-things implementation 200 cards-as-things
▲ segment gap add temporal-deck cycle-deck specification 1 cycle-deck
▲ segment gap add temporal-deck dc-001 specification 1 Traditional Tarot as the first Deck Thing. onyx=Traditional Tarot, sapphire=deck, pearl.title=description, ruby.deck_type=tarot/oracle/custom, topaz.card_count=78, obsidian.ring=deck ring def. This becomes the universal collection pattern for all structured knowledge.
▲ segment gap add temporal-deck dc-002 specification 1 Change all 78 card Things from sapphire=major-arcana/minor-arcana to sapphire=card. The arcana_type field already exists in ruby. Two sapphires for one concept violates gem-ontology. Update deck/mod.rs queries to match sapphire=card.
▲ segment gap add temporal-deck dc-003 implementation 50 Move card_number and ternary_value from ruby to topaz for all 78 cards. Per gem spec: topaz = HOW MUCH (measurements, ALL numeric). ternary_glyph stays in ruby (classification string). Update deck/mod.rs thing_to_card() to read from topaz.
▲ segment gap add temporal-deck dc-004 implementation 100 Currently pearl.title = pearl.body = upright meaning on all 78 cards. pearl.title should be the card display name (same as onyx or name_greek). pearl.body should be the upright meaning (short description). Fix in DB migration and update forge_card().
▲ segment gap add temporal-deck dc-005 implementation 30 A ring definition for Deck Things parallel to the existing card ring. Defines the gem_schema for decks: ruby.deck_type (tarot/oracle/hexcraft/custom), ruby.element_system, topaz.card_count. Cards link via obsidian.deck → Deck UUID.
▲ segment gap add temporal-deck dc-006 implementation 80 Replace hardcoded Deck struct and list_decks() with DB queries. DeckOracle should query sapphire=deck Things. Implement forge_deck() and forge_card() using Thing creation. Pull should resolve deck by obsidian link. Remove phantom Traditional Tarot hardcode.
▲ segment gap add temporal-deck dc-007 implementation 40 After Deck Thing exists, add obsidian.deck = <deck-uuid> to all 78 tarot cards. obsidian.ring stays pointing to the card ring definition. obsidian.deck is the collection membership link. This is the pattern for all future Deck→Card relationships.
▲ segment gap add temporal-deck dc-008 implementation 60 First extrapolation of Deck→Card pattern to Gnosis data. Deck Thing: sapphire=deck, onyx=Periodic Table, ruby.deck_type=gnosis. Cards: sapphire=card, onyx=Hydrogen/Helium/etc, topaz.atomic_number/mass/electronegativity, ruby.family/period/block/state. Proves the pattern works for structured science facts.
▲ segment gap add temporal-deck deck-storage implementation 50 deck-storage
▲ segment gap add temporal-deck gate-pattern specification 1 gate-pattern
▲ segment gap add temporal-deck joker-mechanics specification 1 joker-mechanics
▲ segment gap add temporal-deck planned-deck implementation 50 planned-deck
▲ segment gap add temporal-deck playing-card-calendar implementation 100 playing-card-calendar
▲ segment gap add temporal-deck playing-card-day-mapping implementation 60 playing-card-day-mapping
▲ segment gap add temporal-deck sacred-awakening-torch implementation 40 sacred-awakening-torch
▲ segment gap add temporal-deck start-modes specification 1 start-modes
▲ segment gap add temporal-deck suit-seasons specification 1 suit-seasons
```
