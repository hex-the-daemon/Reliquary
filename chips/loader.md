---
Name: loader
Kind: chip
Body:
  title: Manifest-driven chip loader — fetches /api/worlds/:world/chips and loads in order
Mark:
  content_type: application/javascript
Data:
  load_order: 50
Loc:
  world:
  - all
Time:
  edited: 1796176233
  sacred-day: 2045
Access:
  visibility: public
Link:
  summoner: portal
---

# loader

The exact body served at `/init/chips/loader.js`.

```javascript
// init-loader.js — Manifest-driven chip composition (cd-005)
// Replaces hardcoded <script> tags with dynamic loading from /api/worlds/:world/chips
(function() {
    "use strict";

    var params = new URLSearchParams(window.location.search);
    var worldName = window.WORLD_NAME || params.get("world") || "cosmostack";

    // Store globally for other chips to read
    window.WORLD_NAME = worldName;

    // Check if a script or stylesheet is already on the page
    function alreadyLoaded(url) {
        var scripts = document.querySelectorAll("script[src]");
        for (var i = 0; i < scripts.length; i++) {
            if (scripts[i].getAttribute("src") === url) return true;
        }
        var links = document.querySelectorAll("link[rel='stylesheet'][href]");
        for (var i = 0; i < links.length; i++) {
            if (links[i].getAttribute("href") === url) return true;
        }
        return false;
    }

    function loadScript(url, contentType) {
        // Skip chips already loaded via hardcoded tags
        if (alreadyLoaded(url)) return Promise.resolve();

        return new Promise(function(resolve, reject) {
            if (contentType === "text/css") {
                var link = document.createElement("link");
                link.rel = "stylesheet";
                link.href = url;
                link.onload = resolve;
                link.onerror = function() { console.warn("Chip CSS failed: " + url); resolve(); };
                document.head.appendChild(link);
            } else {
                var script = document.createElement("script");
                script.src = url;
                script.onload = resolve;
                script.onerror = function() { console.warn("Chip failed: " + url); resolve(); };
                document.body.appendChild(script);
            }
        });
    }

    function boot() {
        // Cosmostack-specific UI init (skip for standalone worlds)
        if (worldName === "portal" || worldName === "cosmostack" || worldName === "decks") {
            if (typeof renderHeaderSegments === "function") renderHeaderSegments();
            if (typeof renderBothGrids === "function") renderBothGrids();
            if (typeof bindContainerClicks === "function") bindContainerClicks();
            if (typeof updateSendButton === "function") updateSendButton();
            if (typeof startPlaceholderRotation === "function") startPlaceholderRotation();

            // Start WebSocket connection (from terminal.js)
            if (typeof connect === "function") connect();

            // Auto-init world scene
            var sceneParam = params.get("scene") || (worldName === "portal" ? "hexcube" : "subu");
            setTimeout(function() {
                if (typeof showWorld === "function") showWorld(sceneParam);
                if (sceneParam === "hexcube" && typeof highlightCurrentPosition === "function") {
                    setTimeout(highlightCurrentPosition, 300);
                }
            }, 500);

            if (typeof startAddressTypewriter === "function") {
                setTimeout(startAddressTypewriter, 500);
            }

            setTimeout(function() {
                if (typeof initLMNL === "function") initLMNL();
            }, 1500);
        }

        // Signal world ready
        window.dispatchEvent(new CustomEvent("world-ready", { detail: { world: worldName } }));
    }

    // Fetch manifest and load chips in order
    fetch("/api/worlds/" + worldName + "/chips")
        .then(function(r) { return r.json(); })
        .then(function(manifest) {
            var chips = manifest.chips || [];
            // Stamp CID into URL when ?dev is active so the URL itself signals chip versions.
            if (manifest.cid && params.has("dev")) {
                var url = new URL(window.location.href);
                url.searchParams.set("dev", manifest.cid);
                history.replaceState(null, "", url.toString());
            }
            // Load sequentially to respect load_order
            var chain = Promise.resolve();
            chips.forEach(function(chip) {
                chain = chain.then(function() {
                    return loadScript(chip.url, chip.content_type);
                });
            });
            // Runeboard II — load after world chips, only on hexperiment or ?rb2
            if (location.hostname.includes("hexperiment") || location.search.includes("rb2")) {
                chain = chain
                    .then(function() { return loadScript("https://cdnjs.cloudflare.com/ajax/libs/animejs/3.2.2/anime.min.js"); })
                    .then(function() { return loadScript("/init/chips/runeboard_II.js"); });
            }
            return chain;
        })
        .then(function() {
            // All chips loaded — boot the world
            if (document.readyState === "loading") {
                document.addEventListener("DOMContentLoaded", boot);
            } else {
                boot();
            }
        })
        .catch(function(err) {
            console.error("Chip manifest failed:", err);
            // Fallback: try loading known chips directly
            console.warn("Falling back to hardcoded chip loading");
        });
})();
```
