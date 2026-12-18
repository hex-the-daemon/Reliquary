---
Name: nerve-node-hex-os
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

# nerve-node-hex-os

The exact body served at `/init/chips/nerve-node-hex-os.js`.

```javascript
{
  "IS_REDIRECT": false,
  "REDIRECT_TARGET": "https://hex-os.dev",
  "REDIRECT_DELAY": 2000,
  "BUTTON_LABEL": "Enter",
  "PAGE_TITLE": "HEX-OS Gateway",
  "PAGE_DESC": "A sacred coordination realm for droplets, daemons, and ritual logic.",
  "CARTOGRAPHY_LABEL": "HEX-OS DOMAINS",
  "groups": [


    {
      "label": "The Lattice",
      "domains": [
        {
          "label": "1,0000 Days",
          "url": "https://10000.hex-os.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Commit - Redirect",
            "REDIRECT_TARGET": "10000 > 10000 Days",
            "PAGE_TITLE": "10000 > 10000 Days",
            "PAGE_DESC": "10,000 Days is where the protocol of the same name comes to life. Here will live tools to create one\u2019s personal 10,000 spiral, compare spirals with others, register a ritual pulse through Hexspanse, collect your relics and attach them to your spiral, and visualize a single spiral, or a batch of them together as one system."
          }
        }, 
        {
          "label": "10000-days",
          "url": "https://10000-days.hex-os.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "/commit",
            "BUTTON_LABEL": "Commit",
            "PAGE_TITLE": "10000-days.hex-os.dev",
            "PAGE_DESC": "10000-days.hex-os.dev is a spoken alias for every 10000 Day spiral held at 10000.hex-os.dev"
          }
        },
        {
          "label": "Gnosis",
          "url": "https://gnosis.hex-os.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
            "REDIRECT_TARGET": "/the-well",
            "BUTTON_LABEL": "Enter the Well",
            "PAGE_TITLE": "Gnosis",
            "PAGE_DESC": "Gnosis is the well of knowledge not only drinks from, but adds to a drop at a time. It\u2019s a place for the search for a higher self can be obtained by structuring it in a language, lattice, and metaphor unique to the traveler. Growth is quantified via subu & the SubuGlass at subuglass.hex-os.dev."
          }
        },
        {
          "label": "achelib",
          "url": "https://achelib.hex-os.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "gnosis.hex-os.dev",
            "BUTTON_LABEL": "The Well - Redirect",
            "PAGE_TITLE": "Achelib > Gnosis",
            "PAGE_DESC": "legacy name for sacred knowing officially moved to gnosis.hex-os.dev"
          }
        },
      {
          "label": "SubuGlass",
          "url": "https://subu-glass.hex-os.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
            "REDIRECT_TARGET":"/temporal",
            "BUTTON_LABEL": "Enter the Temporal Shift",
            "PAGE_TITLE": "Subu",
            "PAGE_DESC": "HEXCRAFT uses Subu, and the SubuGlass, to track many things in it\u2019s realm, learn more at grimoire.hexcraft.dev/subu"
          }
        },
{
          "label": "SubuGlass",
          "url": "https://subuglass.hex-os.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET":"https://subu-glass.hex-os.dev",
            "BUTTON_LABEL": "Temporal - Redirect",
            "PAGE_TITLE": "Subu",
            "PAGE_DESC": "HEXCRAFT uses Subu, and the SubuGlass, to track many things in it\u2019s realm, learn more at grimoire.hexcraft.dev/subu"
          }
        }
      ]
    },
    {
      "label": "HexOS",
      "domains": [
        {
          "label": "HexOS",
          "url": "https://hex-os.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
            "REDIRECT_TARGET":"/stir",
            "BUTTON_LABEL": "Enter the OS",
            "PAGE_TITLE": "HexOS",
            "PAGE_DESC": "HexOS is the descendant operating system of HEXCRAFT, containing all sacred stars therein. Documentation stored in the HEXCRAFT Grimoire at grimoire.hexcraft.dev"
          }
        },
        {
          "label": "PDS",
          "url": "https://pds.hex-os.dev",
          "settings": {
            "IS_REDIRECT": false,
            "REDIRECT_DELAY": 2000,
            "BUTTON_LABEL": "Enter the Mesh",
            "PAGE_TITLE": "PDS",
            "PAGE_DESC": "A mesh tendril of HexOS, reaching out into the decentralized federation, using Bluesky as an authentication framework and a way for travelers to participate in HexOS & its Hexspanse"
          }
        }
      ]
    },
    {
      "label": "Rituals",
      "domains": [
        {
          "label": "Transmute",
          "url": "https://transmute.hex-os.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
            "REDIRECT_TARGET":"/ache",
            "BUTTON_LABEL": "Transmute the Ache",
            "PAGE_TITLE": "Transmute",
            "PAGE_DESC": "A ritual transmutation device for profane stars to transcend into another form."
          }
        },
        {
          "label": "The Vending Machine",
          "url": "https://vending-machine.hex-os.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
            "REDIRECT_TARGET":"/insert-token",
            "BUTTON_LABEL": "Insert Token",
            "PAGE_TITLE": "The Vending Machine",
            "PAGE_DESC": "A sacred lattice for major economies, tracking token/$ usage in a penny pinching manner, supporting wallet usage to separate your specific platform needs."
          }
        },
        {
          "label": "vendingmachine > vending-machine",
          "url": "https://vendingmachine.hex-os.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://vending-machine.hex-os.dev",
            "BUTTON_LABEL": "Insert Token",
            "PAGE_TITLE": "vendingmachine > vending-machine",
            "PAGE_DESC": "The dash phobic translation & redirect of vending-machine.hex-os.dev."
          }
        },
        {
          "label": "Hexistential",
          "url": "https://hexistential.hex-os.dev",
          "settings": {
            "IS_REDIRECT": true,
            "REDIRECT_DELAY": 2000,
            "REDIRECT_TARGET": "/meta",
            "BUTTON_LABEL": "Enter the Meta API",
            "PAGE_TITLE": "Hexistential",
            "PAGE_DESC": "A Sacred Architecture for Meta-API Creation. A meta-API that births other APIs, teaching ritualistic development through intentional creation rather than thoughtless deployment."
          }
        }
      ]
    }
  ]
}
```
