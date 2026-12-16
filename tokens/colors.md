---
Name: colors
Kind: token-set
Body:
  title: Colors — values are king
  body: |
    Every Color Thing: ONE value in every gamut (hex, OKLCh, rgb, hsb), named by its OKLCh
    coordinates (L_LL-C_CCC-HHH_H). Names live in swatches (floppies/tokens/palettes/), grouped
    by palette. palette_root_css emits each Color as --color-<name> and each swatch as
    --swatch-<palette>-<member>; the runeboard wand moves both by family. Re-impress merges:
    unchanged Things aren't rewritten; a changed one is snapshotted first (durable).
Mark:
  segment: css-tokens
Access:
  visibility: public
---

# Colors

108 values: 13 greys, 95 hues. Re-impress: `▲ xo impress floppies/tokens/colors.md`.

## Greys (chroma 0), dark to light

```thing
Name: "000_00-0_000-000_0"
Kind: "color"
Body:
  body: "# 000_00-0_000-000_0\n\nBackground, void\n"
  title: "Background, void"
Mark:
  ansi: "black"
  space: "oklch"
  renamed_from: []
  in_srgb_gamut: true
Data:
  hex: "#000000"
  hsb: [0, 0, 0]
  lch: [0.0, 0.0, 0.0]
  rgb: [0, 0, 0]
Access:
  visibility: "public"
```

```thing
Name: "008_47-0_000-000_0"
Kind: "color"
Body:
  body: "# 014_58-0_067-315_7\n\n\n"
  title: "008_47-0_000-000_0"
Data:
  hex: "#020202"
  hsb: [0, 0, 1]
  lch: [8.47, 0.0, 0.0]
  rgb: [2, 2, 2]
Access:
  visibility: "public"
```

```thing
Name: "018_22-0_000-000_0"
Kind: "color"
Body:
  body: "# 018_93-0_033-20_9\n\n\n"
  title: "018_22-0_000-000_0"
Data:
  hex: "#121212"
  hsb: [0, 0, 7]
  lch: [18.22, 0.0, 0.0]
  rgb: [18, 18, 18]
Access:
  visibility: "public"
```

```thing
Name: "027_27-0_000-000_0"
Kind: "color"
Body:
  body: "# 024_57-0_097-29_2\n\n\n"
  title: "027_27-0_000-000_0"
Data:
  hex: "#272727"
  hsb: [0, 0, 15]
  lch: [27.27, 0.0, 0.0]
  rgb: [39, 39, 39]
Access:
  visibility: "public"
```

```thing
Name: "036_39-0_000-000_0"
Kind: "color"
Body:
  body: "# 033_50-0_114-142_5\n\nDeep forest green - years of time\n"
  title: "Deep forest green - years of time"
Mark:
  space: "oklch"
  renamed_from: []
  in_srgb_gamut: true
Data:
  hex: "#3E3E3E"
  hsb: [0, 0, 24]
  lch: [36.39, 0.0, 0.0]
  rgb: [62, 62, 62]
Access:
  visibility: "public"
```

```thing
Name: "045_32-0_000-000_0"
Kind: "color"
Body:
  body: "# 044_21-0_150-142_5\n\nRich emerald - months of time\n"
  title: "Rich emerald - months of time"
Mark:
  space: "oklch"
  renamed_from: []
  in_srgb_gamut: true
Data:
  hex: "#565656"
  hsb: [0, 0, 34]
  lch: [45.32, 0.0, 0.0]
  rgb: [86, 86, 86]
Access:
  visibility: "public"
```

```thing
Name: "054_52-0_000-000_0"
Kind: "color"
Body:
  body: "# 052_61-0_265-272_6\n\nTerminal ANSI blue\n"
  title: "Terminal ANSI blue"
Mark:
  ansi: "#4444ff"
  space: "oklch"
  renamed_from: []
  in_srgb_gamut: true
Data:
  hex: "#707070"
  hsb: [0, 0, 44]
  lch: [54.52, 0.0, 0.0]
  rgb: [112, 112, 112]
Access:
  visibility: "public"
```

```thing
Name: "063_68-0_000-000_0"
Kind: "color"
Body:
  body: "# 062_80-0_258-029_2\n\nThe sacred flame - used for Portal branding and sacred elements\n"
  title: "The sacred flame - used for Portal branding and sacred elements"
Mark:
  ansi: "red"
  space: "oklch"
  renamed_from: []
  in_srgb_gamut: true
Data:
  hex: "#8B8B8B"
  hsb: [0, 0, 55]
  lch: [63.68, 0.0, 0.0]
  rgb: [139, 139, 139]
Access:
  visibility: "public"
```

```thing
Name: "072_84-0_000-000_0"
Kind: "color"
Body:
  body: "# 073_48-0_000-089_9\n\nMuted info, secondary text\n"
  title: "Muted info, secondary text"
Mark:
  ansi: "dark_gray"
  space: "oklch"
  renamed_from: []
  in_srgb_gamut: true
Data:
  hex: "#A7A7A7"
  hsb: [0, 0, 65]
  lch: [72.84, 0.0, 0.0]
  rgb: [167, 167, 167]
Access:
  visibility: "public"
```

```thing
Name: "081_72-0_000-000_0"
Kind: "color"
Body:
  body: "# 085_62-0_049-219_7\n\nMuse responses, AI output\n"
  title: "Muse responses, AI output"
Mark:
  ansi: "light_blue"
  space: "oklch"
  renamed_from: []
  in_srgb_gamut: true
Data:
  hex: "#C3C3C3"
  hsb: [0, 0, 76]
  lch: [81.72, 0.0, 0.0]
  rgb: [195, 195, 195]
Access:
  visibility: "public"
```

```thing
Name: "090_97-0_000-000_0"
Kind: "color"
Body:
  body: "# 086_64-0_295-142_5\n\nSuccess, growth, affirmation\n"
  title: "Success, growth, affirmation"
Mark:
  ansi: "green"
  space: "oklch"
  renamed_from: []
  in_srgb_gamut: true
Data:
  hex: "#E1E1E1"
  hsb: [0, 0, 88]
  lch: [90.97, 0.0, 0.0]
  rgb: [225, 225, 225]
Access:
  visibility: "public"
```

```thing
Name: "098_42-0_003-247_9"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#F8FAFC"
  hsb: [210, 2, 99]
  lch: [98.42, 0.003, 247.9]
  rgb: [248, 250, 252]
Access:
  visibility: "public"
```

```thing
Name: "100_00-0_000-000_0"
Kind: "color"
Body:
  body: "# 096_80-0_211-109_8\n\nUser input, highlights, Muse user messages\n"
  title: "User input, highlights, Muse user messages"
Mark:
  ansi: "yellow"
  space: "oklch"
  renamed_from: []
  in_srgb_gamut: true
Data:
  hex: "#FFFFFF"
  hsb: [0, 0, 100]
  lch: [100.0, 0.0, 0.0]
  rgb: [255, 255, 255]
Access:
  visibility: "public"
```

## Hues

```thing
Name: "blood-red"
Kind: "color"
Body:
  body: "# blood-red\n\nError, warning, danger\n"
  title: "Error, warning, danger"
Mark:
  hex: "#FF0000"
  hsb: [0, 100, 100]
  rgb: [255, 0, 0]
  ansi: "red"
  status: "entombed"
Access:
  visibility: "public"
```

```thing
Name: "020_11-0_031-144_3"
Kind: "color"
Body:
  title: "020_11-0_031-144_3"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#0D1A0D"
  hsb: [120, 50, 10]
  lch: [20.11, 0.031, 144.3]
  rgb: [13, 26, 13]
Access:
  visibility: "public"
```

```thing
Name: "022_84-0_038-282_9"
Kind: "color"
Body:
  title: "022_84-0_038-282_9"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#1A1A2E"
  hsb: [240, 43, 18]
  lch: [22.84, 0.038, 282.9]
  rgb: [26, 26, 46]
Access:
  visibility: "public"
```

```thing
Name: "026_01-0_032-284_0"
Kind: "color"
Body:
  title: "026_01-0_032-284_0"
Mark:
  space: "oklch"
  minted: "palettes Day 00552"
Data:
  hex: "#222233"
  hsb: [240, 33, 20]
  lch: [26.01, 0.032, 284.0]
  rgb: [34, 34, 51]
Access:
  visibility: "public"
```

```thing
Name: "026_53-0_036-144_5"
Kind: "color"
Body:
  title: "026_53-0_036-144_5"
Mark:
  space: "oklch"
  minted: "palettes Day 00552"
Data:
  hex: "#1A2A1A"
  hsb: [120, 38, 16]
  lch: [26.53, 0.036, 144.5]
  rgb: [26, 42, 26]
Access:
  visibility: "public"
```

```thing
Name: "032_84-0_030-284_6"
Kind: "color"
Body:
  title: "032_84-0_030-284_6"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#333344"
  hsb: [240, 25, 27]
  lch: [32.84, 0.03, 284.6]
  rgb: [51, 51, 68]
Access:
  visibility: "public"
```

```thing
Name: "033_77-0_059-282_8"
Kind: "color"
Body:
  title: "033_77-0_059-282_8"
Mark:
  space: "oklch"
  minted: "palettes Day 00552"
Data:
  hex: "#333355"
  hsb: [240, 40, 33]
  lch: [33.77, 0.059, 282.8]
  rgb: [51, 51, 85]
Access:
  visibility: "public"
```

```thing
Name: "037_48-0_066-144_1"
Kind: "color"
Body:
  title: "037_48-0_066-144_1"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#2A4A2A"
  hsb: [120, 43, 29]
  lch: [37.48, 0.066, 144.1]
  rgb: [42, 74, 42]
Access:
  visibility: "public"
```

```thing
Name: "039_34-0_029-285_0"
Kind: "color"
Body:
  title: "039_34-0_029-285_0"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#444455"
  hsb: [240, 20, 33]
  lch: [39.34, 0.029, 285.0]
  rgb: [68, 68, 85]
Access:
  visibility: "public"
```

```thing
Name: "040_17-0_057-283_5"
Kind: "color"
Body:
  title: "040_17-0_057-283_5"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#444466"
  hsb: [240, 33, 40]
  lch: [40.17, 0.057, 283.5]
  rgb: [68, 68, 102]
Access:
  visibility: "public"
```

```thing
Name: "043_33-0_064-144_4"
Kind: "color"
Body:
  title: "043_33-0_064-144_4"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#3A5A3A"
  hsb: [120, 36, 35]
  lch: [43.33, 0.064, 144.4]
  rgb: [58, 90, 58]
Access:
  visibility: "public"
```

```thing
Name: "044_19-0_035-248_6"
Kind: "color"
Body:
  title: "044_19-0_035-248_6"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#445566"
  hsb: [210, 33, 40]
  lch: [44.19, 0.035, 248.6]
  rgb: [68, 85, 102]
Access:
  visibility: "public"
```

```thing
Name: "044_45-0_191-266_1"
Kind: "color"
Body:
  title: "044_45-0_191-266_1"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#2244BB"
  hsb: [227, 82, 73]
  lch: [44.45, 0.191, 266.1]
  rgb: [34, 68, 187]
Access:
  visibility: "public"
```

```thing
Name: "045_59-0_027-285_3"
Kind: "color"
Body:
  title: "045_59-0_027-285_3"
Mark:
  space: "oklch"
  minted: "palettes Day 00552"
Data:
  hex: "#555566"
  hsb: [240, 17, 40]
  lch: [45.59, 0.027, 285.3]
  rgb: [85, 85, 102]
Access:
  visibility: "public"
```

```thing
Name: "050_32-0_043-144_9"
Kind: "color"
Body:
  title: "050_32-0_043-144_9"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#556B55"
  hsb: [120, 21, 42]
  lch: [50.32, 0.043, 144.9]
  rgb: [85, 107, 85]
Access:
  visibility: "public"
```

```thing
Name: "051_64-0_027-285_4"
Kind: "color"
Body:
  title: "051_64-0_027-285_4"
Mark:
  space: "oklch"
  minted: "palettes Day 00552"
Data:
  hex: "#666677"
  hsb: [240, 14, 47]
  lch: [51.64, 0.027, 285.4]
  rgb: [102, 102, 119]
Access:
  visibility: "public"
```

```thing
Name: "051_68-0_215-321_2"
Kind: "color"
Body:
  title: "051_68-0_215-321_2"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#9C27B0"
  hsb: [291, 78, 69]
  lch: [51.68, 0.215, 321.2]
  rgb: [156, 39, 176]
Access:
  visibility: "public"
```

```thing
Name: "052_14-0_024-181_2"
Kind: "color"
Body:
  title: "052_14-0_024-181_2"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#5B6E6A"
  hsb: [167, 17, 43]
  lch: [52.14, 0.024, 181.2]
  rgb: [91, 110, 106]
Access:
  visibility: "public"
```

```thing
Name: "052_35-0_053-284_4"
Kind: "color"
Body:
  title: "052_35-0_053-284_4"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#666688"
  hsb: [240, 25, 53]
  lch: [52.35, 0.053, 284.4]
  rgb: [102, 102, 136]
Access:
  visibility: "public"
```

```thing
Name: "054_13-0_247-293_0"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#7C3AED"
  hsb: [262, 76, 93]
  lch: [54.13, 0.247, 293.0]
  rgb: [124, 58, 237]
Access:
  visibility: "public"
```

```thing
Name: "054_56-0_061-144_7"
Kind: "color"
Body:
  title: "054_56-0_061-144_7"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#5A7A5A"
  hsb: [120, 26, 48]
  lch: [54.56, 0.061, 144.7]
  rgb: [90, 122, 90]
Access:
  visibility: "public"
```

```thing
Name: "054_61-0_215-262_9"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#2563EB"
  hsb: [221, 84, 92]
  lch: [54.61, 0.215, 262.9]
  rgb: [37, 99, 235]
Access:
  visibility: "public"
```

```thing
Name: "055_24-0_186-267_8"
Kind: "color"
Body:
  title: "055_24-0_186-267_8"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#4466DD"
  hsb: [227, 69, 87]
  lch: [55.24, 0.186, 267.8]
  rgb: [68, 102, 221]
Access:
  visibility: "public"
```

```thing
Name: "055_72-0_066-249_1"
Kind: "color"
Body:
  title: "055_72-0_066-249_1"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#557799"
  hsb: [210, 44, 60]
  lch: [55.72, 0.066, 249.1]
  rgb: [85, 119, 153]
Access:
  visibility: "public"
```

```thing
Name: "056_85-0_119-154_9"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#2E8B57"
  hsb: [146, 67, 55]
  lch: [56.85, 0.119, 154.9]
  rgb: [46, 139, 87]
Access:
  visibility: "public"
```

```thing
Name: "057_18-0_108-306_3"
Kind: "color"
Body:
  title: "057_18-0_108-306_3"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#8866AA"
  hsb: [270, 40, 67]
  lch: [57.18, 0.108, 306.3]
  rgb: [136, 102, 170]
Access:
  visibility: "public"
```

```thing
Name: "057_48-0_178-034_8"
Kind: "color"
Body:
  title: "057_48-0_178-034_8"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#CC4422"
  hsb: [12, 83, 80]
  lch: [57.48, 0.178, 34.8]
  rgb: [204, 68, 34]
Access:
  visibility: "public"
```

```thing
Name: "057_51-0_026-285_6"
Kind: "color"
Body:
  title: "057_51-0_026-285_6"
Mark:
  space: "oklch"
  minted: "palettes Day 00552"
Data:
  hex: "#777788"
  hsb: [240, 12, 53]
  lch: [57.51, 0.026, 285.6]
  rgb: [119, 119, 136]
Access:
  visibility: "public"
```

```thing
Name: "057_60-0_191-030_7"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#D23B28"
  hsb: [7, 81, 82]
  lch: [57.6, 0.191, 30.7]
  rgb: [210, 59, 40]
Access:
  visibility: "public"
```

```thing
Name: "057_65-0_081-269_6"
Kind: "color"
Body:
  title: "057_65-0_081-269_6"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#6677AA"
  hsb: [225, 40, 67]
  lch: [57.65, 0.081, 269.6]
  rgb: [102, 119, 170]
Access:
  visibility: "public"
```

```thing
Name: "057_71-0_215-027_3"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#DC2626"
  hsb: [0, 83, 86]
  lch: [57.71, 0.215, 27.3]
  rgb: [220, 38, 38]
Access:
  visibility: "public"
```

```thing
Name: "057_89-0_172-024_3"
Kind: "color"
Body:
  title: "057_89-0_172-024_3"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#CC4444"
  hsb: [0, 67, 80]
  lch: [57.89, 0.172, 24.3]
  rgb: [204, 68, 68]
Access:
  visibility: "public"
```

```thing
Name: "058_94-0_090-217_1"
Kind: "color"
Body:
  title: "058_94-0_090-217_1"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#2E8AA0"
  hsb: [192, 71, 63]
  lch: [58.94, 0.09, 217.1]
  rgb: [46, 138, 160]
Access:
  visibility: "public"
```

```thing
Name: "059_60-0_127-163_2"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#059669"
  hsb: [161, 97, 59]
  lch: [59.6, 0.127, 163.2]
  rgb: [5, 150, 105]
Access:
  visibility: "public"
```

```thing
Name: "060_76-0_156-305_3"
Kind: "color"
Body:
  title: "060_76-0_156-305_3"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#9966CC"
  hsb: [270, 50, 80]
  lch: [60.76, 0.156, 305.3]
  rgb: [153, 102, 204]
Access:
  visibility: "public"
```

```thing
Name: "061_18-0_118-159_5"
Kind: "color"
Body:
  title: "061_18-0_118-159_5"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#33996A"
  hsb: [152, 67, 60]
  lch: [61.18, 0.118, 159.5]
  rgb: [51, 153, 106]
Access:
  visibility: "public"
```

```thing
Name: "061_84-0_205-269_0"
Kind: "color"
Body:
  body: "Canonical OKLCh for mylar-hexcube — the chamber's pre-monochrome identity hue (from PUCK_DEFS), minted Day 398 for the chamber color wand."
Data:
  hex: "#5577FF"
  hsb: [228, 67, 100]
  lch: [61.84, 0.205, 269.0]
  rgb: [85, 119, 255]
Access:
  visibility: "public"
```

```thing
Name: "062_11-0_188-316_0"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#B15BD1"
  hsb: [284, 56, 82]
  lch: [62.11, 0.188, 316.0]
  rgb: [177, 91, 209]
Access:
  visibility: "public"
```

```thing
Name: "062_31-0_139-049_9"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#C86A2E"
  hsb: [23, 77, 78]
  lch: [62.31, 0.139, 49.9]
  rgb: [200, 106, 46]
Access:
  visibility: "public"
```

```thing
Name: "063_24-0_025-285_7"
Kind: "color"
Body:
  title: "063_24-0_025-285_7"
Mark:
  space: "oklch"
  minted: "palettes Day 00552"
Data:
  hex: "#888899"
  hsb: [240, 11, 60]
  lch: [63.24, 0.025, 285.7]
  rgb: [136, 136, 153]
Access:
  visibility: "public"
```

```thing
Name: "063_26-0_199-015_7"
Kind: "color"
Body:
  title: "063_26-0_199-015_7"
Mark:
  space: "oklch"
  minted: "palettes Day 00552"
Data:
  hex: "#E94560"
  hsb: [350, 70, 91]
  lch: [63.26, 0.199, 15.7]
  rgb: [233, 69, 96]
Access:
  visibility: "public"
```

```thing
Name: "063_70-0_249-030_9"
Kind: "color"
Body:
  title: "063_70-0_249-030_9"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#FF2200"
  hsb: [8, 100, 100]
  lch: [63.7, 0.249, 30.9]
  rgb: [255, 34, 0]
Access:
  visibility: "public"
```

```thing
Name: "063_89-0_051-284_9"
Kind: "color"
Body:
  title: "063_89-0_051-284_9"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#8888AA"
  hsb: [240, 20, 67]
  lch: [63.89, 0.051, 284.9]
  rgb: [136, 136, 170]
Access:
  visibility: "public"
```

```thing
Name: "065_86-0_042-018_3"
Kind: "color"
Body:
  title: "065_86-0_042-018_3"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#AA8888"
  hsb: [0, 20, 67]
  lch: [65.86, 0.042, 18.3]
  rgb: [170, 136, 136]
Access:
  visibility: "public"
```

```thing
Name: "065_93-0_230-035_2"
Kind: "color"
Body:
  title: "065_93-0_230-035_2"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#FF4400"
  hsb: [16, 100, 100]
  lch: [65.93, 0.23, 35.2]
  rgb: [255, 68, 0]
Access:
  visibility: "public"
```

```thing
Name: "067_01-0_063-248_8"
Kind: "color"
Body:
  title: "067_01-0_063-248_8"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#7799BB"
  hsb: [210, 36, 73]
  lch: [67.01, 0.063, 248.8]
  rgb: [119, 153, 187]
Access:
  visibility: "public"
```

```thing
Name: "067_05-0_023-158_3"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#8A9A90"
  hsb: [143, 10, 60]
  lch: [67.05, 0.023, 158.3]
  rgb: [138, 154, 144]
Access:
  visibility: "public"
```

```thing
Name: "067_31-0_162-144_2"
Kind: "color"
Body:
  title: "067_31-0_162-144_2"
Mark:
  space: "oklch"
  minted: "palettes Day 00552"
Data:
  hex: "#4CAF50"
  hsb: [122, 57, 69]
  lch: [67.31, 0.162, 144.2]
  rgb: [76, 175, 80]
Access:
  visibility: "public"
```

```thing
Name: "067_41-0_176-035_2"
Kind: "color"
Body:
  title: "067_41-0_176-035_2"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#EE6644"
  hsb: [12, 71, 93]
  lch: [67.41, 0.176, 35.2]
  rgb: [238, 102, 68]
Access:
  visibility: "public"
```

```thing
Name: "067_82-0_212-033_2"
Kind: "color"
Body:
  body: "Canonical OKLCh for mylar-forge — the chamber's pre-monochrome identity hue (from PUCK_DEFS), minted Day 398 for the chamber color wand."
Data:
  hex: "#FF5533"
  hsb: [10, 80, 100]
  lch: [67.82, 0.212, 33.2]
  rgb: [255, 85, 51]
Access:
  visibility: "public"
```

```thing
Name: "068_06-0_152-040_0"
Kind: "color"
Body:
  body: "Canonical OKLCh for rb-fire — the citrine/fire elemental accent. Minted Day 398 so rb-fire can serve as a color-wand anchor."
Data:
  hex: "#E5734A"
  hsb: [16, 68, 90]
  lch: [68.06, 0.152, 40.0]
  rgb: [229, 115, 74]
Access:
  visibility: "public"
```

```thing
Name: "068_35-0_104-306_7"
Kind: "color"
Body:
  title: "068_35-0_104-306_7"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#AA88CC"
  hsb: [270, 33, 80]
  lch: [68.35, 0.104, 306.7]
  rgb: [170, 136, 204]
Access:
  visibility: "public"
```

```thing
Name: "068_88-0_078-270_0"
Kind: "color"
Body:
  body: "Canonical OKLCh for mylar-slab — the chamber's pre-monochrome identity hue (from PUCK_DEFS), minted Day 398 for the chamber color wand."
Data:
  hex: "#8899CC"
  hsb: [225, 33, 80]
  lch: [68.88, 0.078, 270.0]
  rgb: [136, 153, 204]
Access:
  visibility: "public"
```

```thing
Name: "069_12-0_135-125_3"
Kind: "color"
Body:
  title: "069_12-0_135-125_3"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#88AA44"
  hsb: [80, 60, 67]
  lch: [69.12, 0.135, 125.3]
  rgb: [136, 170, 68]
Access:
  visibility: "public"
```

```thing
Name: "069_32-0_114-183_1"
Kind: "color"
Body:
  title: "069_32-0_114-183_1"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#2BB3A3"
  hsb: [173, 76, 70]
  lch: [69.32, 0.114, 183.1]
  rgb: [43, 179, 163]
Access:
  visibility: "public"
```

```thing
Name: "069_58-0_204-043_5"
Kind: "color"
Body:
  title: "069_58-0_204-043_5"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#FF6600"
  hsb: [24, 100, 100]
  lch: [69.58, 0.204, 43.5]
  rgb: [255, 102, 0]
Access:
  visibility: "public"
```

```thing
Name: "069_75-0_111-087_3"
Kind: "color"
Body:
  title: "069_75-0_111-087_3"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#BB9944"
  hsb: [43, 64, 73]
  lch: [69.75, 0.111, 87.3]
  rgb: [187, 153, 68]
Access:
  visibility: "public"
```

```thing
Name: "070_44-0_187-023_2"
Kind: "color"
Body:
  title: "070_44-0_187-023_2"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#FF6666"
  hsb: [0, 60, 100]
  lch: [70.44, 0.187, 23.2]
  rgb: [255, 102, 102]
Access:
  visibility: "public"
```

```thing
Name: "071_60-0_152-306_0"
Kind: "color"
Body:
  title: "071_60-0_152-306_0"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#BB88EE"
  hsb: [270, 43, 93]
  lch: [71.6, 0.152, 306.0]
  rgb: [187, 136, 238]
Access:
  visibility: "public"
```

```thing
Name: "071_75-0_122-159_2"
Kind: "color"
Body:
  title: "071_75-0_122-159_2"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#55BB88"
  hsb: [150, 55, 73]
  lch: [71.75, 0.122, 159.2]
  rgb: [85, 187, 136]
Access:
  visibility: "public"
```

```thing
Name: "071_83-0_181-010_0"
Kind: "color"
Body:
  title: "071_83-0_181-010_0"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#FF6B8A"
  hsb: [347, 58, 100]
  lch: [71.83, 0.181, 10.0]
  rgb: [255, 107, 138]
Access:
  visibility: "public"
```

```thing
Name: "072_90-0_047-107_5"
Kind: "color"
Body:
  title: "072_90-0_047-107_5"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#AAAA88"
  hsb: [60, 20, 67]
  lch: [72.9, 0.047, 107.5]
  rgb: [170, 170, 136]
Access:
  visibility: "public"
```

```thing
Name: "072_92-0_104-214_7"
Kind: "color"
Body:
  body: "Canonical OKLCh for mylar-portal — the chamber's pre-monochrome identity hue (from PUCK_DEFS), minted Day 398 for the chamber color wand."
Data:
  hex: "#4AB8D0"
  hsb: [191, 64, 82]
  lch: [72.92, 0.104, 214.7]
  rgb: [74, 184, 208]
Access:
  visibility: "public"
```

```thing
Name: "073_03-0_031-248_3"
Kind: "color"
Body:
  title: "073_03-0_031-248_3"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#99AABB"
  hsb: [210, 18, 73]
  lch: [73.03, 0.031, 248.3]
  rgb: [153, 170, 187]
Access:
  visibility: "public"
```

```thing
Name: "073_19-0_083-258_3"
Kind: "color"
Body:
  title: "073_19-0_083-258_3"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#88AADD"
  hsb: [216, 38, 87]
  lch: [73.19, 0.083, 258.3]
  rgb: [136, 170, 221]
Access:
  visibility: "public"
```

```thing
Name: "073_53-0_141-144_0"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#6EC06E"
  hsb: [120, 43, 75]
  lch: [73.53, 0.141, 144.0]
  rgb: [110, 192, 110]
Access:
  visibility: "public"
```

```thing
Name: "074_16-0_178-309_1"
Kind: "color"
Body:
  body: "Canonical OKLCh for mylar-pulse — the chamber's pre-monochrome identity hue (from PUCK_DEFS), minted Day 398 for the chamber color wand."
Data:
  hex: "#CC88FF"
  hsb: [274, 47, 100]
  lch: [74.16, 0.178, 309.1]
  rgb: [204, 136, 255]
Access:
  visibility: "public"
```

```thing
Name: "074_34-0_024-285_8"
Kind: "color"
Body:
  title: "074_34-0_024-285_8"
Mark:
  space: "oklch"
  minted: "palettes Day 00552"
Data:
  hex: "#AAAABB"
  hsb: [240, 9, 73]
  lch: [74.34, 0.024, 285.8]
  rgb: [170, 170, 187]
Access:
  visibility: "public"
```

```thing
Name: "074_75-0_165-047_9"
Kind: "color"
Body:
  title: "074_75-0_165-047_9"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#FF8844"
  hsb: [22, 73, 100]
  lch: [74.75, 0.165, 47.9]
  rgb: [255, 136, 68]
Access:
  visibility: "public"
```

```thing
Name: "076_03-0_170-143_7"
Kind: "color"
Body:
  title: "076_03-0_170-143_7"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#66CC66"
  hsb: [120, 50, 80]
  lch: [76.03, 0.17, 143.7]
  rgb: [102, 204, 102]
Access:
  visibility: "public"
```

```thing
Name: "076_56-0_125-216_5"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#33C6E6"
  hsb: [191, 78, 90]
  lch: [76.56, 0.125, 216.5]
  rgb: [51, 198, 230]
Access:
  visibility: "public"
```

```thing
Name: "076_65-0_139-091_1"
Kind: "color"
Body:
  body: "Canonical OKLCh for mylar-spiral — the chamber's pre-monochrome identity hue (from PUCK_DEFS), minted Day 398 for the chamber color wand."
Data:
  hex: "#D4AF37"
  hsb: [46, 74, 83]
  lch: [76.65, 0.139, 91.1]
  rgb: [212, 175, 55]
Access:
  visibility: "public"
```

```thing
Name: "076_86-0_165-070_1"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#F59E0B"
  hsb: [38, 96, 96]
  lch: [76.86, 0.165, 70.1]
  rgb: [245, 158, 11]
Access:
  visibility: "public"
```

```thing
Name: "077_08-0_121-283_2"
Kind: "color"
Body:
  title: "077_08-0_121-283_2"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#AAAAFF"
  hsb: [240, 33, 100]
  lch: [77.08, 0.121, 283.2]
  rgb: [170, 170, 255]
Access:
  visibility: "public"
```

```thing
Name: "078_11-0_092-219_2"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#6EC6E0"
  hsb: [194, 51, 88]
  lch: [78.11, 0.092, 219.2]
  rgb: [110, 198, 224]
Access:
  visibility: "public"
```

```thing
Name: "079_15-0_101-307_0"
Kind: "color"
Body:
  title: "079_15-0_101-307_0"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#CCAAEE"
  hsb: [270, 29, 93]
  lch: [79.15, 0.101, 307.0]
  rgb: [204, 170, 238]
Access:
  visibility: "public"
```

```thing
Name: "079_52-0_162-086_0"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#EAB308"
  hsb: [45, 97, 92]
  lch: [79.52, 0.162, 86.0]
  rgb: [234, 179, 8]
Access:
  visibility: "public"
```

```thing
Name: "080_16-0_171-073_3"
Kind: "color"
Body:
  title: "080_16-0_171-073_3"
Mark:
  space: "oklch"
  minted: "palettes Day 00552"
Data:
  hex: "#FFAA00"
  hsb: [40, 100, 100]
  lch: [80.16, 0.171, 73.3]
  rgb: [255, 170, 0]
Access:
  visibility: "public"
```

```thing
Name: "080_43-0_111-088_0"
Kind: "color"
Body:
  title: "080_43-0_111-088_0"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#DDBB66"
  hsb: [43, 54, 87]
  lch: [80.43, 0.111, 88.0]
  rgb: [221, 187, 102]
Access:
  visibility: "public"
```

```thing
Name: "080_43-0_146-219_5"
Kind: "color"
Body:
  body: "Canonical OKLCh for mylar-subuglass — the chamber's pre-monochrome identity hue (from PUCK_DEFS), minted Day 398 for the chamber color wand."
Data:
  hex: "#00D4FF"
  hsb: [190, 100, 100]
  lch: [80.43, 0.146, 219.5]
  rgb: [0, 212, 255]
Access:
  visibility: "public"
```

```thing
Name: "081_17-0_125-090_6"
Kind: "color"
Mark:
  space: "oklch"
  minted: "values-are-king Day 00552"
  renamed_from: []
Data:
  hex: "#E0BE5A"
  hsb: [45, 60, 88]
  lch: [81.17, 0.125, 90.6]
  rgb: [224, 190, 90]
Access:
  visibility: "public"
```

```thing
Name: "082_92-0_083-145_8"
Kind: "color"
Body:
  title: "082_92-0_083-145_8"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#A5D6A7"
  hsb: [122, 23, 84]
  lch: [82.92, 0.083, 145.8]
  rgb: [165, 214, 167]
Access:
  visibility: "public"
```

```thing
Name: "084_20-0_116-219_5"
Kind: "color"
Body:
  title: "084_20-0_116-219_5"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#66DDFF"
  hsb: [193, 60, 100]
  lch: [84.2, 0.116, 219.5]
  rgb: [102, 221, 255]
Access:
  visibility: "public"
```

```thing
Name: "084_42-0_172-084_9"
Kind: "color"
Body:
  title: "084_42-0_172-084_9"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#FFC107"
  hsb: [45, 97, 100]
  lch: [84.42, 0.172, 84.9]
  rgb: [255, 193, 7]
Access:
  visibility: "public"
```

```thing
Name: "084_57-0_094-212_0"
Kind: "color"
Body:
  title: "084_57-0_094-212_0"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#7EDDF0"
  hsb: [190, 48, 94]
  lch: [84.57, 0.094, 212.0]
  rgb: [126, 221, 240]
Access:
  visibility: "public"
```

```thing
Name: "085_04-0_023-285_9"
Kind: "color"
Body:
  title: "085_04-0_023-285_9"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#CCCCDD"
  hsb: [240, 8, 87]
  lch: [85.04, 0.023, 285.9]
  rgb: [204, 204, 221]
Access:
  visibility: "public"
```

```thing
Name: "086_52-0_177-090_4"
Kind: "color"
Body:
  title: "086_52-0_177-090_4"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#FFCC00"
  hsb: [48, 100, 100]
  lch: [86.52, 0.177, 90.4]
  rgb: [255, 204, 0]
Access:
  visibility: "public"
```

```thing
Name: "088_89-0_189-158_3"
Kind: "color"
Body:
  title: "088_89-0_189-158_3"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#44FFAA"
  hsb: [153, 73, 100]
  lch: [88.89, 0.189, 158.3]
  rgb: [68, 255, 170]
Access:
  visibility: "public"
```

```thing
Name: "089_30-0_107-098_3"
Kind: "color"
Body:
  body: "Canonical OKLCh for mylar-grimoire — the chamber's pre-monochrome identity hue (from PUCK_DEFS), minted Day 398 for the chamber color wand."
Data:
  hex: "#EEDD88"
  hsb: [50, 43, 93]
  lch: [89.3, 0.107, 98.3]
  rgb: [238, 221, 136]
Access:
  visibility: "public"
```

```thing
Name: "090_09-0_165-096_1"
Kind: "color"
Body:
  title: "090_09-0_165-096_1"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#FFDD44"
  hsb: [49, 73, 100]
  lch: [90.09, 0.165, 96.1]
  rgb: [255, 221, 68]
Access:
  visibility: "public"
```

```thing
Name: "090_32-0_191-143_8"
Kind: "color"
Body:
  title: "090_32-0_191-143_8"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#88FF88"
  hsb: [120, 47, 100]
  lch: [90.32, 0.191, 143.8]
  rgb: [136, 255, 136]
Access:
  visibility: "public"
```

```thing
Name: "090_54-0_155-194_8"
Kind: "color"
Body:
  title: "090_54-0_155-194_8"
Mark:
  space: "oklch"
  minted: "palettes Day 00552"
Data:
  hex: "#00FFFF"
  hsb: [180, 100, 100]
  lch: [90.54, 0.155, 194.8]
  rgb: [0, 255, 255]
Access:
  visibility: "public"
```

```thing
Name: "095_41-0_023-286_0"
Kind: "color"
Body:
  title: "095_41-0_023-286_0"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#EEEEFF"
  hsb: [240, 7, 100]
  lch: [95.41, 0.023, 286.0]
  rgb: [238, 238, 255]
Access:
  visibility: "public"
```

```thing
Name: "096_80-0_211-109_8"
Kind: "color"
Body:
  title: "096_80-0_211-109_8"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#FFFF00"
  hsb: [60, 100, 100]
  lch: [96.8, 0.211, 109.8]
  rgb: [255, 255, 0]
Access:
  visibility: "public"
```

```thing
Name: "097_11-0_042-164_0"
Kind: "color"
Body:
  title: "097_11-0_042-164_0"
Mark:
  space: "oklch"
  minted: "color sweep Day 00552"
Data:
  hex: "#DDFFEE"
  hsb: [150, 13, 100]
  lch: [97.11, 0.042, 164.0]
  rgb: [221, 255, 238]
Access:
  visibility: "public"
```

