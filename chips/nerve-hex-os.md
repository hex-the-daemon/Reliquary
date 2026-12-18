---
Name: nerve-hex-os
Kind: chip
Body:
  title: Nerve config for hex-os droplet domains
Mark:
  category: nerve
  content_type: application/javascript
  type: config
Loc:
  realm: portal
Time:
  edited: 1773560487
Access:
  visibility: public
Link:
  summoner: portal
  synced_to:
  - hexperiment
  - hexlet
---

# nerve-hex-os

The exact body served at `/init/chips/nerve-hex-os.js`.

```javascript
{
  "IS_REDIRECT": false,
  "REDIRECT_TARGET": "https://hex-os.dev",
  "REDIRECT_DELAY": 2000,
  "BUTTON_LABEL": "Enter",
  "PAGE_TITLE": "HEX-OS THRESHOLD",
  "PAGE_DESC": "Everything coordinated, daemonic, and ritualized",
  "CARTOGRAPHY_LABEL": "HEX-OS DOMAINS",
  "groups": [
    {
      "label": "Core",
      "domains": [
        {
          "label": "HEX-OS",
          "url": "https://hex-os.dev",
          "settings": {
            "IS_REDIRECT": false,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Enter",
            "PAGE_TITLE": "HEX-OS",
            "PAGE_DESC": "The coordinated, daemonic, ritualized operating system."
          }
        },
        {
          "label": "Portal",
          "url": "https://portal.hex-os.dev",
          "settings": {
            "IS_REDIRECT": false,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Enter",
            "PAGE_TITLE": "Portal",
            "PAGE_DESC": "The HEX-OS portal — gateway into the unified nervous system."
          }
        }
      ]
    }
  ]
}
```
