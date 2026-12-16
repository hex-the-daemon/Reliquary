---
Name: "wand-sets"
Kind: "collection"
Body:
  title: "Wand sets — the charge wand's menu"
  body: |
    Each `wand-set` is one system's wands (left, center, right). The charge wand lists the sets;
    a tap enters one. A wand's pip cycles that column through the set's wands, then the charge
    wand, then round again — leaving a set is pipping to charge. Order = Mark.order.
    A wand entry may carry a reading — `elemental:hexcube` — the same wand read another way in
    that set; the pip under the column names it. Mark.subject = the chamber the set opens.
Access:
  visibility: "public"
---

# Wand sets

Re-impress: `▲ xo impress floppies/wands/sets.md`.

```thing
Name: "set-scene"
Kind: "wand-set"
Body:
  title: "scene"
Mark:
  order: 1
  wands: ["pill", "camera", "world3d"]
Access:
  visibility: "public"
ring: "wand-sets"
```

```thing
Name: "set-color"
Kind: "wand-set"
Body:
  title: "color"
Mark:
  order: 2
  wands: ["palettes", "swatches", "coloradj"]
Access:
  visibility: "public"
ring: "wand-sets"
```

```thing
Name: "set-wands"
Kind: "wand-set"
Body:
  title: "wands"
Mark:
  order: 3
  wands: ["move", "elemental:intent", "coords"]
Access:
  visibility: "public"
ring: "wand-sets"
```

```thing
Name: "set-hexcube"
Kind: "wand-set"
Body:
  title: "hexcube"
Mark:
  order: 4
  subject: "hexcube"
  wands: ["elemental:hexcube", "move", "coords:drill"]
Access:
  visibility: "public"
ring: "wand-sets"
```

```thing
Name: "set-daw"
Kind: "wand-set"
Body:
  title: "DAW"
Mark:
  order: 5
  wands: ["transport", "spectraglyph", "transport"]
Access:
  visibility: "public"
ring: "wand-sets"
```

```thing
Name: "set-subu"
Kind: "wand-set"
Body:
  title: "subu"
Mark:
  order: 6
  wands: ["transport", "subu", "transport"]
Access:
  visibility: "public"
ring: "wand-sets"
```

```thing
Name: "set-symbols"
Kind: "wand-set"
Body:
  title: "symbols"
Mark:
  order: 7
  wands: ["elemental:type", "sym_astro", "sym_text"]
Access:
  visibility: "public"
ring: "wand-sets"
```

```thing
Name: "set-keyboard"
Kind: "wand-set"
Body:
  title: "keys"
Mark:
  order: 8
  wands: null
Access:
  visibility: "public"
ring: "wand-sets"
```

