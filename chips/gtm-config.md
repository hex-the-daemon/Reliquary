---
Name: gtm-config
Kind: config
Body:
  title: Google Tag Manager configuration — container ID and settings
Mark:
  service: google-tag-manager
  container_id: ""
  proto_boot: true
Access:
  visibility: public
---

# gtm-config (config)

The container ID the `gtm` chip reads at runtime lives in **Mark**
(`ruby.container_id`) — config, not content. `gtm.js` fetches
`/api/things?sapphire=config` and picks the Thing whose
`ruby.service == "google-tag-manager"` (matched on ruby, not Name: the Name
slot's label drifts per node, morganite/onyx). Without it the chip falls back
to a `data-gtm-id` script attribute, then logs "No GTM container ID
configured" and loads nothing.

`visibility: public` so anonymous visitors' `/api/things` can see it — the ID
ships in every page's HTML anyway.

**Blank out of the box (Day 00562).** A fresh Portal reports nowhere until its
own container is set: `▲ gem <gtm-config id> ruby.container_id GTM-XXXXXXX`.
Both consumers skip a blank id — the chip loads nothing, the server emits no
tag. hexlet's own container id lives in its DB, not in this seed (Day 00542 had
every node report into hexlet's container; Hex, Day 00562: each Portal sets its
own key).

Impress with: `▲ xo impress chips/gtm-config.md --ring chip`
