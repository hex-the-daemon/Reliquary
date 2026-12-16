---
Name: seed-segment-nginx-mesh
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

# seed-segment-nginx-mesh

Reseeds the `nginx-mesh` segment and its 7 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `7e022923-b45b-4f46-9830-cc0e06f2aea2`.

```portal
▲ segment new nginx-mesh nginx-mesh
▲ segment gap add nginx-mesh nm-001 specification 30 Cert SAN expansion to cover new hexperiment subdomains: grimoire, gnosis, ritual-hands, subuglass, spectraglyph, hex, hexicon, crash-n-mortar, store, portal. Currently cert has only 5 SANs after partial renewal. CF SSL/TLS in Full (not strict) masks the gap.
▲ segment gap add nginx-mesh nm-002 implementation 20 Template engine — generate nginx server block from a nginx-route Thing. Handle proxy_pass, static root, SSL cert paths, CORS map, WebSocket upgrade
▲ segment gap add nginx-mesh nm-003 implementation 20 Command: ▼ earth nginx sync — read all nginx-route Things, generate .conf files, write to /opt/homebrew/etc/nginx/servers/, reload nginx
▲ segment gap add nginx-mesh nm-004 implementation 20 Command: ▲ nginx add <domain> [--proxy :3333] [--static /path] — create nginx-route Thing
▲ segment gap add nginx-mesh nm-005 implementation 20 Add cocotrix.stream nginx-route Thing — proxy to Portal :3333 with SSL + stream-specific headers
▲ segment gap add nginx-mesh nm-006 implementation 20 Wire into mesh boot: on Portal start, auto-sync nginx configs if stale (compare Thing updated_at vs config file mtime)
▲ segment gap add nginx-mesh nm-tendril implementation 20 "Tendril observability — ingress events (request received, connection opened, response sent) become observable inside Portal. nginx-route Things already exist (7). Add ingress event emission to the request pipeline so Portal can witness its own traffic as moons. Tendrils extend Portal, Portal does not depend on tendrils."
```
