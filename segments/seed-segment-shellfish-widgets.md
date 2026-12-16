---
Name: seed-segment-shellfish-widgets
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

# seed-segment-shellfish-widgets

Reseeds the `shellfish-widgets` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

**Merged from 2 duplicate segment Things on hexlet** (same real-duplication bug already seen on `init-runeboard`/`init-state`/`gateway-shell` this session) — gaps unioned by gap_id, not silently dropped.

Source: hexlet, segment `65ac1823-4c10-4b96-8a1d-cb97d40f8451`, `54c3f112-263d-4028-93d3-6e1ae6db2967`.

```portal
▲ segment new shellfish-widgets shellfish-widgets
▲ segment gap add shellfish-widgets sw-001 specification 1 "Widget push protocol. Payload: 'Secure ShellFish Widget 3.0\n❴unix_ts❵\n❴arg_b64❵\n❴arg_b64❵...' encrypted AES-256-CBC with PORTAL_WIDGET_KEY (hex), prepend IV (16 bytes), base64 encode. POST to https://secureshellfish.app/push/?user=PORTAL_WIDGET_USER. Crates needed: aes + cbc (block-modes)."
▲ segment gap add shellfish-widgets sw-002 implementation 80 "widget_push(target: &str, title: &str, rows: &[(&str, &str, &str)]) -> Result<()>. Builds payload string, AES-256-CBC encrypts with random IV, base64 encodes IV+ciphertext, POSTs via reqwest. Shared utility used by all widget pushers. Lives in src/server/widgets.rs."
▲ segment gap add shellfish-widgets sw-003 implementation 60 "FID widget pusher. Queries sapphire=fid Things scoring < 10, sorts by score desc, formats top 6 as color-coded rows (green>=8, yellow>=6, orange<6). Pushes to target='fid' with '❴N❵ fids' title. Mirrors hex-widget-fid logic exactly."
▲ segment gap add shellfish-widgets sw-004 implementation 60 "Gaps widget pusher. Queries top 4 priority FIDs from gaps, formats as rectangular widget rows. Pushes to target='gaps' with '❴N❵ open gaps' title and list.bullet icon. Mirrors hex-widget-gaps logic."
▲ segment gap add shellfish-widgets sw-005 implementation 40 "Pulse + counter widget pushers. Pulse: day number, realm, active cycle. Counter: Thing count from DB. These mirror hex-widget-pulse and hex-widget-counter. All four pushers called together in push_all_widgets()."
▲ segment gap add shellfish-widgets sw-006 integration 20 "Wire into Portal background tasks. PORTAL_WIDGET_KEY + PORTAL_WIDGET_USER env vars gate activation. Spawn tokio task calling push_all_widgets() on 1-hour interval. Remove cron entry once confirmed working."
```
