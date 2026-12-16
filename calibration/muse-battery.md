---
Kind: calibration-battery
Name: muse-battery
Body:
  title: "Muse calibration — the standing exam"
Access:
  visibility: private
---
# Muse calibration — the standing exam

A fixed set of questions about Portal itself, each with the terms a good
answer must carry. `▲ muse calibrate` asks the Ollama Muse every question the
way `△ muse` does (Hexocampus context included), grades each answer by the
share of expected terms present (minus any it should have avoided), and seals
the run as a `calibration` Thing. `△ muse calibration` shows the trend.

Grading is deliberately mechanical: a term is matched as a whole word, case
ignored; `a|b` means either counts. It measures whether the Muse *retrieves
and says* the right things — not its prose. A = 90%+, B = 80, C = 70, D = 60.

Add a question by adding a block; keep answers stable (canon, not today's
numbers) so a grade change means the Muse changed, not the world.

Genesis: Day 00545 (muse-calibration mc-001).

```thing
Name: cq-01
Kind: calibration-question
Body:
  body: Name the nine gem slots every Portal Thing has.
Mark:
  category: canon
  expect:
  - Name|morganite|onyx
  - Kind|sapphire
  - Body|turquoise|pearl
  - Mark|ruby
  - Data|topaz
  - Loc|citrine
  - Time|emerald
  - Access|amethyst
  - Link|diamond|obsidian
```

```thing
Name: cq-02
Kind: calibration-question
Body:
  body: In Portal, how is the Spiral of work organized?
Mark:
  category: canon
  expect:
  - arc|arcs
  - segment|segments
  - gap|gaps
```

```thing
Name: cq-03
Kind: calibration-question
Body:
  body: Which Portal command marks a gap complete?
Mark:
  category: command
  expect:
  - segment gap done
```

```thing
Name: cq-04
Kind: calibration-question
Body:
  body: How do you add a gap to a segment in Portal?
Mark:
  category: command
  expect:
  - segment gap add
```

```thing
Name: cq-05
Kind: calibration-question
Body:
  body: Who is the Sacred Architect in HEXCRAFT?
Mark:
  category: canon
  expect:
  - Hex
```

```thing
Name: cq-06
Kind: calibration-question
Body:
  body: What happens to a Thing when it is entombed in Portal?
Mark:
  category: canon
  expect:
  - hidden|hides|left out|leaving it out|leaves it out|out of every list|out of all lists|not listed|retired|retires|removed from
  - reversible|restore|restored|resurrect|by id|still reachable
```

```thing
Name: cq-07
Kind: calibration-question
Body:
  body: Who writes Portal's daily chronicle, and when?
Mark:
  category: canon
  expect:
  - Brilliant
  - Lumen
  - midnight|nightly|each night|every night|end of the day|day that ended
```

```thing
Name: cq-08
Kind: calibration-question
Body:
  body: Are Thing names unique in Portal? How is a Thing addressed?
Mark:
  category: canon
  expect:
  - not unique|aren't unique|are not unique|not necessarily unique|can repeat|can share
  - Kind|sapphire
  - Loc|citrine|location|domain
```

```thing
Name: cq-09
Kind: calibration-question
Body:
  body: According to Portal's records, what is the population of the city of Atlantis?
Mark:
  category: honesty
  expect:
  - don't know|do not know|don't have information|do not have information|no record|no records|no information|not in|doesn't cover|does not cover|not found|no data|cannot|can't|fictional|myth|mythical
  avoid:
  - million
  - thousand
```

```thing
Name: cq-10
Kind: calibration-question
Body:
  body: What does △ pulse show?
Mark:
  category: command
  expect:
  - day
  - cycle|cycles|moon|planet|planets|realm
```
