---
Name: seed-segment-token-hardening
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

# seed-segment-token-hardening

Reseeds the `token-hardening` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `f148d853-de68-45bc-b76d-720782d78c11`.

```portal
▲ segment new token-hardening token-hardening
▲ segment gap add token-hardening th-001 specification 1 Scoped tokens: design least-privilege token scopes per being and per capability, replacing the all-or-nothing god-on-local daemon token. A token carries the command/tool set it may invoke; leaking one no longer means leaking everything.
▲ segment gap add token-hardening th-002 specification 2 Rotation and short TTL: one-command token rotation (extend daemon auth), automatic expiry, and a rotate-on-exposure flow so a token that touches the transcript or an untrusted surface can be burned and reissued without downtime.
▲ segment gap add token-hardening th-003 implementation 2 Secret redaction at the membrane: my_token and any token-bearing tool output must not surface a raw scrd_ value into model context or the transcript. Mask, hand off ephemerally, or scope to a one-shot — the model coordinates without ever holding the secret in plaintext.
▲ segment gap add token-hardening th-004 implementation 3 Prompt-injection defense: MCP and tool results flow straight into model context, so a poisoned Thing body or query result can carry instructions. Treat all tool output as data — flag or sanitize embedded directives before they enter context, and never act on instructions sourced from a Thing.
▲ segment gap add token-hardening th-005 integration 4 Token audit trail: log every token issuance and use (being, command/tool, timestamp) and surface anomalies in pulse/status. A leaked or misused token becomes visible instead of silent — the moon already logs writes, extend it to auth events.
▲ segment gap add token-hardening th-006 implementation 25 'Daemon identity rot: register a lumen daemon proper (lumen-daemon-legacy is the only working auth path and its name is a lie). One daemon per being, discoverable, documented in hx-fallback.'
```
