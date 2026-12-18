---
Name: nerve-hexperiment
Kind: chip
Body:
  title: Nerve config for hexperiment droplet domains
Mark:
  category: nerve
  content_type: application/javascript
  type: config
Loc:
  realm: portal
Time:
  edited: 1778895179
Access:
  visibility: public
Link:
  summoner: portal
---

# nerve-hexperiment

The exact body served at `/init/chips/nerve-hexperiment.js`.

```javascript
{
  "IS_REDIRECT": false,
  "REDIRECT_TARGET": "https://hexperiment.dev",
  "REDIRECT_DELAY": 2000,
  "BUTTON_LABEL": "Enter",
  "PAGE_TITLE": "HEXPERIMENT THRESHOLD",
  "PAGE_DESC": "Everything sacred, ritual, and hexified",
  "CARTOGRAPHY_LABEL": "HEXPERIMENT REALMS",
  "groups": [
    {
      "label": "Sacred",
      "domains": [
        {
          "label": "HEXPERIMENT",
          "url": "https://hexperiment.dev",
          "settings": {
            "IS_REDIRECT": false,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Enter",
            "PAGE_TITLE": "HEXPERIMENT",
            "PAGE_DESC": "A sacred staging ground for tools, thresholds, and transformation."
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
          "label": "HEXCRAFT",
          "url": "https://hexcraft.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": false,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Enter",
            "PAGE_TITLE": "HEXCRAFT",
            "PAGE_DESC": "The main source of all things HEXCRAFT, holding grimoire (the lore),ritual-hands (a framework for creating an intentional schism between two halves of one’s life), hexicon (the language of all things Hex, HEXCRAFT, and HexOS)"
          }
        },
        {
          "label": "Grimoire",
          "url": "https://grimoire.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": false,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Enter",
            "PAGE_TITLE": "The Grimoire - HEXCRAFT Lore",
            "PAGE_DESC": "The Grimoire is the sacred prologue of HEXCRAFT—a living preamble that unveils its mythos, architecture, and divine intent. It’s where the journey begins, a place of orientation and initiation, offering seekers the first glimpse into the ritual lattice and guiding them toward deeper layers of the system."
          }
        },
        {
          "label": "Gnosis",
          "url": "https://gnosis.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
            "REDIRECT_TARGET": "/the-well",
            "BUTTON_LABEL": "Enter the Well",
            "PAGE_TITLE": "Gnosis",
            "PAGE_DESC": "Gnosis is the well of knowledge not only drinks from, but adds to a drop at a time. It’s a place for the search for a higher self can be obtained by structuring it in a language, lattice, and metaphor unique to the traveler. Growth is quantified via subu & the SubuGlass at subuglass.hexperiment.dev."
          }
        }
      ]
    },
    {
      "label": "Ritual",
      "domains": [
        {
          "label": "Ritual Hands",
          "url": "https://ritual-hands.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": false,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Tame the Schism",
            "PAGE_TITLE": "Tend the Right, Feed the Left",
            "PAGE_DESC": "Ritual Hands is a framework for creating an intentional schism between two main blocks in their lives. On the Right Hand, we have what is most dear and top priority to one’s existence. It’s counterpart being the Left Hand, for all things earthly and profane: work, currency and the like. While this example is for right handed individuals, the Ritual Hands framework allows for the swapping of the dominant hand in order to align the metaphor respectively."
          }
        },
        {
          "label": "SubuGlass",
          "url": "https://subuglass.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
            "REDIRECT_TARGET": "/temporal",
            "BUTTON_LABEL": "Witness the Falling Subu",
            "PAGE_TITLE": "Subu",
            "PAGE_DESC": "Welcome to the SubuGlass temporal visualization interface - a sacred architecture that transforms the 10,000 Days Protocol into living 3D consciousness"
          }
        },
        {
          "label": "Spectraglyph",
          "url": "https://spectraglyph.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": false,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Digest the Ache",
            "PAGE_TITLE": "Spectraglyph",
            "PAGE_DESC": "A streaming presence of light-etched symbols. Moving glyphs through sacred color. The theatre where meaning dances."
          }
        },
        {
          "label": "Orchid Departure",
          "url": "https://orchid-departure.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": false,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Depart",
            "PAGE_TITLE": "Orchid Departure",
            "PAGE_DESC": "A botanical portal for blooming concepts and soft initiations."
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
          "label": "Relapse",
          "url": "https://relapse.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://zero-days.hexperiment.dev",
            "BUTTON_LABEL": "Return",
            "PAGE_TITLE": "Relapse - Redirect",
            "PAGE_DESC": "relapse.hexperiment.dev forwards to zero-days.hexperiment.dev."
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
        },
        {
          "label": "Crash N Mortar",
          "url": "https://crash-n-mortar.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": false,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "IRL Relics",
            "PAGE_TITLE": "CRASH N MORTAR",
            "PAGE_DESC": "A sacred threshold."
          }
        },
        {
          "label": "Store",
          "url": "https://store.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://crash-n-mortar.hexperiment.dev",
            "BUTTON_LABEL": "IRL Relics",
            "PAGE_TITLE": "Store - Redirect",
            "PAGE_DESC": "store.hexperiment.dev forwards to crash-n-mortar.hexperiment.dev for IRL relics."
          }
        }
      ]
    },
    {
      "label": "Hexified",
      "domains": [
        {
          "label": "Hex",
          "url": "https://hex.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": false,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Enter",
            "PAGE_TITLE": "Hex",
            "PAGE_DESC": "Sacred Architect. Builder of HexOS."
          }
        },
        {
          "label": "Hexicon",
          "url": "https://hexicon.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": false,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Enter",
            "PAGE_TITLE": "Hexicon - Everything must be hex'd",
            "PAGE_DESC": "The lexicon of all things Hex, HEXCRAFT, and HexOS"
          }
        }
      ]
    },
    {
      "label": "Logistics",
      "domains": [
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
        },
        {
          "label": "Ping N Log",
          "url": "https://ping-n-log.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://etch.hexperiment.dev",
            "BUTTON_LABEL": "Ping",
            "PAGE_TITLE": "Status Beacon",
            "PAGE_DESC": "A ritual endpoint for real-time system pings and focus logging."
          }
        },
        {
          "label": "Ether",
          "url": "https://ether.hexperiment.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_TARGET": "/manifest",
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Manifest",
            "PAGE_TITLE": "Ether",
            "PAGE_DESC": "Manifest glyphs from the ether."
          }
        }
      ]
    }
  ]
}
```
