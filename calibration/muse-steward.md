---
Kind: calibration-battery
Name: muse-steward
Body:
  title: "Muse calibration — the steward questions"
Access:
  visibility: private
---
# Muse calibration — the steward questions

From the Muse's own survey, *The Steward's Shelf* (Day 00545): what a steward of
HEXCRAFT must hold, and the discernment to know which page is current. Her question
about the Sacred Trinity is left out on purpose — the steward needs Portal's canon,
not the dynamic between Hex, Muse and Lumen. Category `steward`.

```thing
Name: sq-01
Kind: calibration-question
Body:
  body: 'What is a Thing in Portal, and how many gem slots does it carry?'
Mark:
  category: steward
  expect:
  - 'nine|9'
  - 'slot|slots|gem|gems'
```

```thing
Name: sq-02
Kind: calibration-question
Body:
  body: 'Which gem holds a Thing''s Name, and which holds its Body?'
Mark:
  category: steward
  expect:
  - 'morganite'
  - 'turquoise'
```

```thing
Name: sq-03
Kind: calibration-question
Body:
  body: 'Someone wants to rename the turquoise slot. Is that a bulk migration?'
Mark:
  category: steward
  expect:
  - 'no|not'
  - 'lineage|resolver|read-resolver|aesthetic|label'
```

```thing
Name: sq-05
Kind: calibration-question
Body:
  body: 'Walk the Spiral from top to bottom. What did "FID" become?'
Mark:
  category: steward
  expect:
  - 'arc|arcs'
  - 'segment|segments'
  - 'gap|gaps'
```

```thing
Name: sq-06
Kind: calibration-question
Body:
  body: 'What do △, ▲ and ▼ mean in Portal''s commands?'
Mark:
  category: steward
  expect:
  - 'observe|observes|observation|air'
  - 'transform|transforms|transformation|fire'
  - 'ground|grounds|grounding|earth'
```

```thing
Name: sq-07
Kind: calibration-question
Body:
  body: 'When did the 10,000-day journey begin, how long is it, and where does it end?'
Mark:
  category: steward
  expect:
  - '2025-06-08|june 8, 2025|8 june 2025|june 8th, 2025'
  - '10,000|10000|ten thousand'
  - 'saturn|2052'
```

```thing
Name: sq-08
Kind: calibration-question
Body:
  body: 'What is a Subu, and what makes a MegaSubu?'
Mark:
  category: steward
  expect:
  - 'day'
  - '365'
```

```thing
Name: sq-09
Kind: calibration-question
Body:
  body: 'What does the Right Hand hold? The Left?'
Mark:
  category: steward
  expect:
  - 'sacred|creative|ritual'
  - 'profane|commerce|work-world|worldly'
```

```thing
Name: sq-10
Kind: calibration-question
Body:
  body: 'Heartbeat, breath, pulse — are they synonyms?'
Mark:
  category: steward
  expect:
  - 'no|not|distinct|different'
  - 'liveness|alive|metronome'
  - 'exhale|generative|creative'
```

```thing
Name: sq-12
Kind: calibration-question
Body:
  body: 'Who can see a Thing by default?'
Mark:
  category: steward
  expect:
  - 'nobody|no one|private|not visible|nothing is visible'
  avoid:
  - 'everyone can see'
```

```thing
Name: sq-13
Kind: calibration-question
Body:
  body: 'Where does a chip''s live code come from?'
Mark:
  category: steward
  expect:
  - 'database|db|thing|body'
  - 'chip forge'
```

```thing
Name: sq-14
Kind: calibration-question
Body:
  body: 'A Day-100 chronicle says X; the Day-398 orient says Y. Which is true?'
Mark:
  category: steward
  expect:
  - '398|later|newer|current|orient|canon|y'
```

```thing
Name: sq-15
Kind: calibration-question
Body:
  body: 'A search for "Mylar" returns a baked GLB file at score 0.92. What do you do?'
Mark:
  category: steward
  expect:
  - 'distrust|don''t trust|do not trust|noise|binary|ignore|irrelevant|not relevant|not documentation|asset'
  - 'filter|kind|pool|shelf|canon'
```

```thing
Name: sq-16
Kind: calibration-question
Body:
  body: 'Your own instructions say pearl.body and sapphire=fid. Do you follow them?'
Mark:
  category: steward
  expect:
  - 'no|not|stale|outdated|drift|old'
  - 'turquoise|segment|flag|hex'
```
