---
Name: seed-segment-mesh-dns-sync
Kind: torch
Loc:
  world:
  - all
Access:
  visibility: public
Link:
  amulet:
  - 0b67eea6-7b9d-4cfa-8dda-7e80a4332b30
Mark:
  rerun: duplicates
  rerun_note: "▲ segment new / gap add do not check for existing — a second run creates a duplicate segment and every gap again (verified on vacuum Day 00543). Ignite once per instance."
---

# seed-segment-mesh-dns-sync

Reseeds the `mesh-dns-sync` segment and its 15 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `e63f7f7b-a664-4eec-869e-285c6a4066a7`.

```portal
▲ segment new mesh-dns-sync mesh-dns-sync
▲ segment gap add mesh-dns-sync auto-link-records implementation 40 auto-link-records
▲ segment gap add mesh-dns-sync cloudflare-api implementation 80 cloudflare-api
▲ segment gap add mesh-dns-sync cloudflare-client implementation 80 cloudflare-client
▲ segment gap add mesh-dns-sync cloudflare-discovery implementation 50 cloudflare-discovery
▲ segment gap add mesh-dns-sync dns-discover-command implementation 35 dns-discover-command
▲ segment gap add mesh-dns-sync dns-record-things specification 20 dns-record-things
▲ segment gap add mesh-dns-sync dns-sync-command implementation 25 dns-sync-command
▲ segment gap add mesh-dns-sync ip-detect implementation 30 ip-detect
▲ segment gap add mesh-dns-sync ip-detection implementation 30 ip-detection
▲ segment gap add mesh-dns-sync ip-grouping implementation 30 ip-grouping
▲ segment gap add mesh-dns-sync mds-001 implementation 100 Create DNS Things for ~22 hexperiment subdomains via Cloudflare API: grimoire, gnosis, ritual-hands, subuglass, spectraglyph, hex, hexicon, crash-n-mortar, store, portal, plus all Sacred/Ritual/Hexified/Logistics group entries already in nerve-hexperiment. Requires Portal binary rebuild to expose mesh dns-sync command.
▲ segment gap add mesh-dns-sync mesh-node-config integration 20 mesh-node-config
▲ segment gap add mesh-dns-sync mesh-node-integration integration 20 mesh-node-integration
▲ segment gap add mesh-dns-sync periodic-check implementation 40 periodic-check
▲ segment gap add mesh-dns-sync periodic-sync implementation 40 periodic-sync
```
