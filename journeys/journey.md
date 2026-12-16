---
Name: my-journey
Kind: journey
Body:
  title: "My Journey"
Time:
  genesis: "2026-12-03"
Data:
  length:
    cycle: Moon
    count: 13
Link:
  cycles:
    - name: Moon
    - name: Mercury
    - name: Venus
Access:
  visibility: private
Mark:
  template: true
---

# Journey template

A journey is a calendar — a Spiral — someone starts: a genesis day, the
cycles it counts, and a length measured in cycles. Genesis: Day 00543.

One floppy, many journeys — override at impress time:

    ▲ xo impress floppies/journeys/journey.md --name winter-moons \
        --set Time.genesis=2026-12-21 --set Body.title="Winter Moons"

Then view it: `△ pulse @winter-moons` (also `json`, `<cycle> [json]`,
`cycles json`; HTTP `/api/pulse/cycles?journey=winter-moons`).
`△ pulse journeys` lists every journey you can see.

Fields (canonical slots):

- `Time.genesis` — day 0, `YYYY-MM-DD`.
- `Data.length` — cycle-shaped: `{cycle: Moon, count: 13}`; or `{days: N}`;
  omit for an open-ended journey.
- `Link.cycles` — `[{name, total?}]`: which cycles it counts. `total` pins
  the instance count; otherwise it's derived from the length.
- `Access` — `private` (you, amulet holders, system Beings), `authenticated`,
  or `public`; add crowns to `Link.amulet` to share a private journey.

Cycles are the shared library (`sapphire=cycle`: Moon 29.5, Mercury 88,
Venus 225, Mars 687, Jupiter 4333, Saturn 10000). To give ONE journey its own
version of a cycle, impress a cycle Thing with the same Name scoped to it:

    Name: Moon
    Kind: cycle
    Data:  { period: 28.0 }
    Mark:  { symbol: "☾", ansi: 200 }
    Loc:   { journey: winter-moons }

The shared Moon is untouched — impress matches the full address
(Name + Kind + citrine), never Name alone.
