---
Name: gtm-config
Kind: config
Body:
  title: Google Tag Manager configuration — container ID and settings
Mark:
  service: google-tag-manager
  container_id: GTM-KJRXKPQH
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
ships in every page's HTML anyway. Every node (dev + scratch included) reports
into this one container — Hex's call, Day 00542.

Extracted from hexlet's live Thing aaebe6d1 (Day 00542); hexlet-only
`diamond.box/crown/amulet/boot_ring` UUIDs stripped. This markdown lands in
Body.body — harmless now that the ID lives in Mark.

Impress with: `▲ xo impress floppies/chips/gtm-config.md --ring chip`
