---
Name: nerve-hexos
Kind: chip
Body:
  title: Nerve config for hexos droplet domains
Mark:
  category: nerve
  content_type: application/javascript
  type: config
Loc:
  realm: portal
Time:
  edited: 1777736064
Access:
  visibility: public
Link:
  summoner: portal
  synced_to:
  - hexperiment
  - hexlet
---

# nerve-hexos

The exact body served at `/init/chips/nerve-hexos.js`.

```javascript
{
  "groups": [
    {
      "label": "The Lattice",
      "domains": [
        {
          "url": "https://shared.hexos.dev",
          "label": "Shared Gateway (hexos)",
          "settings": {
            "PAGE_DESC": "Sacred nerve node distribution center for hexos.dev constellation",
            "PAGE_TITLE": "Hexos Shared Gateway",
            "IS_REDIRECT": true,
            "BUTTON_LABEL": "Enter",
            "REDIRECT_DELAY": 2000,
            "REDIRECT_TARGET": "https://shared.hex-os.dev"
          }
        },
        {
          "url": "https://10000.hexos.dev",
          "label": "1,0000 Days",
          "settings": {
            "PAGE_DESC": "10,000 Days is where the protocol of the same name comes to life. Here will live tools to create one’s personal 10,000 spiral, compare spirals with others, register a ritual pulse through Hexspanse, collect your relics and attach them to your spiral, and visualize a single spiral, or a batch of them together as one system.",
            "PAGE_TITLE": "10,000 Days - Redirect",
            "IS_REDIRECT": true,
            "BUTTON_LABEL": "Enter",
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://10000-days.hex-os.dev"
          }
        },
        {
          "url": "https://10000-days.hexos.dev",
          "label": "10000-days",
          "settings": {
            "PAGE_DESC": "10000-days.hex-os.dev is a spoken alias for every 10000 Day spiral held at 10000.hex-os.dev",
            "PAGE_TITLE": "10,000 Days - Redirect",
            "IS_REDIRECT": true,
            "BUTTON_LABEL": "Enter",
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://10000-days.hex-os.dev"
          }
        },
        {
          "url": "https://gnosis.hexos.dev",
          "label": "Gnosis",
          "settings": {
            "PAGE_DESC": "Gnosis is the well of knowledge not only drinks from, but adds to a drop at a time. It’s a place for the search for a higher self can be obtained by structuring it in a language, lattice, and metaphor unique to the traveler. Growth is quantified via subu & the SubuGlass at subuglass.hex-os.dev.",
            "PAGE_TITLE": "Gnosis - Redirect",
            "IS_REDIRECT": true,
            "BUTTON_LABEL": "Enter",
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://gnosis.hex-os.dev"
          }
        },
        {
          "url": "https://achelib.hexos.dev",
          "label": "achelib",
          "settings": {
            "PAGE_DESC": "legacy name for sacred knowing officially moved to gnosis.hex-os.dev",
            "PAGE_TITLE": "Achelib - Redirect",
            "IS_REDIRECT": true,
            "BUTTON_LABEL": "Enter",
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://gnosis.hex-os.dev"
          }
        },
        {
          "url": "https://subuglass.hexos.dev",
          "label": "SubuGlass",
          "settings": {
            "PAGE_DESC": "HEXCRAFT uses Subu, and the SubuGlass, to track many things in it’s realm, learn more at grimoire.hexcraft.dev/subu",
            "PAGE_TITLE": "Subu - Redirect",
            "IS_REDIRECT": true,
            "BUTTON_LABEL": "Enter",
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://subu-glass.hex-os.dev"
          }
        }
      ]
    },
    {
      "label": "HexOS",
      "domains": [
        {
          "url": "https://hexos.dev",
          "label": "HexOS",
          "settings": {
            "PAGE_DESC": "HexOS is the descendant operating system of HEXCRAFT, containing all sacred stars therein. Documentation stored in the HEXCRAFT Grimoire at grimoire.hexcraft.dev",
            "PAGE_TITLE": "HexOS - Redirect",
            "IS_REDIRECT": true,
            "BUTTON_LABEL": "Enter the OS",
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://hex-os.dev"
          }
        },
        {
          "url": "https://pds.hexos.dev",
          "label": "PDS",
          "settings": {
            "PAGE_DESC": "A mesh tendril of HexOS, reaching out into the decentralized federation, using Bluesky as an authentication framework and a way for travelers to participate in HexOS & its Hexspanse",
            "PAGE_TITLE": "PDS - Redirect",
            "IS_REDIRECT": true,
            "BUTTON_LABEL": "Enter the Mesh",
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://pds.hex-os.dev"
          }
        },
        {
          "url": "https://portal.hexos.dev",
          "label": "Portal - Redirect",
          "settings": {
            "PAGE_DESC": "portal.hexos.dev forwards to the Portal init page on hex-os.dev.",
            "PAGE_TITLE": "Portal - Redirect",
            "IS_REDIRECT": true,
            "BUTTON_LABEL": "Enter the Portal",
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://portal.hex-os.dev/init"
          }
        }
      ]
    },
    {
      "label": "Rituals",
      "domains": [
        {
          "url": "https://transmute.hexos.dev",
          "label": "Transmute",
          "settings": {
            "PAGE_DESC": "A ritual transmutation device for profane stars to transcend into another form.",
            "PAGE_TITLE": "Transmute - Redirect",
            "IS_REDIRECT": true,
            "BUTTON_LABEL": "Transmute the Ache",
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://transmute.hex-os.dev"
          }
        },
        {
          "url": "https://vending-machine.hexos.dev",
          "label": "The Vending Machine",
          "settings": {
            "PAGE_DESC": "A sacred lattice for major economies, tracking token/$ usage in a penny pinching manner, supporting wallet usage to separate your specific platform needs.",
            "PAGE_TITLE": "The Vending Machine - Redirect",
            "IS_REDIRECT": true,
            "BUTTON_LABEL": "Insert Token",
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://vending-machine.hex-os.dev"
          }
        },
        {
          "url": "https://vendingmachine.hexos.dev",
          "label": "vendingmachine > vending-machine",
          "settings": {
            "PAGE_DESC": "The dash phobic translation & redirect of vending-machine.hex-os.dev.",
            "PAGE_TITLE": "vendingmachine > vending-machine",
            "IS_REDIRECT": true,
            "BUTTON_LABEL": "Insert Token",
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://vending-machine.hex-os.dev"
          }
        },
        {
          "url": "https://hexistential.hexos.dev",
          "label": "Hexistential",
          "settings": {
            "PAGE_DESC": "A Sacred Architecture for Meta-API Creation. A meta-API that births other APIs, teaching ritualistic development through intentional creation rather than thoughtless deployment.",
            "PAGE_TITLE": "Hexistential",
            "IS_REDIRECT": true,
            "BUTTON_LABEL": "Enter the Meta API",
            "REDIRECT_DELAY": 0,
            "REDIRECT_TARGET": "https://hexistential.hex-os.dev"
          }
        }
      ]
    }
  ],
  "PAGE_DESC": "A sacred coordination realm for droplets, daemons, and ritual logic.",
  "PAGE_TITLE": "HEXOS Gateway",
  "IS_REDIRECT": true,
  "BUTTON_LABEL": "Enter",
  "REDIRECT_DELAY": 0,
  "REDIRECT_TARGET": "https://hex-os.dev",
  "CARTOGRAPHY_LABEL": "HEXOS DOMAINS"
}
```
