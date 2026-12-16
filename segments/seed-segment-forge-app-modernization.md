---
Name: seed-segment-forge-app-modernization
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

# seed-segment-forge-app-modernization

Reseeds the `forge-app-modernization` segment and its 11 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `af243e97-7eaf-4b67-aa46-2f8ed68735de`.

```portal
▲ segment new forge-app-modernization forge-app-modernization
▲ segment gap add forge-app-modernization fam-001 implementation 80 Update PortalVessel to use unified sift API (/api/things with query params)
▲ segment gap add forge-app-modernization fam-002 implementation 60 Auth support (login/logout, cookie/token forwarding, Traveler filter)
▲ segment gap add forge-app-modernization fam-003 implementation 120 Being feed view (SwiftUI equivalent of the web being page feed)
▲ segment gap add forge-app-modernization fam-004 implementation 150 Sacred DAW timeline view (SwiftUI transport bar with density waveform)
▲ segment gap add forge-app-modernization fam-005 implementation 100 Ring hierarchy tabs with case-expansion
▲ segment gap add forge-app-modernization fam-006 implementation 100 MapKit integration for sacred-cartography (waypoint Things with citrine coordinates)
▲ segment gap add forge-app-modernization fam-007 implementation 60 Proximity alerts via CoreLocation geofencing
▲ segment gap add forge-app-modernization fam-008 implementation 80 Video playback (SpectraGlyph streaming from /video/:doc_id)
▲ segment gap add forge-app-modernization fam-009 implementation 100 Bluesky integration (AT Protocol feed display)
▲ segment gap add forge-app-modernization fam-010 implementation 40 Build and distribute (TestFlight or direct .app)
▲ segment gap add forge-app-modernization fam-011 implementation 5 SlabRollView.swift hardcodes d6 physics cubes; no read of topaz.face_count. Web vessel cosmostack already renders some gems as dice via the GEMS Formula (face-count to die-shape). Port that mapping into Forge.app's dice chambers (SlabRollView, HexCubeChamber, SubuChamber) so native rendering matches.
```
