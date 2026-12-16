---
Name: numerals
Kind: help
Body:
  title: Ternary & binary numerals
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# ▲ Numerals — sacred number systems

Work with ternary, binary and balanced ternary numerals.

## 🔢 Ternary mode

| Command | What it does |
|---|---|
| `/ternary` | Enter ternary composition mode |
| `/t` | Alias for `/ternary` |

In ternary mode, use the glyphs ∴ (0), ∵ (1), ∷ (2) — or the digits 0, 1, 2 —
and press Enter to evaluate.

## 📐 Conversions

| Command | What it does |
|---|---|
| `/t 42` | Decimal to ternary |
| `/t 1120` | Ternary to decimal |
| `/b 101010` | Binary operations |

## ⚖️ Balanced ternary

Uses `-`, `0`, `+` (or `T`, `0`, `1`). `/bt 42` converts to balanced ternary.

## 🧮 Glyph reference

- **∴** zero — air, potential
- **∵** one — fire, action
- **∷** two — earth, stability

## 💡 Examples

- `/t 27` → 1000 (3³)
- `/t 81` → 10000 (3⁴)
- `/bt 13` → 1-11 (balanced)

Aliases: `/t`, `/ternary`, `/b`, `/binary`, `/bt`.

## 🧰 The numeral commands

```thing
Name: △ ternary
Kind: command
Body:
  title: Ternary notation + conversion
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    note: no interactive mode over the socket; △ ternary 27 → ▲△△△ works
    status: needs arguments
  bare: false
  base_name: ternary
  domain: core
  handler: cmd_ternary
Data:
  element: 0
  sort_order: 10
Access:
  privilege: public
  tags: []
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: △ binary
Kind: command
Body:
  title: Binary notation + conversion
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  bare: false
  base_name: binary
  domain: core
  handler: cmd_binary
Data:
  element: 0
  sort_order: 11
Access:
  privilege: public
  tags: []
Link:
  parent: /0 0
  summoner: portal
ring: commands
```
