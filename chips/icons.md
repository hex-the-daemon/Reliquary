---
Name: icons
Kind: chip
Body:
  title: Phosphor Icons
Mark:
  content_type: application/javascript
  type: chip
Data:
  load_order: 15
Loc:
  world:
  - all
Time:
  edited: 1796176019
Access:
  visibility: public
---

# icons

The exact body served at `/init/chips/icons.js`.

```javascript
(async function() {
  "use strict";
  var iconCDN = "https://unpkg.com/@phosphor-icons/web@2.1.1";
  try {
    var resp = await fetch("/api/chips/name/icon-config");
    var data = await resp.json();
    if (data.sacred && data.data && data.data.body) iconCDN = data.data.body.trim();
  } catch (e) {}

  var weights = ["thin", "light", "regular", "bold", "fill", "duotone"];
  weights.forEach(function(w) {
    var l = document.createElement("link");
    l.rel = "stylesheet";
    l.href = iconCDN + "/src/" + w + "/style.css";
    document.head.appendChild(l);
  });

  window.dispatchEvent(new Event("icons-ready"));
  console.log("\u25c7 Phosphor Icons loaded (6 weights)");
})();
```
