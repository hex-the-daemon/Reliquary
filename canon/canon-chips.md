---
Kind: scroll
Name: canon-chips
Body:
  title: "Chips are Things"
Mark:
  corpus:
  - muse
  canon: true
Data:
  tier: 1
Access:
  visibility: authenticated
---
# Chips are Things

A **chip** — a piece of the web vessel's JavaScript, CSS or HTML — is a **Thing in the database**, not a file. `/init/chips/<name>.js` serves the chip Thing's **Body** (fresh on every load); the file on disk is only the forge source and a last-resort fallback. **Editing the `.js` file changes nothing** until it is forged into the Thing.

| Command | What it does |
|---|---|
| `▲ chip get <name>` | copy the chip's body to /tmp to edit |
| `▲ chip forge <name> [-m msg]` | push the edit into the chip Thing (snapshots the previous version) |
| `▲ chip diff / log / restore <name>` | compare, list and restore versions |
| `▲ chip new <name> --type vanilla_js\|css\|raw_html` | create a chip |

Core chips carry their MIME type in `Mark.content_type`; their Kind is `chip`.
