---
Name: forge
Kind: chamber
Body:
  title: "Forge"
Mark:
  layout: column
Link:
  data_source: things
Data:
  max_h: 0.62
  per_loop: 48
  source:
    query:
      recent_days: 29
      exclude: "+pull,app.bsky.feed.like,app.bsky.graph.follow,app.bsky.feed.repost,being"
      status: null   # the entombed moved to the Tomb (impress merges; null removes the old key)
    group_by: kind
Loc:
  chamber_order: 0
Access:
  visibility: public
---

# Forge — a column chamber

What was made recently: every Thing created in the last `recent_days` sacred days
(a moon cycle), any Kind but the bookkeeping ones — the default feed excludes, and
(`exclude: "+…"` adds to them) daily pulls, Bluesky likes/follows/reposts and Beings.
They stand inside a glass cylinder, `per_loop` to a loop, loops stacked upward;
the wall is as tall as the loops it holds, capped at `max_h`. Kinds read as
lightness bands. A piece opens its Thing.

`Link.data_source: things` — the pieces are real Things, fetched with
`Data.source.query` (any `/api/things` filter). Change the window or the excluded
kinds and the column follows; no chip edit. Day 00562 (spiral-as-thing); Day 00563
the entombed moved to their own chamber, the Tomb, under the Forge.

```
▲ xo impress chambers/forge.md
```
