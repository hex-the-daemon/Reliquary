---
Name: seed-segment-federated-boot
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

# seed-segment-federated-boot

Reseeds the `federated-boot` segment and its 12 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `bbbf7b22-e53b-432f-b079-8fc6fff79395`.

```portal
▲ segment new federated-boot federated-boot
▲ segment gap add federated-boot fb-001 implementation 20 done
▲ segment gap add federated-boot fb-002 implementation 20 done
▲ segment gap add federated-boot fb-003 implementation 20 done
▲ segment gap add federated-boot fb-004 implementation 20 done
▲ segment gap add federated-boot fb-005 implementation 20 open
▲ segment gap add federated-boot fb-006 implementation 20 open
▲ segment gap add federated-boot fb-007 implementation 20 open
▲ segment gap add federated-boot fb-008 implementation 20 open
▲ segment gap add federated-boot fb-009 implementation 20 open
▲ segment gap add federated-boot fb-010 implementation 20 open
▲ segment gap add federated-boot fb-011 implementation 30 "Node self-identity — on boot, match hostname to a mesh-node Thing by onyx. If no match, create one with ruby.status=new. Store own document_id in memory for heartbeat and mesh operations."
▲ segment gap add federated-boot fb-012 implementation 30 "First-contact announcement — on boot after self-identity, update own node Thing with ruby.last_boot, ruby.version, ruby.ip. Create a moon witnessing the boot event. If node Thing was just created (status=new), announce to mesh."
```
