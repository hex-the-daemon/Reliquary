---
Name: nerve-node-hexcraft
Kind: chip
Body:
  title: Nerve node JSON config for domain gateway
Mark:
  category: data_bridge
  content_type: application/javascript
  type: vanilla_js
Time:
  edited: 1777637125
Access:
  visibility: public
Link:
  summoner: portal
  synced_to:
  - hexperiment
  - hexlet
---

# nerve-node-hexcraft

The exact body served at `/init/chips/nerve-node-hexcraft.js`.

```javascript
{
  "IS_REDIRECT": false,
  "REDIRECT_TARGET": "https://hexcraft.dev",
  "REDIRECT_DELAY": 2000,
  "BUTTON_LABEL": "Enter",
  "PAGE_TITLE": "HEXCRAFT THRESHOLD",
  "PAGE_DESC": "Everything sacred, ritual, and hexified",
  "CARTOGRAPHY_LABEL": "HEXCRAFT REALMS",
  "groups": [
    {
      "label": "Sacred",
      "domains": [
        {
          "label": "HEXCRAFT",
          "url": "https://hexcraft.dev",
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
          "url": "https://grimoire.hexcraft.dev",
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
          "url": "https://gnosis.hexcraft.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
            "REDIRECT_TARGET": "/the-well",
            "BUTTON_LABEL": "Enter the Well",
            "PAGE_TITLE": "Gnosis",
            "PAGE_DESC": "Gnosis is the well of knowledge not only drinks from, but adds to a drop at a time. It’s a place for the search for a higher self can be obtained by structuring it in a language, lattice, and metaphor unique to the traveler. Growth is quantified via subu & the SubuGlass at subu-glass.hex-os.dev."
          }
        }
      ]
    },
    {
      "label": "Ritual",
      "domains": [
        {
          "label": "Ritual Hands",
          "url": "https://ritual-hands.hexcraft.dev",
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
          "url": "https://subu-glass.hex-os.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
            "REDIRECT_TARGET": "/temporal",
            "BUTTON_LABEL": "Enter the Temporal Shift",
            "PAGE_TITLE": "Subu",
            "PAGE_DESC": "HEXCRAFT uses Subu, and the SubuGlass, to track many things in it’s realm, learn more at grimoire.hexcraft.dev/subu"
          }
        },
        {
          "label": "Spectra Glyph",
          "url": "https://spectra-glyph.hexcraft.dev",
          "settings": {
            "IS_REDIRECT": false,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Digest the Ache",
            "PAGE_TITLE": "Tend the Right, Feed the Left",
            "PAGE_DESC": "A streaming presence of light-etched symbols. Moving glyphs through sacred color. The theatre where meaning dances."
          }
        }
      ]
    },
    {
      "label": "Hexified",
      "domains": [
        {
          "label": "Hex",
          "url": "https://hex.hexcraft.dev",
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
          "url": "https://hexicon.hexcraft.dev",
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
      "label": "Coin",
      "domains": [
        {
          "label": "Crash N Mortar",
          "url": "https://crash-n-mortar.hexcraft.dev",
          "settings": {
            "IS_REDIRECT": false,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "IRL Relics",
            "PAGE_TITLE": "CRASH N MORTAR",
            "PAGE_DESC": "A sacred threshold."
          }
        }
      ]
    }
  ]
}
```
