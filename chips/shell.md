---
Name: shell
Kind: chip
Body:
  title: Main Portal shell - monolith chip containing full init page
Mark:
  category: shell
  complexity_level: complex
  content_type: text/html
  injection_target: body
  is_active: true
  type: vanilla_js
Loc:
  realm: portal
Time:
  edited: 1797460349
Access:
  tags:
  - portal
  - init
  - shell
  - visibility: public
  visibility: public
Link:
  summoner: portal
  synced_to:
  - hexperiment
  - hexlet
---

# shell

The exact body served at `/init/chips/shell.html`.

```html
 <!DOCTYPE html>
 <html lang="en">
 <head>
     <!-- Sacred GTM Analytics -->
     <script src="/init/chips/gtm.js"></script>
     <meta charset="UTF-8">
     <meta name="viewport" content="width=device-width, initial-scale=1.0">
     <title>🜃 HexOS Portal</title>
     <link rel="stylesheet" href="https://use.typekit.net/emk4feu.css">
     <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/xterm@5.3.0/css/xterm.css" />
     <!-- Three.js for 3D World rendering -->
     <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
     <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
     <!-- Wisp System - Day 00187 -->
     <script src="/init/wisps/flight-path.js"></script>
     <script src="/init/wisps/wisp.js"></script>
     <script src="/init/wisps/wisp-manager.js"></script>
     <script src="/init/wisps/wisp-bindings.js"></script>
     <!-- Being-specific overrides (injected by route handler based on Crown) -->
     <style id="being-overrides">
         /* Being's Crown can override these via route injection */
         :root {
             /* --being-accent: #00ff00; */
             /* --being-bg-dark: #001100; */
         }
     </style>
     <!-- Portal styles chip -->
     <link rel="stylesheet" href="/init/chips/styles.css">
     <!-- Being theme system (loads Crown-specific colors) -->
     <script src="/init/chips/being-themes.js"></script>
 </head>
 <body>
     <!-- 3D World Canvas - background layer (Three.js renders here) -->
     <div id="world-canvas" class="inactive"></div>

     <!-- Subu Tooltip - shows glob/day info on hover -->
     <div id="subu-tooltip" style="position:fixed; background:color-mix(in srgb, var(--swatch-grey-0, #000000) 90%, transparent); color:var(--swatch-grey-11, #fff); padding:var(--space-2-5, 10px) var(--space-3-5, 14px); border-radius:var(--radius-md, 6px); font-size:var(--font-size-caption, 12px); pointer-events:none; z-index:var(--z-top, 9999); display:none; border:var(--border-thin, 1px) solid var(--swatch-grey-4, #444); font-family:var(--font-family-system-mono, 'JetBrains Mono',monospace);">
         <div class="tooltip-day" style="color:var(--color-096_80-0_211-109_8, #ffff00); font-weight:var(--font-weight-bold, bold); font-size:var(--font-size-label, 14px);">Day 00191</div>
         <div class="tooltip-range" style="color:var(--swatch-grey-8, #aaa); font-size:var(--font-size-caption, 11px); margin-top:var(--space-0-5, 2px);"></div>
         <div class="tooltip-type" style="color:var(--swatch-accent-cyan, #00ffff); font-size:var(--font-size-xs, 10px); text-transform:uppercase; margin-top:var(--space-1, 4px);">TODAY</div>
     </div>

     <div id="terminal-container" class="hud-layer"></div>

     <!-- RB1 is legacy; RB2 (runeboard_II.js) is sovereign. Hide RB1 from first paint
          so it never flashes before runeboard_II.js parses and suppresses it. -->
     <div class="runeboard" id="runeboard" style="display:none">
         <div class="runeboard-drawer" id="runeboard-drawer"></div>
         <div class="runeboard-header" id="runeboard-header">
             <div class="header-segments" id="header-segments"></div>
             <button class="runeboard-toggle" id="runeboard-toggle">▼</button>
         </div>
         <div class="runeboard-body">
             <div class="compose-area" id="compose-area">
                 <!-- Surface indicator: Path on top, labels beneath -->
                 <div class="surface-indicator" id="surface-indicator">
                     <div class="addr-grid" id="addr-grid"></div>
                 </div>
                 <div class="compose-wrapper" id="compose-wrapper">
                     <div class="compose-input-row">
                         <span class="compose-prefix" id="compose-prefix"></span>
                         <textarea class="compose-input" id="compose-input" placeholder="" rows="1"></textarea>
                     </div>
                     <div class="compose-actions">
                         <button class="compose-clear" id="compose-clear">Clear</button>
                         <button class="compose-send" id="compose-send">▲ Send ⏎</button>
                     </div>
                 </div>
             </div>
             <div class="dual-grid-row" id="dual-grid-row">
                 <div class="wand-grid" id="wand-grid"></div>
                 <div class="rune-cube" id="rune-cube">
                     <div class="rune-viewport" id="rune-viewport">
                         <!-- Sheet rendered dynamically -->
                     </div>
                 </div>
             </div>
         </div>
     </div>

     <script src="https://cdn.jsdelivr.net/npm/xterm@5.3.0/lib/xterm.js"></script>
     <script src="https://cdn.jsdelivr.net/npm/xterm-addon-fit@0.8.0/lib/xterm-addon-fit.js"></script>
     <script src="https://cdn.jsdelivr.net/npm/xterm-addon-web-links@0.9.0/lib/xterm-addon-web-links.js"></script>

     <!-- Portal JS Chips - Day 00192 (served from database) -->
     <script src="/init/chips/state.js"></script>
     <script src="/init/chips/world.js"></script>
     <script src="/init/chips/runeboard.js"></script>
     <script src="/init/chips/terminal.js"></script>

     <!-- Runeboard II — anime.js required for RB2 animations -->
     <script src="https://cdnjs.cloudflare.com/ajax/libs/animejs/3.2.2/anime.min.js"></script>
     <!-- Runeboard II — load everywhere -->
     <script src="/init/chips/runeboard_II.js"></script>
     <script src="/init/chips/capture.js" defer></script>

     <script>
         // Initialization - calls functions from chip files
         document.addEventListener('DOMContentLoaded', function() {
             // Initialize UI
             renderHeaderSegments();
             renderBothGrids();
             bindContainerClicks();
             updateSendButton();
             startPlaceholderRotation();

             // Start WebSocket connection
             connect();

             // Auto-init world: default to hexcube, or use ?world= param
             var params = new URLSearchParams(window.location.search);
             var worldParam = params.get("world") || "hexcube";
             setTimeout(function() {
                 showWorld(worldParam);
                 if (worldParam === "hexcube") {
                     setTimeout(function() {
                         highlightCurrentPosition();
                     }, 300);
                 }
             }, 500);

             // Start address typewriter
             setTimeout(startAddressTypewriter, 500);
         });
     </script>
 </body>
 </html>
```
