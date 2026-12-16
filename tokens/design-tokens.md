---
Name: design-tokens
Kind: token-set
Body:
  title: Design Tokens — every CSS value as a Thing
  body: |
    The canonical design tokens. Each `thing` block below is one token Thing (Kind token);
    palette_root_css emits it as a :root variable (radius.md → --radius-md). Tune a value
    here and re-impress: impress merges into the live Thing; an unchanged token isn't
    rewritten, a changed one is snapshotted first (durable) and its diff lands in an
    updated moon (kept 7 days). Chips read them as var(--name, fallback).
Mark:
  segment: css-tokens
Access:
  visibility: public
---

# Design Tokens

Re-impress after editing: `▲ xo impress floppies/tokens/design-tokens.md`.

## Type

Type — two anchors, font.base × font.ratio^step (font.base is fluid: 14px on a 360px screen → 16px at 1440px and up; sizes are calc(var(--font-base) * ratio^step)). Any token may add Data.at: {sm: …, lg: …} for breakpoint overrides (mobile-first min-width, from breakpoint.*), derive --font-size-xs…3xl (xs −2 … 3xl +4). Add font.size.<step> to pin one step.

```thing
Name: font.base
Kind: token
Data:
  value: 'clamp(14px, 13.333px + 0.1852vw, 16px)'
Mark:
  family: type
```

```thing
Name: font.family.body
Kind: token
Data:
  value: '''hanken-grotesk'', sans-serif'
Mark:
  family: type
```

```thing
Name: font.family.display
Kind: token
Data:
  value: '''dazzle-unicase'', sans-serif'
Mark:
  family: type
```

```thing
Name: font.family.dot
Kind: token
Data:
  value: 'anuparp-dot, ui-monospace, monospace'
Mark:
  family: type
```

```thing
Name: font.family.mono
Kind: token
Data:
  value: 'config-mono-vf, ui-monospace, monospace'
Mark:
  family: type
```

```thing
Name: font.family.system-mono
Kind: token
Data:
  value: 'ui-monospace, ''SF Mono'', SFMono-Regular, Menlo, monospace'
Mark:
  family: type
```

```thing
Name: font.family.symbols
Kind: token
Data:
  value: '"Apple Symbols", "Segoe UI Symbol", "Noto Sans Symbols 2", "Noto Sans Symbols", sans-serif'
Mark:
  family: type
```

```thing
Name: font.ratio
Kind: token
Data:
  value: '1.25'
Mark:
  family: type
```

```thing
Name: line-height.loose
Kind: token
Data:
  value: '1.75'
Mark:
  family: type
```

```thing
Name: line-height.normal
Kind: token
Data:
  value: '1.5'
Mark:
  family: type
```

```thing
Name: line-height.tight
Kind: token
Data:
  value: '1.2'
Mark:
  family: type
```

## Space

Space — n × the unit: space.unit is fluid (3.5px on a 360px screen → 4px at 1440px and up), each step is calc(var(--space-unit) * n), so the number still says how many 4px at full size (space.3 = 12px, space.1.5 = 6px, space.px = 1px). Vars: --space-1-5, --space-px.

```thing
Name: space.unit
Kind: token
Data:
  value: 'clamp(3.5px, 3.333px + 0.0463vw, 4px)'
Mark:
  family: space
```

```thing
Name: space.px
Kind: token
Data:
  value: '1px'
Mark:
  family: space
```

```thing
Name: space.0.5
Kind: token
Data:
  value: 'calc(var(--space-unit) * 0.5)'
Mark:
  family: space
```

```thing
Name: space.1
Kind: token
Data:
  value: 'calc(var(--space-unit) * 1)'
Mark:
  family: space
```

```thing
Name: space.1.5
Kind: token
Data:
  value: 'calc(var(--space-unit) * 1.5)'
Mark:
  family: space
```

```thing
Name: space.2
Kind: token
Data:
  value: 'calc(var(--space-unit) * 2)'
Mark:
  family: space
```

```thing
Name: space.2.5
Kind: token
Data:
  value: 'calc(var(--space-unit) * 2.5)'
Mark:
  family: space
```

```thing
Name: space.3
Kind: token
Data:
  value: 'calc(var(--space-unit) * 3)'
Mark:
  family: space
```

```thing
Name: space.3.5
Kind: token
Data:
  value: 'calc(var(--space-unit) * 3.5)'
Mark:
  family: space
```

```thing
Name: space.4
Kind: token
Data:
  value: 'calc(var(--space-unit) * 4)'
Mark:
  family: space
```

```thing
Name: space.5
Kind: token
Data:
  value: 'calc(var(--space-unit) * 5)'
Mark:
  family: space
```

```thing
Name: space.6
Kind: token
Data:
  value: 'calc(var(--space-unit) * 6)'
Mark:
  family: space
```

```thing
Name: space.8
Kind: token
Data:
  value: 'calc(var(--space-unit) * 8)'
Mark:
  family: space
```

```thing
Name: space.10
Kind: token
Data:
  value: 'calc(var(--space-unit) * 10)'
Mark:
  family: space
```

```thing
Name: space.12
Kind: token
Data:
  value: 'calc(var(--space-unit) * 12)'
Mark:
  family: space
```

```thing
Name: space.14
Kind: token
Data:
  value: 'calc(var(--space-unit) * 14)'
Mark:
  family: space
```

```thing
Name: space.16
Kind: token
Data:
  value: 'calc(var(--space-unit) * 16)'
Mark:
  family: space
```

```thing
Name: space.page-tail
Kind: token
Data:
  value: '4rem'
Mark:
  family: space
```

## Radius

Radius — corner rounding.

```thing
Name: radius.2xl
Kind: token
Data:
  value: '16px'
Mark:
  family: radius
```

```thing
Name: radius.circle
Kind: token
Data:
  value: '50%'
Mark:
  family: radius
```

```thing
Name: radius.lg
Kind: token
Data:
  value: '8px'
Mark:
  family: radius
```

```thing
Name: radius.md
Kind: token
Data:
  value: '6px'
Mark:
  family: radius
```

```thing
Name: radius.pill
Kind: token
Data:
  value: '999px'
Mark:
  family: radius
```

```thing
Name: radius.sm
Kind: token
Data:
  value: '4px'
Mark:
  family: radius
```

```thing
Name: radius.xl
Kind: token
Data:
  value: '12px'
Mark:
  family: radius
```

```thing
Name: radius.xs
Kind: token
Data:
  value: '2px'
Mark:
  family: radius
```

## Shadow

Shadow — elevation, darkest last.

```thing
Name: shadow.1
Kind: token
Data:
  value: '0 4px 16px rgba(0,0,0,0.5)'
Mark:
  family: shadow
```

```thing
Name: shadow.2
Kind: token
Data:
  value: '0 6px 24px rgba(0,0,0,0.55)'
Mark:
  family: shadow
```

```thing
Name: shadow.3
Kind: token
Data:
  value: '0 8px 28px rgba(0,0,0,0.6)'
Mark:
  family: shadow
```

```thing
Name: shadow.soft
Kind: token
Data:
  value: '0 4px 16px rgba(0,0,0,0.12)'
Mark:
  family: shadow
```

## Weight

Weight — font weights for the variable faces.

```thing
Name: font.weight.normal
Kind: token
Data:
  value: '400'
Mark:
  family: type
```

```thing
Name: font.weight.medium
Kind: token
Data:
  value: '500'
Mark:
  family: type
```

```thing
Name: font.weight.semibold
Kind: token
Data:
  value: '600'
Mark:
  family: type
```

```thing
Name: font.weight.bold
Kind: token
Data:
  value: '700'
Mark:
  family: type
```

## Tracking

Tracking — letter-spacing, mostly for the display face.

```thing
Name: tracking.tight
Kind: token
Data:
  value: '-0.01em'
Mark:
  family: type
```

```thing
Name: tracking.normal
Kind: token
Data:
  value: '0'
Mark:
  family: type
```

```thing
Name: tracking.wide
Kind: token
Data:
  value: '0.05em'
Mark:
  family: type
```

```thing
Name: tracking.wider
Kind: token
Data:
  value: '0.1em'
Mark:
  family: type
```

## Layer

Layer — z-index tiers, lowest to highest. A layer is a tier ± offset (calc(var(--z-sticky) - 1) = just under sticky); 0–9 is local ordering inside a component, not a layer.

```thing
Name: z.base
Kind: token
Data:
  value: '1'
Mark:
  family: layer
```

```thing
Name: z.dropdown
Kind: token
Data:
  value: '10'
Mark:
  family: layer
```

```thing
Name: z.sticky
Kind: token
Data:
  value: '100'
Mark:
  family: layer
```

```thing
Name: z.overlay
Kind: token
Data:
  value: '1000'
Mark:
  family: layer
```

```thing
Name: z.modal
Kind: token
Data:
  value: '2000'
Mark:
  family: layer
```

```thing
Name: z.popover
Kind: token
Data:
  value: '200'
Mark:
  family: layer
```

```thing
Name: z.top
Kind: token
Data:
  value: '9999'
Mark:
  family: layer
```

```thing
Name: z.max
Kind: token
Data:
  value: '99999'
Mark:
  family: layer
```

## Border

Border — line widths.

```thing
Name: border.thin
Kind: token
Data:
  value: '1px'
Mark:
  family: border
```

```thing
Name: border.thick
Kind: token
Data:
  value: '2px'
Mark:
  family: border
```

## Motion

Motion — durations and easing.

```thing
Name: duration.fast
Kind: token
Data:
  value: '120ms'
Mark:
  family: motion
```

```thing
Name: duration.normal
Kind: token
Data:
  value: '200ms'
Mark:
  family: motion
```

```thing
Name: duration.slow
Kind: token
Data:
  value: '400ms'
Mark:
  family: motion
```

```thing
Name: ease.standard
Kind: token
Data:
  value: 'cubic-bezier(0.2, 0, 0, 1)'
Mark:
  family: motion
```

## Breakpoint

Breakpoint — viewport widths. Reference for scripts: a CSS @media rule cannot read a variable (tokens by resolution: ct-009).

```thing
Name: breakpoint.xs
Kind: token
Data:
  value: '480px'
Mark:
  family: breakpoint
```

```thing
Name: breakpoint.sm
Kind: token
Data:
  value: '768px'
Mark:
  family: breakpoint
```

```thing
Name: breakpoint.md
Kind: token
Data:
  value: '1024px'
Mark:
  family: breakpoint
```

```thing
Name: breakpoint.lg
Kind: token
Data:
  value: '1440px'
Mark:
  family: breakpoint
```

```thing
Name: breakpoint.xl
Kind: token
Data:
  value: '1920px'
Mark:
  family: breakpoint
```

```thing
Name: breakpoint.2xl
Kind: token
Data:
  value: '3840px'
Mark:
  family: breakpoint
```
