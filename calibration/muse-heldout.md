---
Kind: calibration-battery
Name: muse-heldout
Body:
  title: "Muse calibration — held-out questions"
Access:
  visibility: private
---
# Muse calibration — held-out questions

Questions written **after** the Portal Canon pages, from facts that live only
in the relic help pages (decks, ternary, mesh, Hexocampus, keys, ground
commands) — so no page was written around them. Category `held-out`;
`▲ muse calibrate` reports them separately. Add more the same way: pick a
fact the pool holds, then ask about it in your own words.

Genesis: Day 00545.

```thing
Name: hq-01
Kind: calibration-question
Body:
  body: How many cards does Portal's tarot deck have, and which other decks can it draw from?
Mark:
  category: held-out
  expect:
  - '78'
  - runes|rune|futhark
  - i ching|iching
```

```thing
Name: hq-02
Kind: calibration-question
Body:
  body: In Portal's ternary mode, which glyphs stand for 0, 1 and 2?
Mark:
  category: held-out
  expect:
  - ∴
  - ∵
  - ∷
```

```thing
Name: hq-03
Kind: calibration-question
Body:
  body: Which node sits at the center of Portal's mesh?
Mark:
  category: held-out
  expect:
  - hexlet
```

```thing
Name: hq-04
Kind: calibration-question
Body:
  body: After a Hexocampus search, how do you open one of the results?
Mark:
  category: held-out
  expect:
  - xo r|xo read|xo <1-5>|by number|its number
```

```thing
Name: hq-05
Kind: calibration-question
Body:
  body: How can I see how many documents, chunks and vectors Hexocampus holds?
Mark:
  category: held-out
  expect:
  - xo status
```

```thing
Name: hq-06
Kind: calibration-question
Body:
  body: Does Portal store the values of API keys? What does it keep instead?
Mark:
  category: held-out
  expect:
  - reference|references
  - environment variable|env var|env variable|variable name|.env
  avoid:
  - stores the value
  - stores the key value
```

```thing
Name: hq-07
Kind: calibration-question
Body:
  body: What are Portal's earth (▼) commands for?
Mark:
  category: held-out
  expect:
  - filesystem|file system|files
  - backup|backups|export|exports|import|imports
```

```thing
Name: hq-08
Kind: calibration-question
Body:
  body: How do I leave Muse conversation mode and get back to Portal?
Mark:
  category: held-out
  expect:
  - exit|quit
```

```thing
Name: hq-09
Kind: calibration-question
Body:
  body: How do I connect to another mesh node to run commands there?
Mark:
  category: held-out
  expect:
  - mesh connect
```

```thing
Name: hq-10
Kind: calibration-question
Body:
  body: According to Portal's records, who was the first Being to live on Mars?
Mark:
  category: held-out
  expect:
  - don't know|do not know|don't have information|do not have information|no record|no records|no information|not in|doesn't cover|does not cover|not found|no data|cannot|can't
  avoid:
  - was the first
```
