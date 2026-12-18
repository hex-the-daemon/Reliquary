---
Name: things-gateway
Kind: chip
Body:
  title: things-gateway
Mark:
  category: init
  content_type: application/javascript
  is_active: true
  type: js
Loc:
  realm: portal
  world:
  - all
Time:
  edited: 1796176253
  sacred-day: 389
Access:
  visibility: public
Link:
  summoner: portal
---

# things-gateway

The exact body served at `/init/chips/things-gateway.js`.

```javascript
(function() {
  if (location.hostname !== 'things.xyz' && !location.hostname.endsWith('.things.xyz')) return;
  window.BEING_NAME = 'hex';
  window.BEING_RING = '6bc61ddb-65c2-4659-b95e-6d81a88cc213'; // Thiings ring
})();
```
