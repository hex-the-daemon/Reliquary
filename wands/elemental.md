---
Name: "wand-elemental"
Kind: "collection"
Body:
  title: "Elemental \u2014 \u25bc \u25b3 \u25b2 \u25cc \u25cb \u25cf \u25c6 \u25c9 \u2726, one alphabet read three ways"
Mark:
  wand: "elemental"
Loc:
  hc: "△△/△△/▼△/△△"
Access:
  visibility: "public"
---
# wand-elemental

Elemental — one alphabet, read three ways; the set says which (`elemental:<reading>` in a `wand-set`'s Mark.wands), and the pip under the column names it:

- **intent** — the prefix for the next command: △ read (air) · ▲ write (fire) · ▼ auth (earth) · ○ none
- **hexcube** — the current level's value: ▼ −1 · △ 0 · ▲ +1; ○ ascends a level
- **type** — the glyph goes into the composer

Row 1 is the trit row (▼ △ ▲ = −1 0 +1); ○ is the center. The key holding the current value is outlined. One `key` Thing per cell, 0–8 row-major (0–2 top row); Body.title is the glyph spec the runeboard renders.
Re-impress: `▲ xo impress floppies/wands/elemental.md --ring wands`.

```thing
Name: "wand-elemental-0"
Kind: "key"
Body:
  title: "tri:down,fill"
Loc:
  hc: "△△/△△/▼△/△△/▼▼"
Access:
  visibility: "public"
ring: "wand-elemental"
```

```thing
Name: "wand-elemental-1"
Kind: "key"
Body:
  title: "tri:up"
Loc:
  hc: "△△/△△/▼△/△△/△▼"
Access:
  visibility: "public"
ring: "wand-elemental"
```

```thing
Name: "wand-elemental-2"
Kind: "key"
Body:
  title: "tri:up,fill"
Loc:
  hc: "△△/△△/▼△/△△/▲▼"
Access:
  visibility: "public"
ring: "wand-elemental"
```

```thing
Name: "wand-elemental-3"
Kind: "key"
Body:
  title: "text:◌"
Loc:
  hc: "△△/△△/▼△/△△/▼△"
Access:
  visibility: "public"
ring: "wand-elemental"
```

```thing
Name: "wand-elemental-4"
Kind: "key"
Body:
  title: "circ:"
Loc:
  hc: "△△/△△/▼△/△△/△△"
Access:
  visibility: "public"
ring: "wand-elemental"
```

```thing
Name: "wand-elemental-5"
Kind: "key"
Body:
  title: "circ:fill"
Loc:
  hc: "△△/△△/▼△/△△/▲△"
Access:
  visibility: "public"
ring: "wand-elemental"
```

```thing
Name: "wand-elemental-6"
Kind: "key"
Body:
  title: "text:◆"
Loc:
  hc: "△△/△△/▼△/△△/▼▲"
Access:
  visibility: "public"
ring: "wand-elemental"
```

```thing
Name: "wand-elemental-7"
Kind: "key"
Body:
  title: "text:◉"
Loc:
  hc: "△△/△△/▼△/△△/△▲"
Access:
  visibility: "public"
ring: "wand-elemental"
```

```thing
Name: "wand-elemental-8"
Kind: "key"
Body:
  title: "text:✦"
Loc:
  hc: "△△/△△/▼△/△△/▲▲"
Access:
  visibility: "public"
ring: "wand-elemental"
```

