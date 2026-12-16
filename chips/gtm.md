---
Name: "gtm"
Kind: "chip"
Mark:
  type: "chip"
  content_type: "application/javascript"
Data:
  load_order: 10
Access:
  visibility: "public"
Link:
  crown: "a15e2131-cea3-41d4-abc2-113f9c7ab885"
  amulet:
    - "0b67eea6-7b9d-4cfa-8dda-7e80a4332b30"
  summoner: "portal"
  synced_to:
    - "hexperiment"
    - "hexlet"
Loc:
  world:
    - "all"
---

# gtm

Floppy extracted from hexlet's live chip (d2b1e5e3-3702-4990-810a-841f344d3e1b) on 2026-12-02 -- the exact body
hexlet serves at `/init/chips/gtm.js`. Source title: gtm

Day 00542: container ID moved from the gtm-config Thing's Body to its Mark
(`ruby.container_id`), read via `/api/things?sapphire=config` (the old
`/api/chips/name/gtm-config` path dropped). Needs gtm-config `visibility: public`
so anonymous visitors can see it — the ID ships in every page anyway.
The chip itself is `visibility: public` too (was `authenticated`): it loads on
every anonymous page, and the `/api/things` list hides non-public Things from
anonymous callers even where the public amulet lets `/init/chips` serve them.

```javascript
// Sacred GTM Chip - init-gtm.js
// Unified Google Tag Manager + Sacred Analytics
// Container ID: Mark (ruby) of the gtm-config Thing (Kind=config,
// ruby.service=google-tag-manager), read through /api/things. Matched on
// ruby.service, not Name: the Name slot's label drifts per node
// (morganite/onyx), ruby is stable everywhere.

(async function() {
  "use strict";

  // currentScript is only set during synchronous execution -- read it
  // before the first await or the data-gtm-id fallback can never fire.
  const SCRIPT_GTM_ID = document.currentScript?.dataset?.gtmId || null;

  // 1. Fetch GTM config Thing from Portal
  let GTM_ID = null;
  try {
    const resp = await fetch("/api/things?sapphire=config&limit=100");
    const data = await resp.json();
    const cfg = (data.things || []).find(
      t => t.gem_values?.ruby?.service === "google-tag-manager"
    );
    GTM_ID = cfg?.gem_values?.ruby?.container_id?.trim() || null;
  } catch (e) {
    console.warn("🜃 GTM config fetch failed, checking fallback");
  }

  // Fallback: data attribute on script tag
  if (!GTM_ID) {
    GTM_ID = SCRIPT_GTM_ID;
  }

  if (!GTM_ID) {
    console.warn("🜃 No GTM container ID configured");
    return;
  }

  // 2. Ghost Mode Detection
  window.isGhost = false;
  try {
    localStorage.setItem("hex_probe", "🜃");
    localStorage.removeItem("hex_probe");
  } catch (e) {
    window.isGhost = true;
  }

  // 3. Initialize dataLayer
  window.dataLayer = window.dataLayer || [];
  function gtag() { dataLayer.push(arguments); }
  window.gtag = gtag;

  // 4. Load GTM script
  const script = document.createElement("script");
  script.async = true;
  script.src = "https://www.googletagmanager.com/gtag/js?id=" + GTM_ID;
  document.head.appendChild(script);

  // 5. Configure GTM
  gtag("js", new Date());
  gtag("config", GTM_ID);

  // 6. Ghost mode event
  if (window.isGhost) {
    gtag("event", "ghost_mode", { "ghost": true });
  }

  // 7. Dev mode detection
  const urlParams = new URLSearchParams(window.location.search);
  const devParams = ["devalicious", "hex", "dev", "testing"];
  const isDevMode = devParams.some(p => urlParams.has(p));

  if (isDevMode) {
    gtag("event", "dev_mode", { "dev": true });
    console.log("🔧 Dev mode active");
  }

  // 8. Sacred gateway event
  gtag("event", "sacred_gateway", {
    "realm": window.location.hostname,
    "path": window.location.pathname,
    "ghost": window.isGhost,
    "dev": isDevMode
  });

  console.log("🜃 GTM initialized:", GTM_ID);
})();
```
