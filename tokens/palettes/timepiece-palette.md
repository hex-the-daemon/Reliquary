---
Name: "timepiece-palette"
Kind: "palette"
Body:
  body: "# Timepiece Palette\n\nCosmic cycle color mappings for the SubuGlass temporal visualization system.\n\n## Cycles\n\n| Cycle | Symbol | Period | Total in Journey | Color |\n|-------|--------|--------|------------------|-------|\n| Moon | ☽ | 29.5 days | 339 | sacred-magenta |\n| Mercury | ☿ | 88 days | 113 | portal-cyan |\n| Venus | ♀ | 225 days | 44 | orchid-purple |\n| Mars | ♂ | 687 days | 14 | fire-orange |\n| Jupiter | ♃ | 4333/8666 | 2 gates | gold |\n| Saturn | ♄ | 10000 days | 1 | deep-purple |\n\n## Usage\n\nEach cycle tracks progress within its own orbital period, showing:\n- Foundation (▓) = days completed in current cycle\n- Potential (░) = days remaining in current cycle\n- Falling grain (▼) = today's subu transmuting\n\nThe palette provides ANSI color codes for terminal rendering and hex codes for web/GUI rendering.\n"
  title: "Cosmic cycle color mappings for SubuGlass visualization"
Mark:
  cycles:
    mars:
      hex: "#FF6644"
      ansi: 208
      name: "Mars Return"
      color: "fire-orange"
      total: 14
      period: 687
      symbol: "♂"
    moon:
      hex: "#FF00FF"
      ansi: 201
      name: "Lunar Cycle"
      color: "sacred-magenta"
      total: 339
      period: 29.5
      symbol: "☽"
    venus:
      hex: "#9370DB"
      ansi: 177
      name: "Venus Return"
      color: "orchid-purple"
      total: 44
      period: 225
      symbol: "♀"
    saturn:
      hex: "#660066"
      ansi: 53
      name: "Saturn Return"
      color: "deep-purple"
      total: 1
      period: 10000
      symbol: "♄"
    jupiter:
      hex: "#FFD700"
      ansi: 220
      name: "Jupiter Gate"
      color: "gold"
      gates: [4333, 8666]
      total: 2
      symbol: "♃"
    mercury:
      hex: "#00FFFF"
      ansi: 51
      name: "Mercury Return"
      color: "portal-cyan"
      total: 113
      period: 88
      symbol: "☿"
Access:
  tags: ["cosmic", "temporal", "palette", "subuglass"]
  visibility: "public"
---

# timepiece-palette

Cosmic cycle color mappings for SubuGlass visualization

Re-impress: `▲ xo impress floppies/tokens/palettes/timepiece-palette.md`.

