---
Kind: torch
Name: seed-gem-definitions
Mark:
  rerun: spell
  rerun_note: "A check, safe to run any number of times — halts if the gem definitions aren't right."
---

# Seed Gem Definitions — are this Portal's gems in place?

Genesis: Day 432 — so a fresh Portal has its gem ring and one definition per gem slot, and every
▲ gem write on it is validated (without them, validation quietly falls back to compiled
defaults). Rewritten Day 00557 to keep that purpose under how Portals are built now:

**Migration 027 (Day 00547) seeds them** — on every boot, idempotently, under each slot's LIVE
label (so `morganite`/`turquoise` on hexlet, `onyx`/`pearl` on Atomize). The old body created them
with `▲ thing new gem onyx …` — hardcoded labels, wrong on any renamed node, and it halted on a
second run ("a ring named 'gem' already exists"). Bring-up stopped running it for that reason.

So this torch now **proves** what it used to make: `△ align` checks the gem invariants — the gem
definitions are loaded, one per live label, and match the database — and fails if they don't,
which halts the torch. Run it on any Portal, any time.

```portal
△ align
```
