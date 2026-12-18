---
Name: nerve-node-hexperiment
Kind: chip
Body:
  title: Nerve node JSON config for domain gateway
Mark:
  category: data_bridge
  content_type: application/javascript
  type: vanilla_js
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

# nerve-node-hexperiment

The exact body served at `/init/chips/nerve-node-hexperiment.js`.

```javascript
{
  "IS_REDIRECT": false,
  "REDIRECT_TARGET": "https://hexperiment.dev",
  "REDIRECT_DELAY": 2000,
  "BUTTON_LABEL": "Enter",
  "PAGE_TITLE": "HEXPERIMENT Gateway",
  "PAGE_DESC": "A sacred staging ground for tools, thresholds, and transformation.",
  "CARTOGRAPHY_LABEL": "HEXPERIMENT DOMAINS",
  "groups": [
    {
      "label": "Core",
      "domains": [
        {
          "label": "HEXPERIMENT",
          "url": "https://hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
            "REDIRECT_TARGET": "/sacred-lab",
            "BUTTON_LABEL": "Enter the Lab",
            "PAGE_TITLE": "HEXPERIMENT",
            "PAGE_DESC": "A sacred workshop for developing tools, testing rituals, and birthing new realms."
          }
        },
        {
          "label": "Lab",
          "url": "https://lab.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_TARGET": "https://hexperiment.dev/",
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Enter the Lab",
            "PAGE_TITLE": "Lab",
            "PAGE_DESC": "HEXPERIMENT’s sacred testing grounds."
          }
        },
        {
          "label": "Dev",
          "url": "https://dev.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_TARGET": "https://hexperiment.dev/",
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Enter the Lab",
            "PAGE_TITLE": "Developer Portal",
            "PAGE_DESC": "Direct entry to active sacred development."
          }
          },
          {
          "label": "Ether",
          "url": "https://ether.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Manifest",
            "PAGE_TITLE": "Ether",
            "REDIRECT_TARGET": "/manifest",
            "PAGE_DESC": "Manifest glyphs from the ether."
          }
        }
      ]
    },
    {
      "label": "Logistics",
      "domains": [
        {
          "label": "Ping N Log",
          "url": "https://ping-n-log.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
	    "REDIRECT_TARGET": "https://etch.hexperiment.dev",
            "BUTTON_LABEL": "Ping",
            "PAGE_TITLE": "Status Beacon",
            "PAGE_DESC": "A ritual endpoint for real-time system pings and focus logging."
          }
        },
        {
          "label": "Relapse",
          "url": "https://relapse.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
            "REDIRECT_TARGET": "",
            "BUTTON_LABEL": "Return",
            "PAGE_TITLE": "Relapse Logs",
            "PAGE_DESC": "Tracks failed initiations or backslides—ritual accountability archive."
          }
        },
        {
          "label": "Etch",
          "url": "https://etch.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_TARGET": "/presence",
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Etch",
            "PAGE_TITLE": "Etch",
            "PAGE_DESC": "Where presence is etched. Ritual recordings and pulse logs."
          }
        }
      ]
    },
    {
      "label": "Thresholds",
      "domains": [
        {
          "label": "Hexcraft - Hexperiment",
          "url": "https://hexcraft.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
       "REDIRECT_TARGET": "/threshold",
            "BUTTON_LABEL": "Stand at the Threshold",
            "PAGE_TITLE": "Hexcraft - Hexperiment",
            "PAGE_DESC": "Interactive 3D portal constructed from sacred geometric elements. Each layer rotates independently in eternal harmony."
          }
        },
        {
          "label": "Zero Days",
          "url": "https://zero-days.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
	     "REDIRECT_TARGET": "/relapse",
            "BUTTON_LABEL": "Zero In",
            "PAGE_TITLE": "Zero Days",
            "PAGE_DESC": "Sacred rupture—entry into a void before reintegration begins."
          }
        },
        {
            "label": "SubuGlass",
            "url": "https://subu-glass.hexperiment.dev",
            "settings": {
              "IS_REDIRECT": true,
              "REDIRECT_DELAY": 2000,
         "REDIRECT_TARGET": "/temporal",
              "BUTTON_LABEL": "Witness the Falling Subu",
              "PAGE_TITLE": "SubuGlasss",
              "PAGE_DESC": "Welcome to the SubuGlass temporal visualization interface - a sacred architecture that transforms the 10,000 Days Protocol into living 3D consciousness"
            }
          },
        {
          "label": "0-Days",
          "url": "https://0-days.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://zero-days.hexperiment.dev",
            "BUTTON_LABEL": "Enter",
            "PAGE_TITLE": "Zero Days - Redirect",
            "PAGE_DESC": "Spoken alias of Zero Days"
          }
        },
        {
          "label": "0",
          "url": "https://0.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://zero-days.hexperiment.dev",
            "BUTTON_LABEL": "Enter",
            "PAGE_TITLE": "Zero Days - Redirect",
            "PAGE_DESC": "Spoken alias of Zero Days"
          }
        }
      ]
    },
    {
      "label": "Botany",
      "domains": [
        {
          "label": "Orchid Departure",
          "url": "https://orchid-departure.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
            "REDIRECT_TARGET": "chimrea",
            "BUTTON_LABEL": "Depart",
            "PAGE_TITLE": "Orchid Departure",
            "PAGE_DESC": "A botanical portal for blooming concepts and soft initiations."
          }
        }
      ]
    }
  ]
}
```
