---
Name: gateway-shell
Kind: chip
Body:
  title: Self-aware gateway HTML for domain routing
Mark:
  category: gateway
  content_type: text/html
  injection_target: body
  type: raw_html
Loc:
  realm: portal
Time:
  edited: 1797460349
Access:
  visibility: public
Link:
  summoner: portal
  synced_to:
  - hexperiment
  - hexlet
---

# gateway-shell

The exact body served at `/init/chips/gateway-shell.html`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="hexcraft-identity" content="gateway-shell-v4-portal-hexlet.local">
  <title>Loading...</title>
  <link rel="stylesheet" href="https://use.typekit.net/emk4feu.css">
  <link rel="stylesheet" href="https://unpkg.com/@phosphor-icons/web@2.1.1/src/fill/style.css">
  <link rel="stylesheet" href="https://unpkg.com/@phosphor-icons/web@2.1.1/src/regular/style.css">
  <script src="/init/chips/gtm.js"></script>
  <script src="/init/chips/nav-menu.js"></script>
  <script src="/init/chips/page-meta.js"></script>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    /* ct-012 (Day 00551): the home page scrolls. styles.css pins html/body to one screen
       (100dvh + overflow:hidden) for the app-shell views; this page is a document, so it
       grows with its content. <html> keeps no overflow of its own — only <body> clips
       sideways — or phones can't swipe it. */
    html { height: auto !important; }
    body { height: auto !important; overflow-x: clip !important; overflow-y: visible !important; }
    body {
      font-family: var(--font-family-body, 'hanken-grotesk', sans-serif);
      background: linear-gradient(135deg, var(--swatch-grey-2, #0a0a0a), var(--color-022_84-0_038-282_9, #1a1a2e));
      color: var(--swatch-grey-11, #fff);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
      text-align: center;
      padding: var(--space-12, 3rem) var(--space-4, 1rem);
    }
    .container { width: 100%; max-width: 700px; }
    .glyph { font-size: var(--font-size-4xl, 3rem); margin-bottom: var(--space-4, 1rem); animation: pulse 2s infinite /* token: art */; color: var(--swatch-accent-rose, #e94560); }
    @keyframes pulse { 0%, 100% { opacity: 0.5; } 50% { opacity: 1; } }
    h1 { font-family: var(--font-family-display, 'dazzle-unicase', sans-serif); font-size: var(--font-size-2xl, 2rem); color: var(--swatch-accent-rose, #e94560); margin-bottom: var(--space-2, 0.5rem); }
    .page-desc { color: var(--swatch-grey-7, #888); font-size: var(--font-size-label, 0.9rem); margin-bottom: var(--space-8, 2rem); line-height: 1.6; max-width: 500px; margin-left: auto; margin-right: auto; }
    .enter-btn {
      background: var(--swatch-accent-rose, #e94560);
      color: var(--swatch-grey-11, #fff);
      border: none;
      padding: var(--space-3, 0.75rem) var(--space-8, 2rem);
      font-family: var(--font-family-body, 'hanken-grotesk', sans-serif);
      font-size: var(--font-size-md, 1rem);
      border-radius: var(--radius-sm, 4px);
      cursor: pointer;
      transition: all var(--duration-slow, 0.3s);
      text-decoration: none;
      display: inline-block;
      margin-bottom: var(--space-8, 2rem);
    }
    .enter-btn:hover { background: var(--color-071_83-0_181-010_0, #ff6b8a); transform: scale(1.05); }
    .redirect-notice { font-size: var(--font-size-sm, 0.8rem); color: var(--swatch-accent-rose, #e94560); margin-top: var(--space-2, 0.5rem); opacity: 0.7; }
    .domain-info { font-size: var(--font-size-caption, 0.75rem); color: var(--swatch-grey-4, #333); margin-top: var(--space-12, 3rem); }
  </style>
</head>
<body>
  <div class="container">
    <div class="glyph hx-page-glyph" id="glyph" data-host="">🜃</div>
    <h1 class="hx-page-title" id="page-title" data-host="" data-set-document-title>Loading...</h1>
    <p class="page-desc" id="page-desc">Initializing sacred gateway...</p>
    <a class="enter-btn" id="enter-btn" href="#" style="display:none;">Enter</a>
    <div class="redirect-notice" id="redirect-notice" style="display:none;"></div>
    <div class="hx-nav-menu" id="groups" data-host="" style="display:none;"></div>
    <div class="domain-info" id="domain-info"></div>
  </div>
  <script>
    (function() {
      const host = new URLSearchParams(window.location.search).get("as") || window.location.hostname; // ?as=hexperiment.dev to test domain rendering on localhost
      const origin = window.location.origin;
      const showHidden = new URLSearchParams(window.location.search).has('dev');

      // .glyph and .page-title are decomposed into page-meta.js now (the same
      // chip a page like spectraglyph.hexcraft.dev can drop in on its own) —
      // just point them at this host and let that chip's own fetch fill them.
      document.getElementById('glyph').setAttribute('data-host', host);
      document.getElementById('page-title').setAttribute('data-host', host);
      if (window.hxPageMeta) window.hxPageMeta.hydrate(document);

      fetch('/api/domains/' + host)
        .then(r => r.json())
        .then(response => {
          if (!response.sacred || !response.data) {
            throw new Error(response.error || 'Domain not found');
          }

          const d = response.data;

          document.getElementById('page-desc').textContent = d.page_desc || 'Welcome to the sacred lattice.';
          document.getElementById('domain-info').textContent = host;

          const btn = document.getElementById('enter-btn');
          const notice = document.getElementById('redirect-notice');
          const groupsEl = document.getElementById('groups');

          if (d.is_redirect && d.redirect_target) {
            const target = d.redirect_target.startsWith('http')
              ? d.redirect_target
              : (d.redirect_target.startsWith('/') ? d.redirect_target : 'https://' + d.redirect_target);

            btn.textContent = d.button_label || 'Enter';
            btn.href = target;
            btn.style.display = 'inline-block';

            const delay = d.redirect_delay || 2000;
            if (delay > 0) {
              notice.textContent = 'Redirecting in ' + (delay/1000) + 's...';
              notice.style.display = 'block';
              setTimeout(function() { window.location.href = target; }, delay);
            } else {
              window.location.href = target;
            }
          } else {
            // Splash mode — decomposed nav-menu chip renders groups (same
            // chip a WP footer/header/menu would embed) instead of this
            // page duplicating that rendering logic inline.
            if (d.groups && d.groups.length > 0) {
              groupsEl.setAttribute('data-host', host);
              groupsEl.style.display = 'block';
              if (window.hxNavMenu) window.hxNavMenu.hydrate(document);
            } else {
              // No groups — show plain welcome button
              btn.textContent = 'Welcome';
              btn.href = origin;
              btn.style.display = 'inline-block';
              btn.onclick = function(e) { e.preventDefault(); };
            }
          }
        })
        .catch(err => {
          console.error('Gateway error:', err);
          document.getElementById('page-desc').textContent = 'Could not load configuration for ' + host;
        });
    })();
  </script>
  <script src="/init/chips/state.js"></script>
  <script src="/init/chips/runeboard-scaffold.js"></script>
  <script src="/init/chips/runeboard-path-web.js"></script>
  <script>
  // Stubs for init-terminal.js — init-runeboard.js not loaded (RB2 is sovereign).
  window.renderHeaderSegments = window.renderHeaderSegments || function() {};
  window.renderBothGrids = window.renderBothGrids || function() {};
  </script>
  <script src="/init/chips/terminal.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/animejs/3.2.2/anime.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="/init/chips/runeboard_II.js"></script>
  <script src="/init/chips/capture.js" defer></script>
<script src="/init/chips/cosmoscale.js"></script>
  <script>
  (function() {
    try {
      var rb0 = document.getElementById("runeboard");
      if (rb0) {
        rb0.classList.remove("rb-title","rb-keys");
        if (!rb0.classList.contains("collapsed")) rb0.classList.add("collapsed");
        var tog0 = document.getElementById("runeboard-toggle");
        if (tog0) tog0.textContent = "▲";
        try { localStorage.setItem("rb-mode","collapsed"); } catch(e) {}
        window.hexInputMode = "world";
      }
    } catch(e) { console.warn("runeboard collapse:", e); }
    function boot() {
      try {
        if (typeof renderHeaderSegments === "function") renderHeaderSegments();
        if (typeof renderBothGrids === "function") renderBothGrids();
        if (typeof bindContainerClicks === "function") bindContainerClicks();
        if (typeof updateSendButton === "function") updateSendButton();
        if (typeof startPlaceholderRotation === "function") startPlaceholderRotation();
      } catch(e) { console.warn("runeboard boot:", e); }
      try { if (typeof connect === "function") connect(); } catch(e) {}
    }
    if (document.readyState === "loading") {
      document.addEventListener("DOMContentLoaded", boot);
    } else {
      boot();
    }
  })();
  </script>
</body>
</html>
```
