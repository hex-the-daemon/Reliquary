---
Kind: scroll
Name: canon-gems
Body:
  title: "Things and their nine gem slots"
Mark:
  corpus:
  - muse
  canon: true
Data:
  tier: 1
Access:
  visibility: authenticated
---
# Things and their nine gem slots

Everything in Portal is a **Thing**: one row whose value is a set of named slots called **gems**. A Thing has nine gem slots. Each slot has a canonical name and a live label (the label can be renamed per node; the slot stays the same):

| Slot | Live label (hexlet) | Holds |
|---|---|---|
| Name | morganite | the Thing's name (not unique) |
| Kind | sapphire | what sort of Thing it is: scroll, gap, segment, chip, being… |
| Body | turquoise | its content: title and body |
| Mark | ruby | classification and status: status, tags, settings |
| Data | topaz | numbers and measures: priority, weights, scores |
| Loc | citrine | where it belongs: realm, arc, domain, host |
| Time | emerald | when: sacred day, timestamps |
| Access | amethyst | who may see it: public, authenticated, private |
| Link | diamond | its relations: home ring, also-in rings, segment, staff |

Fresh Portals use the default labels (onyx for Name, pearl for Body, obsidian for Link were older labels). Commands and floppies use the slot names; Portal maps them to the live labels.
