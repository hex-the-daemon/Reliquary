---
Name: "things-gateway"
Kind: "chip"
Mark:
  type: "js"
  category: "init"
  is_active: true
  content_type: "application/javascript"
Access:
  visibility: "public"
Link:
  amulet:
    - "0b67eea6-7b9d-4cfa-8dda-7e80a4332b30"
  summoner: "portal"
Loc:
  realm: "portal"
  world:
    - "all"
---

# things-gateway

Floppy extracted from hexlet's live chip (30912d36-c47a-4ea3-9b29-c48949930a10) on 2026-12-02 -- the exact body
hexlet serves at `/init/chips/things-gateway.js`. Source title: things-gateway

```javascript
(function() {
  if (location.hostname !== 'things.xyz' && !location.hostname.endsWith('.things.xyz')) return;
  window.BEING_NAME = 'hex';
  window.BEING_RING = '6bc61ddb-65c2-4659-b95e-6d81a88cc213'; // Thiings ring
})();
```
