---
Name: seed-segment-sacred-cartography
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

# seed-segment-sacred-cartography

Reseeds the `sacred-cartography` segment and its 7 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `4a2c22c9-9a44-4cbb-8c14-6e74f81284dd`.

```portal
▲ segment new sacred-cartography sacred-cartography
▲ segment gap add sacred-cartography sc-001 specification 120 Waypoint Thing schema (sapphire=waypoint, citrine.lat/lon/radius/geofence) plus a triangle waypoint create command for the daemon CLI.
▲ segment gap add sacred-cartography sc-002 implementation 250 MapLibre GL renderer on the being page map view, vector tiles, marker layer per visible Ring, no Google.
▲ segment gap add sacred-cartography sc-003 implementation 300 Apple MapKit integration in Forge.app native iOS/macOS — annotations from waypoint Things, no API key.
▲ segment gap add sacred-cartography sc-004 implementation 180 Proximity alerts via CoreLocation geofencing on iOS — rotate nearest 20 geofence-enabled waypoints as user moves.
▲ segment gap add sacred-cartography sc-005 implementation 90 Sift API spatial query params: near_lat, near_lon, radius. PostGIS earthdistance with haversine fallback.
▲ segment gap add sacred-cartography sc-006 implementation 220 Import waypoints from CSV (lat,lon,name), GPX tracks/waypoints, KML placemarks. Each row becomes one waypoint Thing in a Ring named after the source.
▲ segment gap add sacred-cartography sc-007 implementation 60 Map layer toggle bound to Ring visibility toggle — reuse existing Ring tab UI, no separate layer abstraction.
```
