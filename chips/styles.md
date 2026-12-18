---
Name: styles
Kind: chip
Body:
  title: Portal CSS styles with Being-customizable variables
Mark:
  category: init
  content_type: text/css
  is_active: true
  load_order: -2
  type: css
Data:
  load_order: 20
Loc:
  realm: portal
  world:
  - all
Time:
  edited: 1797185216
Access:
  tags:
  - portal
  - init
  - styles
  - css
  - visibility: public
  visibility: public
Link:
  summoner: portal
---

# styles

The exact body served at `/init/chips/styles.css`.

```css
 /* init-styles.css - Portal styles chip
  * Being-customizable via CSS variable overrides
  * Day 00192 - Chip extraction
  */

 /* === BEING-CUSTOMIZABLE VARIABLES === */
 :root {
     /* Primary accent (Being's Crown can override).
      * Falls back through Portal's live swatch chain (set by
      * hexPalette.applyFromPortal() in being-themes.js) before the
      * hardcoded hex, so Portal edits take effect without a CSS change. */
     --sacred-accent: var(--being-accent, var(--swatch-sacred-accent));
     --sacred-red: var(--being-red, var(--swatch-terminal-red));
     --sacred-green: var(--being-green, var(--swatch-success));
     --sacred-gold: var(--being-gold, var(--swatch-subu-today));
     --sacred-orange: var(--being-orange, var(--swatch-hexcube-fire));

     /* Background tones (Being's Crown can override) */
     --bg-dark: var(--being-bg-dark, #0a0a0a);
     --bg-panel: var(--being-bg-panel, #111);
     --border-subtle: var(--being-border, #222);

     /* === PALETTE (dark default) === */
     --surface:  var(--swatch-page-surface);
     --text:     var(--swatch-page-text);
     --muted:    var(--swatch-page-muted);
     --link:     var(--swatch-page-link);
     --accent:   var(--swatch-page-accent);
     --border:   var(--swatch-chrome-border);
 }

 /* === 2D LMNL — Color tokens (dark default) === */
 :root {
     --col-bg:            var(--being-bg-dark, #0a0a0a);
     --col-bg-panel:      var(--swatch-grey-2, #121212);
     --col-bg-surface:    var(--swatch-page-surface);
     --col-bg-deep:       var(--swatch-grey-2, #121212);
     --col-bg-inset:      var(--swatch-grey-2, #121212);
     --col-bg-mylar:      var(--swatch-grey-2, #121212);

     --col-fg:            var(--swatch-page-text);
     --col-fg-dim:        var(--swatch-grey-5, #565656);
     --col-fg-muted:      var(--swatch-page-muted);
     --col-fg-faint:      var(--swatch-grey-6, #707070);
     --col-fg-on-accent:  var(--swatch-terminal-cursor);

     --col-border:        var(--swatch-chrome-border);
     --col-border-subtle: var(--swatch-grey-3, #272727);
     --col-border-key:    var(--swatch-grey-4, #3e3e3e);

     --col-accent:        var(--swatch-page-accent);
     --col-accent-gold:   var(--swatch-grey-9, #c3c3c3);
     --col-link:          var(--swatch-page-link);
     --col-danger:        var(--swatch-grey-6, #707070);

     --col-led-on:        var(--swatch-grey-9, #c3c3c3);
     --col-led-off:       var(--swatch-grey-6, #707070);
     --col-led-portal:    var(--swatch-grey-3, #272727);
     --col-led-cosmo:     var(--swatch-grey-3, #272727);
     --col-led-active:    var(--swatch-terminal-cursor);

     --col-fire:          var(--swatch-grey-7, #8b8b8b);
     --col-air:           var(--swatch-terminal-cursor);
     --col-earth:         var(--swatch-grey-7, #8b8b8b);
     --col-void:          var(--swatch-grey-10, #e1e1e1);
     --col-fire-warm:     var(--swatch-grey-8, #a7a7a7);

     --col-tl-past:       var(--swatch-chrome-success);
     --col-tl-today:      var(--swatch-grey-10, #e1e1e1);
     --col-tl-future:     var(--swatch-page-border);

     --col-display:       var(--swatch-grey-6, #707070);
     --col-display-label: var(--swatch-grey-6, #707070);
     --col-display-track: var(--swatch-grey-2, #121212);

     --col-noise-1:       var(--swatch-grey-8, #a7a7a7);
     --col-noise-2:       var(--swatch-grey-8, #a7a7a7);
     --col-noise-3:       var(--swatch-grey-7, #8b8b8b);
     --col-noise-4:       var(--swatch-grey-7, #8b8b8b);
 }

 /* === 2D LMNL — Typography, size, spacing, radius, elevation === */
 :root {
     --font-display:  'dazzle-unicase', sans-serif;
     --font-dot:      'anuparp-dot', ui-monospace, monospace;
     --font-mono:     ui-monospace, monospace;
     --font-mono-vf:  'config-mono-vf', ui-monospace, monospace;
     --font-body:     'hanken-grotesk', sans-serif;

     --text-subu:     9px;
     --text-tiny:     10px;
     --text-xs:       11px;
     --text-sm:       12px;
     --text-base:     13px;
     --text-md:       14px;
     --text-lg:       16px;
     --text-xl:       18px;
     --text-2xl:      24px;
     --text-display:  28px;
     --text-hero:     48px;

     --tracking-tight:  0;
     --tracking-normal: 0.04em;
     --tracking-wide:   0.08em;
     --tracking-label:  1px;
     --tracking-hud:    1.5px;
     --tracking-loose:  3px;

     --weight-regular:  400;
     --weight-semibold: 600;
     --weight-bold:     700;

     --r-xs:   4px;
     --r-sm:   6px;
     --r-md:   8px;
     --r-lg:   12px;
     --r-xl:   16px;
     --r-full: 999px;

     --shadow-none: none;
     --shadow-low:  0 2px 8px rgba(0,0,0,.35);
     --shadow-mid:  0 4px 16px rgba(0,0,0,.22), 0 1px 4px rgba(0,0,0,.12);
     --shadow-high: 0 4px 24px rgba(0,0,0,.60);
     --shadow-deep: 0 6px 24px rgba(0,0,0,.60), 0 2px 6px rgba(0,0,0,.40);
 }

 /* 2D LMNL — Color token light overrides */
 html.bp-palette-light {
     --col-bg:            var(--being-bg-light, #f8f8f8);
     --col-bg-panel:      var(--swatch-terminal-cursor);
     --col-bg-surface:    var(--swatch-terminal-cursor);
     --col-bg-deep:       var(--swatch-grey-11, #ffffff);
     --col-bg-inset:      var(--swatch-grey-11, #ffffff);
     --col-bg-mylar:      var(--swatch-grey-11, #ffffff);

     --col-fg:            var(--swatch-grey-2, #121212);
     --col-fg-dim:        var(--swatch-grey-5, #565656);
     --col-fg-muted:      var(--swatch-grey-6, #707070);
     --col-fg-faint:      var(--swatch-grey-8, #a7a7a7);

     --col-border:        var(--swatch-grey-9, #c3c3c3);
     --col-border-subtle: var(--swatch-grey-10, #e1e1e1);
     --col-border-key:    var(--swatch-grey-9, #c3c3c3);

     --col-accent:        var(--swatch-grey-7, #8b8b8b);
     --col-link:          var(--swatch-grey-6, #707070);

     --col-led-portal:    var(--swatch-grey-9, #c3c3c3);
     --col-led-cosmo:     var(--swatch-grey-9, #c3c3c3);
     --col-led-active:    var(--swatch-grey-2, #121212);

     --col-display-track: var(--swatch-grey-10, #e1e1e1);

     --shadow-low:  0 2px 8px rgba(0,0,0,.08);
     --shadow-mid:  0 4px 16px rgba(0,0,0,.08), 0 1px 4px rgba(0,0,0,.04);
     --shadow-high: 0 4px 24px rgba(0,0,0,.10);
     --shadow-deep: 0 6px 24px rgba(0,0,0,.10), 0 2px 6px rgba(0,0,0,.06);
 }

 /* Light palette — toggled by html.bp-palette-light (LED yellow state) */
 /* --being-bg-light can be set per-being (e.g. a subtle accent tint) */
 html.bp-palette-light {
     --bg-dark:      var(--being-bg-light, #f8f8f8);
     --bg-panel:     var(--swatch-terminal-cursor);
     --border-subtle:var(--swatch-grey-10, #e1e1e1);
     --surface:      var(--swatch-terminal-cursor);
     --text:         var(--swatch-grey-2, #121212);
     --muted:        var(--swatch-grey-6, #707070);
     --link:         var(--swatch-grey-6, #707070);
     --accent:       var(--swatch-grey-7, #8b8b8b);
     --border:       var(--swatch-grey-9, #c3c3c3);
 }
 html.bp-palette-light body { color: var(--text); }

 /* === BASE STYLES === */
 * { margin: 0; padding: 0; box-sizing: border-box; }
 html { height: 100%; height: 100dvh; background: var(--bg-dark, #333); }
 body { height: 100%; height: 100dvh;
     background: var(--bg-dark);
     font-family: var(--font-family-system-mono, ui-monospace, monospace);
     overflow: hidden;
 }

         /* 3D World Canvas - background layer */
         #world-canvas {
             position: fixed;
             top: 0;
             left: 0;
             width: 100vw;
             height: 100vh;
             z-index: 0;
             pointer-events: auto;
         }
         #world-canvas.inactive {
             opacity: 0;
             pointer-events: none;
         }
         #world-canvas.dimmed {
             opacity: 0.3;
         }

         /* World-active mode: terminal stays full, 3D shows through with dim */
         body.world-active {
             background: transparent !important;
         }
         body.world-active #terminal-container {
             background: transparent !important;
             pointer-events: none !important;  /* Click passthrough to 3D world */
         }
         body.world-active .xterm-viewport {
             background: transparent !important;
         }
         body.world-active .xterm-screen {
             background: transparent !important;
         }
         /* Keep runeboard and compose input interactive when world is active */
         body.world-active .runeboard {
             pointer-events: auto !important;
         }
         body.world-active .compose-wrapper {
             pointer-events: auto !important;
         }
         /* Re-enable terminal interaction with Shift held */
         body.world-active.terminal-focus #terminal-container {
             pointer-events: auto !important;
         }
         /* HUD layer - everything floats above world */
         .hud-layer {
             position: relative;
             z-index: 1;
         }

         #terminal-container {
             position: absolute;
             top: 0; left: 0; right: 0; bottom: 0;
             padding: var(--space-1, 4px);
             /* Allow text selection but prevent focus/input capture */
             user-select: text;
             -webkit-user-select: text;
         }
         /* Prevent terminal from capturing keyboard input */
         #terminal-container canvas { pointer-events: auto; cursor: text; }
         #terminal-container .xterm-helper-textarea { opacity: 0; position: absolute; }

         /* Rune-board */
         .runeboard {
             position: fixed;
             left: 16px; top: 16px;
             width: 340px;
             background: var(--bg-panel);
             border: var(--border-thin, 1px) solid var(--border-subtle);
             border-radius: var(--radius-lg, 8px);
             box-shadow: var(--shadow-2, 0 4px 24px rgba(0,0,0,0.6));
             z-index: var(--z-sticky, 100);
         }
         .runeboard.collapsed .runeboard-body { display: none; }

         .runeboard-header {
             display: flex;
             align-items: center;
             justify-content: space-between;
             padding: var(--space-2, 8px) var(--space-2-5, 10px);
             background: var(--bg-dark);
             border-bottom: var(--border-thin, 1px) solid var(--border-subtle);
             border-radius: var(--radius-lg, 8px) var(--radius-lg, 8px) 0 0;
             cursor: move;
         }

         /* Header Segments - Portal title + glyphs */
         .header-segments {
             display: flex;
             gap: var(--space-1-5, 6px);
             align-items: center;
         }
         .runeboard-title {
             color: var(--swatch-grey-11, #fff);
             font-family: var(--font-family-display, 'dazzle-unicase', sans-serif);
             font-weight: var(--font-weight-bold, 700);
             font-size: var(--font-size-label, 14px);
             letter-spacing: var(--tracking-wider, 1.5px);
         }
         .header-glyph {
             font-size: var(--font-size-lg, 18px);
             padding: var(--space-1-5, 6px) var(--space-2-5, 10px);
             border-radius: var(--radius-sm, 4px);
             cursor: pointer;
             position: relative;
             transition: all var(--duration-normal, 0.2s);
             border: var(--border-thin, 1px) solid transparent;
             color: var(--swatch-grey-7, #888);
         }
         .header-glyph.ghost,
         .header-glyph.void,
         .header-glyph.threshold,
         .header-glyph.presence {
             text-shadow: 0 0 6px currentColor;
         }
         .header-glyph:hover { background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 10%, transparent); }
         .header-glyph.active { border-color: currentColor; background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 10%, transparent); }
         .header-glyph.ghost { color: var(--sacred-red); }
         .header-glyph.void { color: var(--sacred-green); }
         .header-glyph.threshold { color: var(--sacred-orange); }
         .header-glyph.presence { color: var(--swatch-terminal-cursor); }

         /* Status indicator runes (bottom diagonals of wand) */
         .rune.status-indicator { text-shadow: 0 0 6px currentColor; }
         .rune.status-indicator.ghost { color: var(--sacred-red); }
         .rune.status-indicator.void { color: var(--sacred-green); }
         .rune.status-indicator.threshold { color: var(--sacred-orange); }
         .rune.status-indicator.presence { color: var(--swatch-terminal-cursor); }

         /* CSS Tooltips */
         .header-glyph::after {
             content: attr(data-tooltip);
             position: absolute;
             top: 100%;
             left: 50%;
             transform: translateX(-50%);
             margin-top: var(--space-1-5, 6px);
             background: var(--swatch-grey-2, #121212);
             border: var(--border-thin, 1px) solid var(--border-subtle);
             padding: var(--space-1, 4px) var(--space-2, 8px);
             border-radius: var(--radius-sm, 4px);
             font-size: var(--font-size-xs, 10px);
             white-space: nowrap;
             opacity: 0;
             pointer-events: none;
             transition: opacity var(--duration-normal, 0.2s);
             color: var(--swatch-grey-7, #888);
             z-index: var(--z-sticky, 100);
         }
         .header-glyph:hover::after { opacity: 1; }
         .runeboard-toggle {
             background: transparent;
             border: none;
             color: var(--swatch-grey-6, #666);
             font-size: var(--font-size-label, 14px);
             cursor: pointer;
             padding: var(--space-1, 4px) var(--space-2, 8px);
         }

         .runeboard-body { padding: 0; }

         /* Dual Grid Layout */
         .dual-grid-row {
             display: flex;
             gap: var(--space-1-5, 6px);
             padding: var(--space-1-5, 6px);
             border-radius: var(--radius-md, 6px);
             transition: background-color var(--duration-slow, 0.3s) ease, box-shadow var(--duration-slow, 0.3s) ease;
         }
         .dual-grid-row.swapped { flex-direction: row-reverse; }

         /* Plate is just the background of dual-grid-row itself */
         .rb-plate { display: none; }

         .dual-grid-row.rb-state-air {
             background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 10%, transparent);
         }
         .dual-grid-row.rb-state-earth {
             background: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 20%, transparent);
         }
         .dual-grid-row.rb-state-fire {
             background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 20%, transparent);
         }

         .wand-grid {
             flex: 1;
             display: grid;
             grid-template-columns: repeat(3, 1fr);
             grid-template-rows: repeat(3, 1fr);
             gap: var(--space-0-5, 3px);
             padding: var(--space-1, 4px);
             border-radius: var(--radius-lg, 8px);
             background: var(--bg-dark);
             transition: all var(--duration-fast, 0.15s) ease;
             user-select: none;
             -webkit-user-select: none;
             position: relative;
         }

         /* Rune Cube: Viewport + Sheet architecture - no background, buttons have their own */
         .rune-cube {
             flex: 1;
             aspect-ratio: 1;
             border-radius: var(--radius-lg, 8px);
             transition: opacity var(--duration-fast, 0.15s) ease, box-shadow var(--duration-fast, 0.15s) ease;
             user-select: none;
             -webkit-user-select: none;
             overflow: hidden;
             position: relative;
         }
         .rune-viewport {
             width: 100%;
             height: 100%;
             overflow: hidden;
             position: absolute;
             top: 0;
             left: 0;
         }
         /* HexCube Grid: 3×3 set of runes - always transparent, rune-cube handles background */
         .hexcube-grid {
             display: grid;
             grid-template-columns: repeat(3, 1fr);
             grid-template-rows: repeat(3, 1fr);
             gap: var(--space-0-5, 3px);
             padding: var(--space-1, 4px);
             width: 100%;
             height: 100%;
             box-sizing: border-box;
             background: transparent;
         }
         .rune-sheet {
             --u: 0;
             --v: 0;
             /* 3x the viewport size */
             width: 300%;
             height: 300%;
             display: grid;
             grid-template-columns: repeat(9, 1fr);
             grid-template-rows: repeat(9, 1fr);
             gap: var(--space-0-5, 2px);
             padding: var(--space-0-5, 2px);
             will-change: transform;
             transform: translate3d(
                 calc((var(--u) + 1) * -33.333%),
                 calc((1 - var(--v)) * -33.333%),
                 0
             );
             transition: transform var(--duration-normal, 0.25s) cubic-bezier(0.4, 0, 0.2, 1);
         }
         .rune-cell {
             display: flex;
             align-items: center;
             justify-content: center;
             background: var(--bg-dark);
             border: var(--border-thin, 1px) solid var(--border-subtle);
             border-radius: var(--radius-sm, 4px);
             cursor: pointer;
             color: var(--swatch-grey-9, #ccc);
             font-size: var(--font-size-md, 16px);
             transition: all var(--duration-fast, 0.12s);
         }
         .rune-cell:hover { border-color: var(--sacred-gold); background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 15%, transparent); }
         .rune-cell.active { border-color: var(--sacred-gold); background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 25%, transparent); box-shadow: 0 0 8px rgba(195,195,195,0.4) /* token: art */; }
         .rune-cell.disabled { opacity: 0.3; cursor: default; }
         .rune-cell.disabled:hover { border-color: var(--border-subtle); background: var(--bg-dark); }

         /* Unfocused = subtle dim via filter, not opacity (opacity lets plate through) */
         .wand-grid:not(.focused), .rune-cube:not(.focused) {
             filter: brightness(0.6);
         }

         /* Focused = full brightness, no background so plate shows in gaps */
         .wand-grid.focused {
             filter: brightness(1);
             background: transparent;
         }
         .rune-cube.focused {
             filter: brightness(1);
             background: transparent;
             box-shadow: inset 0 0 12px rgba(195,195,195,0.2) /* token: art */;
         }
         /* Hover = full brightness, no background so plate shows in gaps */
         .wand-grid:hover {
             filter: brightness(1);
             background: transparent;
         }
         .rune-cube:hover {
             filter: brightness(1);
             background: transparent;
             box-shadow: inset 0 0 20px rgba(195,195,195,0.35) /* token: art */;
         }
         /* Hexcube mega-grid: 3x3 of 3x3s, slides to reveal current section */
         #rune-viewport {
             position: relative;
             overflow: hidden;
         }
         .hexcube-mega-grid {
             position: absolute;
             width: 300%;
             height: 300%;
             display: grid;
             grid-template-columns: repeat(3, 1fr);
             grid-template-rows: repeat(3, 1fr);
             transition: transform var(--duration-normal, 0.25s) ease-out;
             background: transparent;
         }
         .hexcube-section {
             display: grid;
             grid-template-columns: repeat(3, 1fr);
             grid-template-rows: repeat(3, 1fr);
             gap: var(--space-0-5, 3px);
             padding: var(--space-1, 4px);
             box-sizing: border-box;
             background: transparent;
         }
         /* Dim non-current sections slightly - use filter not opacity so plate doesn't show through */
         .hexcube-section:not(.current-section) {
             filter: brightness(0.4);
         }
         .hexcube-section.current-section {
             filter: brightness(1);
         }

         /* Mobile: stack vertically, wand at bottom */
         @media (max-width: 400px) {
             .dual-grid-row {
                 flex-direction: column-reverse;
             }
             .dual-grid-row.swapped { flex-direction: column-reverse; }
         }

         /* Surface indicator - Day 00192 - Above dual-grid-row
            Border color matches path state: Earth=blue, Air=white, Fire=orange */
         .surface-indicator {
             display: block;
             padding: var(--space-2, 8px);
             font-size: var(--font-size-caption, 12px);
             color: var(--swatch-grey-7, #888);
             font-family: var(--font-family-system-mono, monospace);
             min-height: 28px;
             background: var(--bg-dark);
             border: var(--border-thick, 2px) solid var(--surface-state-color, #FFFFFF);
             border-radius: var(--radius-md, 6px);
             margin: 0 0 var(--space-1, 4px) 0;
         }

         /* Placement mode - unified path + input zone */
         .compose-area.placement-active {
             border: var(--border-thick, 2px) solid var(--accent-red, #E74C3C);
             border-radius: var(--radius-lg, 8px);
             background: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 5%, transparent);
         }
         .compose-area.placement-active .surface-indicator {
             background: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 8%, transparent);
             border-radius: var(--radius-md, 6px) var(--radius-md, 6px) 0 0;
         }
         .surface-indicator .addr-grid {
             display: grid;
             grid-template-columns: repeat(7, 1fr);
             gap: 0;
             align-items: center;
         }
         .surface-indicator .addr-col {
             display: flex;
             flex-direction: column;
             align-items: center;
             gap: var(--space-px, 1px);
             min-width: 28px;
         }
         .surface-indicator .addr-path {
             white-space: nowrap;
             min-height: 14px;
         }
         .surface-indicator .addr-label {
             white-space: nowrap;
             font-size: var(--font-size-2xs, 8px);
             opacity: 0.6;
         }

         /* State-path stacked format - multi-segment paths */
         .surface-indicator .state-path-stacked {
             display: flex;
             flex-direction: column;
             gap: var(--space-0-5, 2px);
             font-family: var(--font-family-system-mono, monospace);
             font-size: var(--font-size-sm, 13px);
         }
         .surface-indicator .state-path-row {
             display: flex;
             align-items: center;
             white-space: pre;  /* Preserve indentation spaces */
         }
         .surface-indicator .state-path-state {
             font-weight: var(--font-weight-bold, bold);
         }
         .surface-indicator .state-path-row.state-earth .state-path-state { color: var(--swatch-grey-7, #8b8b8b); }
         .surface-indicator .state-path-row.state-air .state-path-state { color: var(--swatch-terminal-cursor); }
         .surface-indicator .state-path-row.state-fire .state-path-state { color: var(--swatch-grey-8, #a7a7a7); }
         .surface-indicator .state-path-path {
             color: var(--swatch-grey-8, #AAA);
         }

         /* Arcana dropdown trigger */
         .arcana-selector {
             display: flex;
             align-items: center;
             gap: var(--space-1, 4px);
             background: var(--bg-dark);
             border: var(--border-thin, 1px) solid var(--border-subtle);
             border-radius: var(--radius-md, 5px);
             padding: var(--space-1, 5px) var(--space-2-5, 10px);
             cursor: pointer;
             color: var(--swatch-grey-9, #ccc);
             font-size: var(--font-size-caption, 11px);
             transition: all var(--duration-fast, 0.12s);
             position: relative;
         }
         .arcana-selector:hover { border-color: var(--sacred-gold); }
         .arcana-selector.open { border-color: var(--sacred-gold); background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 8%, transparent); }
         .arcana-selector .glyph { font-size: var(--font-size-label, 14px); }
         .arcana-selector .name { flex: 1; }
         .arcana-selector .arrow { font-size: var(--font-size-2xs, 8px); color: var(--swatch-grey-6, #666); transition: transform var(--duration-normal, 0.2s); }
         .arcana-selector.open .arrow { transform: rotate(180deg); }

         /* Arcana dropdown menu */
         .arcana-dropdown {
             position: absolute;
             top: 100%;
             left: 0;
             margin-top: var(--space-1, 4px);
             background: var(--bg-panel);
             border: var(--border-thin, 1px) solid var(--border-subtle);
             border-radius: var(--radius-md, 6px);
             min-width: 160px;
             max-height: 300px;
             overflow-y: auto;
             opacity: 0;
             pointer-events: none;
             transform: translateY(-8px);
             transition: opacity var(--duration-fast, 0.15s), transform var(--duration-fast, 0.15s);
             z-index: var(--z-popover, 200);
             box-shadow: var(--shadow-1, 0 4px 16px rgba(0,0,0,0.5));
         }
         .arcana-dropdown.open { opacity: 1; pointer-events: auto; transform: translateY(0); }

         .arcana-dropdown-item {
             display: flex;
             align-items: center;
             gap: var(--space-2, 8px);
             padding: var(--space-2, 8px) var(--space-3, 12px);
             cursor: pointer;
             color: var(--swatch-grey-8, #aaa);
             font-size: var(--font-size-caption, 11px);
             border-bottom: var(--border-thin, 1px) solid var(--border-subtle);
             transition: all var(--duration-fast, 0.1s);
         }
         .arcana-dropdown-item:last-child { border-bottom: none; }
         .arcana-dropdown-item:hover { background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 10%, transparent); color: var(--swatch-grey-11, #fff); }
         .arcana-dropdown-item.active { background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 15%, transparent); color: var(--sacred-gold); }
         .arcana-dropdown-item .glyph { font-size: var(--font-size-label, 14px); }
         .arcana-dropdown-item .name { flex: 1; }
         .arcana-dropdown-item .rune-preview {
             display: flex;
             gap: var(--space-0-5, 2px);
             font-size: var(--font-size-xs, 10px);
             opacity: 0.6;
         }

         /* Rune items - square gem/chip style */
         .rune {
             display: flex;
             align-items: center;
             justify-content: center;
             aspect-ratio: 1;
             background: var(--bg-dark);
             border: var(--border-thin, 1px) solid var(--border-subtle);
             border-radius: var(--radius-md, 6px);
             padding: var(--space-1, 4px);
             cursor: pointer;
             color: var(--swatch-grey-9, #ccc);
             transition: all var(--duration-fast, 0.12s);
             position: relative;
         }
         .rune:hover {
             border-color: var(--sacred-gold);
             background: var(--swatch-grey-2, #121212);
         }
         .rune:active { transform: scale(0.94); }
         .rune.ready-to-activate { animation: rune-pulse 1.5s ease-in-out infinite /* token: art */; border-color: var(--sacred-green) !important; box-shadow: 0 0 12px var(--sacred-green) /* token: art */; }
         @keyframes rune-pulse { 0%, 100% { opacity: 1; box-shadow: 0 0 8px var(--sacred-green) /* token: art */; } 50% { opacity: 0.85; box-shadow: 0 0 16px var(--sacred-green) /* token: art */; } }
         .rune .glyph { font-size: var(--font-size-lg, 18px); }

         /* Rune type colors: Fire (immediate) vs Chip (input required) - solid backgrounds */
         .rune.rune-fire {
             border-color: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 40%, transparent);
             background: var(--bg-dark);
         }
         .rune.rune-fire:hover {
             border-color: var(--sacred-red);
             background: var(--swatch-grey-2, #121212);
             box-shadow: 0 0 8px rgba(139,139,139,0.3) /* token: art */;
         }

         .rune.rune-chip {
             border-color: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 40%, transparent);
             background: var(--bg-dark);
         }
         .rune.rune-chip:hover {
             border-color: var(--sacred-gold);
             background: var(--swatch-grey-2, #121212);
             box-shadow: 0 0 8px rgba(195,195,195,0.3) /* token: art */;
         }

         .rune.auth-required { opacity: 0.35; cursor: not-allowed; }
         .rune.auth-required.authenticated { opacity: 1; cursor: pointer; }
         .rune.vessel-auth-required { opacity: 0.5; }
         .rune.terminal-unavailable { opacity: 0.3; cursor: not-allowed; }
         .rune.from-other-arcana { border-style: dashed; opacity: 0.8; }

         /* Sacred runes (stem) - solid background so plate shows behind, not through */
         .rune.rune-sacred {
             background: var(--bg-dark);
             border-color: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 10%, transparent);
         }
         .rune.rune-sacred .glyph {
             font-size: var(--font-size-lg, 20px);
             color: var(--swatch-grey-6, #666);
         }
         .rune.rune-sacred:hover {
             background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 5%, transparent);
             border-color: var(--swatch-grey-4, #444);
         }
         .rune.rune-sacred:hover .glyph { color: var(--swatch-grey-11, #fff); }
         .rune.rune-sacred.primed { animation: double-tap-pulse var(--duration-slow, 0.4s) ease-in-out infinite; }
         .rune.rune-sacred.triple-primed { animation: triple-tap-pulse var(--duration-slow, 0.3s) ease-in-out infinite; }

         /* State button colors - elemental mapping, persistent LED glow */
         .rune.rune-sacred.state-sealed,
         .rune.rune-sacred.state-sealed:hover {
             border-color: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 60%, transparent) !important;
             background: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 20%, transparent) !important;
         }
         .rune.rune-sacred.state-sealed .glyph { color: var(--swatch-grey-7, #8b8b8b) !important; }
         .rune.rune-sacred.state-sealed:hover {
             background: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 30%, transparent) !important;
             border-color: var(--swatch-grey-7, #8b8b8b) !important;
         }

         .rune.rune-sacred.state-active,
         .rune.rune-sacred.state-active:hover {
             border-color: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 35%, transparent) !important;
             background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 10%, transparent) !important;
         }
         .rune.rune-sacred.state-active .glyph { color: var(--swatch-terminal-cursor) !important; }
         .rune.rune-sacred.state-active:hover {
             background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 18%, transparent) !important;
             border-color: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 60%, transparent) !important;
         }

         .rune.rune-sacred.state-potential,
         .rune.rune-sacred.state-potential:hover {
             border-color: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 60%, transparent) !important;
             background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 20%, transparent) !important;
         }
         .rune.rune-sacred.state-potential .glyph { color: var(--swatch-grey-8, #a7a7a7) !important; }
         .rune.rune-sacred.state-potential:hover {
             background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 30%, transparent) !important;
             border-color: var(--swatch-grey-8, #a7a7a7) !important;
         }

         /* Board Mode button colors - match plate colors, persist on rollout */
         .rune.rune-sacred.mode-earth,
         .rune.rune-sacred.mode-earth:hover {
             border-color: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 60%, transparent) !important;
             background: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 20%, transparent) !important;
         }
         .rune.rune-sacred.mode-earth .glyph { color: var(--swatch-grey-7, #8b8b8b) !important; }
         .rune.rune-sacred.mode-earth:hover {
             background: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 30%, transparent) !important;
             border-color: var(--swatch-grey-7, #8b8b8b) !important;
         }

         .rune.rune-sacred.mode-air,
         .rune.rune-sacred.mode-air:hover {
             border-color: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 35%, transparent) !important;
             background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 10%, transparent) !important;
         }
         .rune.rune-sacred.mode-air .glyph { color: var(--swatch-terminal-cursor) !important; }
         .rune.rune-sacred.mode-air:hover {
             background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 18%, transparent) !important;
             border-color: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 60%, transparent) !important;
         }

         .rune.rune-sacred.mode-fire,
         .rune.rune-sacred.mode-fire:hover {
             border-color: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 60%, transparent) !important;
             background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 20%, transparent) !important;
         }
         .rune.rune-sacred.mode-fire .glyph { color: var(--swatch-grey-8, #a7a7a7) !important; }
         .rune.rune-sacred.mode-fire:hover {
             background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 30%, transparent) !important;
             border-color: var(--swatch-grey-8, #a7a7a7) !important;
         }

         @keyframes air-pulse { 0%, 100% { background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 5%, transparent); } 50% { background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 15%, transparent); } }
         @keyframes double-tap-pulse { 0%, 100% { background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 10%, transparent); } 50% { background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 30%, transparent); } }
         @keyframes triple-tap-pulse { 0%, 100% { background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 20%, transparent); } 50% { background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 50%, transparent); } }

         /* Navigation runes (arrows in hexcube) - deprecated, nav removed from cube */
         .rune.rune-nav {
             background: var(--bg-dark);
             border-color: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 30%, transparent);
         }
         .rune.rune-nav .glyph {
             font-size: var(--font-size-lg, 18px);
             color: var(--color-052_35-0_053-284_4, #668);
         }
         .rune.rune-nav:hover {
             background: var(--swatch-grey-2, #121212);
             border-color: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 60%, transparent);
         }
         .rune.rune-nav:hover .glyph { color: var(--color-077_08-0_121-283_2, #aaf); }
         .rune.rune-nav .addr {
             display: block;
             font-size: var(--font-size-xs, 10px);
             color: var(--color-040_17-0_057-283_5, #446);
             margin-top: var(--space-0-5, 2px);
         }
         .rune.rune-nav:hover .addr { color: var(--color-063_89-0_051-284_9, #88a); }
         .rune.rune-selected {
             background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 15%, transparent) !important;
             border-color: var(--sacred-gold) !important;
         }
         .rune.rune-selected .glyph { color: var(--sacred-gold) !important; }
         .rune.rune-selected .addr { color: var(--color-072_90-0_047-107_5, #aa8) !important; }

         /* Day 00189 Navigation Colors - button color = level you're navigating INTO - solid backgrounds */
         .rune.rune-nav .nav-glyph { font-size: var(--font-size-md, 16px); font-weight: var(--font-weight-bold, bold); }

         /* HexCube = purple (var(--swatch-grey-6, #707070)) */
         .rune.nav-hexcube { border-color: color-mix(in srgb, var(--swatch-grey-6, #707070) 40%, transparent); }
         .rune.nav-hexcube .nav-glyph { color: var(--swatch-grey-6, #707070); }
         .rune.nav-hexcube:hover { background: var(--swatch-grey-2, #121212); border-color: var(--swatch-grey-6, #707070); }

         /* Cube = green (var(--swatch-grey-7, #8b8b8b)) */
         .rune.nav-cube { border-color: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 40%, transparent); }
         .rune.nav-cube .nav-glyph { color: var(--swatch-grey-7, #8b8b8b); }
         .rune.nav-cube:hover { background: var(--swatch-grey-2, #121212); border-color: var(--swatch-grey-7, #8b8b8b); }

         /* Cluster = orange (var(--swatch-ache-identity)) */
         .rune.nav-cluster { border-color: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 40%, transparent); }
         .rune.nav-cluster .nav-glyph { color: var(--swatch-ache-identity); }
         .rune.nav-cluster:hover { background: var(--swatch-grey-2, #121212); border-color: var(--swatch-ache-identity); }

         /* Set = red (var(--swatch-grey-7, #8b8b8b)) */
         .rune.nav-set { border-color: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 40%, transparent); }
         .rune.nav-set .nav-glyph { color: var(--swatch-grey-7, #8b8b8b); }
         .rune.nav-set:hover { background: var(--swatch-grey-2, #121212); border-color: var(--swatch-grey-7, #8b8b8b); }

         /* Node = light blue (var(--swatch-grey-7, #8b8b8b)) */
         .rune.nav-node { border-color: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 40%, transparent); }
         .rune.nav-node .nav-glyph { color: var(--swatch-grey-7, #8b8b8b); }
         .rune.nav-node:hover { background: var(--swatch-grey-2, #121212); border-color: var(--swatch-grey-7, #8b8b8b); }

         /* Array = white (var(--swatch-terminal-cursor)) */
         .rune.nav-array { border-color: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 40%, transparent); }
         .rune.nav-array .nav-glyph { color: var(--swatch-terminal-cursor); }
         .rune.nav-array:hover { background: var(--swatch-grey-2, #121212); border-color: var(--swatch-terminal-cursor); }

         /* Disabled runes */
         .rune.rune-disabled {
             opacity: 0.2;
             cursor: default;
         }
         .rune.rune-disabled:hover {
             border-color: var(--border-subtle);
             background: var(--bg-dark);
         }

         /* Action runes (state toggle etc) */
         .rune.rune-action {
             border-color: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 20%, transparent);
         }
         .rune.rune-action:hover {
             border-color: var(--swatch-grey-11, #fff);
             background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 10%, transparent);
         }
         .rune.rune-action.active {
             border-color: var(--swatch-grey-11, #fff);
             background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 15%, transparent);
         }
         .rune.rune-action.active .glyph { color: var(--swatch-grey-11, #fff); }


         .compose-area { padding: var(--space-1-5, 6px); }
         .compose-input {
             width: 100%;
             background: var(--swatch-grey-0, #000);
             border: var(--border-thin, 1px) solid var(--border-subtle);
             border-radius: var(--radius-sm, 4px);
             color: var(--swatch-grey-11, #fff);
             font-family: inherit;
             font-size: var(--font-size-sm, 13px);
             padding: var(--space-2, 8px) var(--space-2-5, 10px);
             resize: none;
             min-height: 80px;
             max-height: 150px;
             outline: none;
         }
         .compose-input:focus { border-color: var(--sacred-red); }
         .compose-input::placeholder { color: var(--swatch-grey-4, #444); transition: opacity var(--duration-slow, 0.4s) ease; }
         .compose-input.placeholder-fade::placeholder { opacity: 0; }

         /* Message center */
         .compose-wrapper {
             position: relative;
             width: 100%;
             background: var(--swatch-grey-0, #000);
             border: var(--border-thin, 1px) solid var(--border-subtle);
             border-radius: var(--radius-md, 6px);
             padding: var(--space-2-5, 10px);
             display: flex;
             flex-direction: column;
             gap: var(--space-2, 8px);
         }
         .compose-wrapper:focus-within { border-color: var(--sacred-red); }
         .compose-input-row {
             display: flex;
             align-items: flex-start;
             gap: var(--space-1, 4px);
             min-height: 70px;
         }
         .compose-wrapper .compose-input {
             flex: 1;
             min-width: 100px;
             background: transparent;
             border: none;
             padding: 0;
             min-height: 70px;
             max-height: 120px;
             resize: none;
         }
         .compose-wrapper .compose-input:focus { border-color: transparent; outline: none; }
         .compose-wrapper.command-mode .compose-input { color: var(--swatch-grey-11, #fff); caret-color: var(--sacred-gold); }
         .compose-prefix {
             color: var(--swatch-grey-6, #666);
             font-size: var(--font-size-sm, 13px);
             white-space: nowrap;
             padding-top: var(--space-0-5, 2px);
         }
         .compose-prefix:empty { display: none; }
         .compose-prefix .cmd { color: var(--sacred-red); }
         .compose-prefix .chip {
             display: inline-block;
             background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 20%, transparent);
             border: var(--border-thin, 1px) solid var(--sacred-gold);
             border-radius: var(--radius-sm, 3px);
             padding: var(--space-px, 1px) var(--space-1-5, 6px);
             margin: 0 var(--space-0-5, 2px);
             color: var(--sacred-gold);
             font-size: var(--font-size-caption, 11px);
             cursor: pointer;
         }
         .compose-prefix .chip:hover { background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 35%, transparent); }
         .compose-prefix .chip.filled { background: var(--sacred-gold); color: var(--swatch-grey-0, #000); }
         .compose-actions {
             display: flex;
             justify-content: flex-end;
             gap: var(--space-2, 8px);
         }

         .input-chip {
             display: inline-flex;
             align-items: center;
             background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 15%, transparent);
             border: var(--border-thin, 1px) solid var(--sacred-gold);
             border-radius: var(--radius-sm, 4px);
             padding: var(--space-0-5, 2px) var(--space-2, 8px);
             font-size: var(--font-size-caption, 12px);
             color: var(--sacred-gold);
             cursor: pointer;
             transition: all var(--duration-fast, 0.15s);
         }
         .input-chip:hover {
             background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 25%, transparent);
         }
         .input-chip.active {
             background: var(--sacred-gold);
             color: var(--swatch-grey-0, #000);
         }
         .input-chip .chip-label { margin-right: var(--space-1, 4px); opacity: 0.7; font-size: var(--font-size-xs, 10px); }
         .input-chip .chip-value { font-family: inherit; }
         .input-chip .chip-placeholder { opacity: 0.6; font-style: italic; }

         /* Clickable commands in placeholder messages */
         .placeholder-cmd {
             color: var(--sacred-gold);
             cursor: pointer;
             text-decoration: underline;
         }
         .compose-send {
             background: var(--sacred-red);
             border: none;
             color: var(--swatch-grey-11, #fff);
             padding: var(--space-1-5, 6px) var(--space-3-5, 14px);
             border-radius: var(--radius-sm, 4px);
             font-family: inherit;
             font-size: var(--font-size-caption, 12px);
             cursor: pointer;
         }
         .compose-send:hover { background: var(--swatch-grey-8, #a7a7a7); }
         .compose-send:disabled { background: var(--swatch-grey-4, #333); color: var(--swatch-grey-6, #666); cursor: not-allowed; }
         .compose-clear {
             background: transparent;
             border: var(--border-thin, 1px) solid var(--border-subtle);
             color: var(--swatch-grey-6, #666);
             padding: var(--space-1-5, 6px) var(--space-3, 12px);
             border-radius: var(--radius-sm, 4px);
             font-family: inherit;
             font-size: var(--font-size-caption, 12px);
             cursor: pointer;
         }
         .compose-clear:hover { border-color: var(--swatch-grey-4, #444); color: var(--swatch-grey-8, #999); }

         /* Elemental Wand - D-pad for glyph input */
         .wand {
             display: grid;
             grid-template-areas:
                 "state fire  rsv"
                 "zero  air   one"
                 "bang  earth slash";
             grid-template-columns: 32px 32px 32px;
             grid-template-rows: 32px 32px 32px;
             gap: var(--space-0-5, 2px);
             padding: var(--space-1, 4px);
             background: color-mix(in srgb, var(--swatch-grey-2, #141414) 80%, transparent);
             border-radius: var(--radius-md, 6px);
             flex-shrink: 0;
         }
         .wand-btn {
             width: 32px;
             height: 32px;
             border: var(--border-thin, 1px) solid var(--swatch-grey-4, #333);
             border-radius: var(--radius-sm, 4px);
             background: var(--swatch-grey-2, #121212);
             color: var(--swatch-grey-7, #888);
             font-size: var(--font-size-md, 16px);
             cursor: pointer;
             display: flex;
             align-items: center;
             justify-content: center;
             transition: all var(--duration-fast, 0.15s) ease;
         }
         .wand-btn:hover {
             border-color: var(--swatch-grey-5, #555);
             color: var(--swatch-grey-11, #fff);
         }
         .wand-btn:active {
             background: var(--swatch-grey-4, #333);
             transform: scale(0.95);
         }
         .wand-btn.fire { grid-area: fire; color: var(--color-074_75-0_165-047_9, #f84); }
         .wand-btn.air { grid-area: air; color: var(--swatch-grey-11, #fff); }
         .wand-btn.earth { grid-area: earth; color: var(--color-069_12-0_135-125_3, #8a4); }
         .wand-btn.zero { grid-area: zero; color: var(--swatch-grey-6, #666); }
         .wand-btn.one { grid-area: one; color: var(--swatch-grey-11, #fff); }
         .wand-btn.bang { grid-area: bang; color: var(--sacred-gold); }
         .wand-btn.slash { grid-area: slash; color: var(--sacred-gold); }
         .wand-btn.state { grid-area: state; color: var(--swatch-grey-7, #888); }
         .wand-btn.state.active { color: var(--swatch-grey-11, #fff); background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 15%, transparent); }
         .wand-btn.rsv { grid-area: rsv; color: var(--swatch-grey-4, #333); cursor: default; }
         .wand-btn.fire:hover { background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 20%, transparent); }
         .wand-btn.air:hover { background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 10%, transparent); }
         .wand-btn.air.primed { animation: air-pulse 0.5s ease-in-out infinite /* token: art */; }
         @keyframes air-pulse { 0%, 100% { background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 10%, transparent); } 50% { background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 25%, transparent); } }
         .wand-btn.earth:hover { background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 20%, transparent); }
         .wand-btn.bang:hover, .wand-btn.slash:hover { background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 20%, transparent); }
         .wand-btn.state:hover { background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 10%, transparent); }
         .wand-btn.disabled { color: var(--swatch-grey-4, #333); cursor: default; }
         .wand-btn.disabled:hover { background: transparent; }
         /* Non-sacred runes (emoji) on surfaces */
         .wand-btn.rune-fire { border-color: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 40%, transparent); background: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 8%, transparent); }
         .wand-btn.rune-fire:hover { border-color: var(--sacred-red); background: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 20%, transparent); }
         .wand-btn.rune-chip { border-color: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 40%, transparent); background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 8%, transparent); }
         .wand-btn.rune-chip:hover { border-color: var(--sacred-gold); background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 20%, transparent); }

         @media (max-width: 768px) {
             .runeboard { width: 300px; top: 20px; left: 50%; transform: translateX(-50%); }
         }

         /* Drawer - slides from runeboard */
         .runeboard-drawer {
             position: absolute;
             left: 0; right: 0;
             background: color-mix(in srgb, var(--swatch-grey-2, #0a0a0a) 98%, transparent);
             border: var(--border-thin, 1px) solid var(--border-subtle);
             border-radius: var(--radius-lg, 8px);
             max-height: 300px;
             overflow-y: auto;
             opacity: 0;
             pointer-events: none;
             transition: transform var(--duration-normal, 0.2s) ease, opacity var(--duration-normal, 0.2s) ease;
             z-index: calc(var(--z-sticky, 100) - 1);
         }
         .runeboard-drawer.open { opacity: 1; pointer-events: auto; }
         .runeboard-drawer.from-top {
             bottom: 100%;
             margin-bottom: var(--space-2, 8px);
             transform: translateY(10px);
         }
         .runeboard-drawer.from-top.open { transform: translateY(0); }
         .runeboard-drawer.from-bottom {
             top: 100%;
             margin-top: var(--space-2, 8px);
             transform: translateY(-10px);
         }
         .runeboard-drawer.from-bottom.open { transform: translateY(0); }

         .drawer-header {
             display: flex;
             justify-content: space-between;
             align-items: center;
             padding: var(--space-2-5, 10px) var(--space-3, 12px);
             border-bottom: var(--border-thin, 1px) solid var(--border-subtle);
             position: sticky;
             top: 0;
             background: color-mix(in srgb, var(--swatch-grey-2, #0a0a0a) 98%, transparent);
         }
         .drawer-title {
             font-size: var(--font-size-caption, 12px);
             color: var(--sacred-gold);
             text-transform: uppercase;
             letter-spacing: var(--tracking-wider, 1px);
         }
         .drawer-close {
             background: none;
             border: none;
             color: var(--swatch-grey-6, #666);
             font-size: var(--font-size-md, 16px);
             cursor: pointer;
             padding: 0 var(--space-1, 4px);
         }
         .drawer-close:hover { color: var(--swatch-grey-11, #fff); }

         .drawer-content { padding: var(--space-2-5, 10px) var(--space-3, 12px); }

         .drawer-section { margin-bottom: var(--space-3, 12px); }
         .drawer-section:last-child { margin-bottom: 0; }
         .drawer-section-title {
             font-size: var(--font-size-xs, 10px);
             color: var(--swatch-grey-6, #666);
             text-transform: uppercase;
             letter-spacing: var(--tracking-wider, 1px);
             margin-bottom: var(--space-1-5, 6px);
         }

         .drawer-item {
             display: flex;
             align-items: center;
             gap: var(--space-2, 8px);
             padding: var(--space-2, 8px) var(--space-2-5, 10px);
             background: var(--bg-dark);
             border: var(--border-thin, 1px) solid var(--border-subtle);
             border-radius: var(--radius-sm, 4px);
             margin-bottom: var(--space-1-5, 6px);
             color: var(--swatch-grey-9, #ccc);
             font-size: var(--font-size-caption, 12px);
             text-decoration: none;
             transition: all var(--duration-fast, 0.1s);
         }
         .drawer-item:hover {
             border-color: var(--sacred-gold);
             background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 8%, transparent);
             color: var(--swatch-grey-11, #fff);
         }
         .drawer-item .glyph { font-size: var(--font-size-label, 14px); }
         .drawer-item .label { flex: 1; }
         .drawer-item .meta { color: var(--swatch-grey-5, #555); font-size: var(--font-size-xs, 10px); }

         .drawer-token {
             font-family: var(--font-family-system-mono, monospace);
             font-size: var(--font-size-caption, 11px);
             background: var(--swatch-grey-0, #000);
             padding: var(--space-1-5, 6px) var(--space-2, 8px);
             border-radius: var(--radius-sm, 4px);
             word-break: break-all;
             color: var(--swatch-grey-7, #888);
             margin-bottom: var(--space-2, 8px);
         }
         .drawer-btn {
             background: var(--bg-dark);
             border: var(--border-thin, 1px) solid var(--border-subtle);
             color: var(--swatch-grey-7, #888);
             padding: var(--space-1-5, 6px) var(--space-3, 12px);
             border-radius: var(--radius-sm, 4px);
             font-family: inherit;
             font-size: var(--font-size-caption, 11px);
             cursor: pointer;
             margin-right: var(--space-1-5, 6px);
         }
         .drawer-btn:hover { border-color: var(--swatch-grey-4, #444); color: var(--swatch-grey-9, #ccc); }
         .drawer-btn.danger:hover { border-color: var(--sacred-red); color: var(--sacred-red); }


 
```
