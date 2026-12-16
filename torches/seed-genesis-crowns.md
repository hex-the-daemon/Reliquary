---
Kind: torch
Name: seed-genesis-crowns
Mark:
  rerun: halts
  rerun_note: "▲ thing new crown — not idempotent; crowns are seeded at boot by migrations 012/013."
---
# Genesis

Mints the `witness`/`architect` crown Things a fresh instance is missing.
`db/anchors.rs` already checks for these by name and warns loudly —
`"anchor-load: 'architect' crown Thing not found"` — every boot until this
runs.

Pinned to the exact UUIDs `anchors.rs` already compiles in as
`FALLBACK_WITNESS`/`FALLBACK_ARCHITECT`, so this ritual doesn't invent new
identity — it makes the compiled fallback and the real DB row the same
value by construction. Reproducible on any fresh instance: run this exact
file anywhere, and witness/architect land on the same two UUIDs every
time, because they're not generated here — they're pinned to values that
already exist in the compiled binary everyone who runs this shares.

## One-shot, by construction

`document_id` is the primary key, so a second attempt at either pinned
UUID fails at the schema level — not by an app-level duplicate check we
chose to add. There is no path to running this twice on one instance.

## Prerequisite

Impress with `▲ xo impress seed-genesis-crowns.md --ring torch`.

The impress step itself needs a Ring named `"torch"` to resolve *this*
torch by name afterward — a bootstrap-before-the-bootstrap problem, so it
can't be created by this torch's own body (you can't look this torch up
by name to ignite it until the ring already exists). Create it once per
instance first:

```
▲ thing new ring torch
```

## Ritual

```portal
▲ thing new crown witness --id 0b67eea6-7b9d-4cfa-8dda-7e80a4332b30
▲ thing new crown architect --id a15e2131-cea3-41d4-abc2-113f9c7ab885
```
