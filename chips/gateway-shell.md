---
Name: gateway-shell
Kind: chip
Mark:
  category: gateway
  content_type: text/html
  injection_target: body
  type: raw_html
Access:
  visibility: public
Link:
  amulet:
  - 0b67eea6-7b9d-4cfa-8dda-7e80a4332b30
Loc:
  realm: "portal"
---

# gateway-shell

Self-aware HTML shell served at `/mesh/gateway`. Pulled from hexlet
(`7be7166a-9870-4098-96ad-88be7f6de69b`, the newer of two identical
duplicate rows found there — same duplication pattern already seen on
`init-runeboard`, worth a real gap, not fixed here).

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
    body {
      font-family: 'hanken-grotesk', sans-serif;
      background: linear-gradient(135deg, #0a0a0a, #1a1a2e);
      color: #fff;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
      text-align: center;
      padding: 3rem 1rem;
    }
    .container { width: 100%; max-width: 700px; }
    .glyph { font-size: 3rem; margin-bottom: 1rem; animation: pulse 2s infinite; color: #e94560; }
    @keyframes pulse { 0%, 100% { opacity: 0.5; } 50% { opacity: 1; } }
    h1 { font-family: 'dazzle-unicase', sans-serif; font-size: 2rem; color: #e94560; margin-bottom: 0.5rem; }
    .page-desc { color: #888; font-size: 0.9rem; margin-bottom: 2rem; line-height: 1.6; max-width: 500px; margin-left: auto; margin-right: auto; }
    .enter-btn {
      background: #e94560;
      color: #fff;
      border: none;
      padding: 0.75rem 2rem;
      font-family: 'hanken-grotesk', sans-serif;
      font-size: 1rem;
      border-radius: 4px;
      cursor: pointer;
      transition: all 0.3s;
      text-decoration: none;
      display: inline-block;
      margin-bottom: 2rem;
    }
    .enter-btn:hover { background: #ff6b8a; transform: scale(1.05); }
    .redirect-notice { font-size: 0.8rem; color: #e94560; margin-top: 0.5rem; opacity: 0.7; }
    .domain-info { font-size: 0.75rem; color: #333; margin-top: 3rem; }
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
