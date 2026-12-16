---
Name: seed-segment-cosmic-calendar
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

# seed-segment-cosmic-calendar

Reseeds the `cosmic-calendar` segment and its 2 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `ab4c113b-2450-4a03-ab5f-de572660129c`.

```portal
▲ segment new cosmic-calendar cosmic-calendar
▲ segment gap add cosmic-calendar ics-export implementation 250 iCalendar .ics endpoint emitting the sacred calendar as VEVENTs — cycle rollovers, sacred-day boundaries, daily chronicle, Saturn Return — subscribable in Apple/Google Calendar. Reads the journey Thing (journey-thing gap) so it is generic across journeys, not hardwired to the 10k. Per-being feed at /api/calendar.ics. Loc points at src/server/at_routes.rs.
▲ segment gap add cosmic-calendar journey-thing specification 200 Promote the single hardcoded journey (journey-length=10000, sacred-genesis 2025-06-08, saturn-return) into a Thing (sapphire=journey): genesis + length + cycle set as gem data. get_pulse_cosmic_state resolves WHICH journey it reads so multiple journeys coexist (per-being, per-era, sub-cycles). The 10k becomes one journey among many, not the only one. Loc points at src/forge/gems.rs.
```
