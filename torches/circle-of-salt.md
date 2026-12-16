---
Kind: torch
Name: circle-of-salt
Mark:
  rerun: spell
  rerun_note: "Deploy rite: gates, backup, deploy, staged cycles. Built to run every deploy."
---

# Circle of Salt — the deploy rite

Genesis: Day 00542 (2026-12-02). Supersedes the DB-only version (last
edited Jun 26) that restarted hexperiment + hexlet together, with no spawn
probe and no health check, via `pm2 restart … --update-env`.

Order is the deployment protocol: gates → backup → pull+build everywhere →
hexperiment cycles and must come up healthy → hexlet last.
Every step is fail-fast: a △/▲/▼ Error or a non-zero shell exit halts the
torch, so a failed probe or an unhealthy hexperiment never reaches hexlet.

portal-cycle.sh = pm2 spawn probe (throwaway `--version`, catches the
post-update dyld hang) → `pm2 restart <app>` (never --update-env) → poll
/api/health. hexlet is --detach'd: this torch normally runs on hexlet's own
daemon, and restarting it kills the torch — hexlet's restart+health result
lands in ~/.hexcraft/logs/portal-cycle-portal-hexlet.log.

No chronicle step (Day 00544): the old `▲ chronicle` only opened forge mode
— a no-op in a torch — and chronicle-N is now sealed by the midnight tick
for the day that ENDED. A torch step runs on the pre-deploy binary, so
sealing here could only ever write a partial, early chronicle.

Atomize/Vacuum are not cycled: they are dev/proof nodes, deployed by hand.

Impress with: ▲ xo impress floppies/torches/circle-of-salt.md --ring torch
Dry run:      ▲ torch circle-of-salt
Ignite:       ▲ torch circle-of-salt -i msg="your message"

```portal
△ verify
△ align
▼ compress moons --execute
▼ backup
▲ mesh deploy "{msg}"
> /path/to/drive/Sacred-Lab/HexOS/Portal/bin/portal-cycle.sh portal-hexperiment
> /path/to/drive/Sacred-Lab/HexOS/Portal/bin/portal-cycle.sh portal-hexlet --detach
```
