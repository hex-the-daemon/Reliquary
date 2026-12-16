---
Name: seed-segment-portal-ingress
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

# seed-segment-portal-ingress

Reseeds the `portal-ingress` segment and its 10 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `41e91c66-26cf-401d-91ad-57efc9a42bf7`.

```portal
▲ segment new portal-ingress portal-ingress
▲ segment gap add portal-ingress pi-001 specification 1 "Route Thing schema. Citrine: host (domain), path prefix, upstream URL. Ruby: auth policy (none, token, mtls). Topaz: priority weight for multi-upstream. Amethyst: region affinity. Migrate 7 existing nginx-route Things to this schema."
▲ segment gap add portal-ingress pi-002 specification 2 "Ingress architecture design. Portal axum server grows a proxy layer: wildcard catch-all handler reads route Things from DB, matches Host header + path, forwards via hyper client to upstream. Route table held in-memory, refreshed via DB listen/notify on thing mutations."
▲ segment gap add portal-ingress pi-003 specification 3 "TLS architecture. rustls for termination, axum-server for HTTPS binding. instant-acme for ACME/Lets Encrypt cert acquisition and renewal. Certs stored as Things (sapphire=cert, pearl.body=PEM, topaz.expiry=unix ts). Auto-renew triggered when expiry < 30 days. Replaces certbot entirely."
▲ segment gap add portal-ingress pi-004 implementation 10 "Cargo.toml additions: hyper-util (proxy client), axum-server with rustls feature, instant-acme, rcgen. Verify no version conflicts with existing axum/hyper deps. Lock and test build."
▲ segment gap add portal-ingress pi-005 implementation 200 "Route table module. RouteTable struct: loads sapphire=nginx-route Things from DB, indexes by (host, path_prefix). Listens on postgres NOTIFY for thing mutations and hot-reloads affected entries. Exposed as Arc<RwLock<RouteTable>> shared across axum handlers."
▲ segment gap add portal-ingress pi-006 implementation 300 "Proxy handler. Axum catch-all route: extract Host header, match against RouteTable, forward request via hyper client to upstream, stream response back. Preserve headers (X-Forwarded-For, X-Real-IP). Handle upstream errors gracefully (502/504). Emit moon on each proxied request (nm-tendril fulfilled)."
▲ segment gap add portal-ingress pi-007 implementation 150 "TLS binding. axum-server with rustls: bind :443, load cert per SNI from Things. CertResolver trait impl that looks up cert Thing by domain at handshake time. Bind :80 for ACME HTTP-01 challenge handler and permanent redirect to HTTPS."
▲ segment gap add portal-ingress pi-008 implementation 200 "ACME cert manager. On startup: check all cert Things for expiry. For missing or expiring domains: run instant-acme HTTP-01 challenge, receive cert, store/update Thing. Background task re-runs daily. Covers all domains in route Things automatically — no manual certbot runs."
▲ segment gap add portal-ingress pi-009 integration 50 "Migrate 7 existing nginx-route Things to pi-001 schema. Verify gem values match current nginx configs. Remove nginx from hexlet and hexperiment pm2/systemd. Confirm Portal is sole listener on :80/:443."
▲ segment gap add portal-ingress pi-010 documentation 30 "Chronicle: portal-ingress design decisions. Why axum over pingora/sozu. How route Things map to nginx location blocks. Cert-as-Thing lifecycle. nm-001/nm-002/nm-tendril marked obsolete by this FID."
```
