---
Kind: torch
Name: circle-of-salt
Mark:
  rerun: spell
  rerun_note: "Deploy rite: Atomize first, gates, backup, deploy, chips as relics, staged cycles. Built to run every deploy."
---

# Circle of Salt — the deploy rite

Genesis: Day 00542 (2026-12-02). Rewritten Day 00557: the rite starts from Atomize and
chips travel as relics.

Order is the deployment protocol: **Atomize first** → gates → backup → pull+build
everywhere → chips extracted from Atomize into the Reliquary → hexperiment takes the
chips, cycles and must come up healthy → hexlet last. Every step is fail-fast: a
△/▲/▼ Error or a non-zero shell exit halts the torch, so nothing reaches hexlet
that didn't pass everything before it.

**Atomize first (hch-016).** Work lands in Atomize; the nodes fast-forward to it. The rite
refuses if hexlet's tree has uncommitted tracked edits (work belongs in Atomize), or if
Atomize does, and fast-forwards main FROM Atomize — refusing unless main is an ancestor of Atomize
(main ahead of Atomize, or the two diverged, both stop the rite).
Atomize is built and cycled before anything else, so the code that ships has already run.

**No deploy commit.** `▲ mesh deploy` runs without a message, so it commits nothing:
untracked files in the tree are never swept into a deploy again. Commits are made in
Atomize, with their own messages.

**Chips as relics, over the mesh (hch-018 → Day 00557).** Atomize pushes every chip (`--ring chip`)
to each node as a file-less relic: `▼ mesh sync push <node> --ring chip --relic`. Each arrives as
its relic page and is IMPRESSED there — matched by address (Name + Kind + citrine), never over
work newer on that node (Time.edited), snapshotted first, merged, rings re-homed by name. A chip
refused as **newer here** halts the rite before anything overwrites it. every node takes its
chips after its own restart — hexlet too, through `--then` (see Stepped). The
Reliquary is no longer committed every deploy: it is the deliberate public record and bring-up
source — refresh it with `▼ extract chip --all` when you mean to.

**What every Portal needs (Day 00558).** Right after the chips, Atomize pushes ring
`primordial-00558` the same way — the torches any Portal needs to come up, stay postured and be
undone (bring-up, the seed-* torches, spawn/teardown-node, revert-run, this rite). The ring's own
Thing travels first so every member lands in it. Day-stamped: a later day's set is a new ring.

**Ymir, the stranger (Day 00558).** `▲ mesh deploy` pulls and builds every node in THIS
Portal's `mesh-node` ring — Ymir is there now (spawn-node registers each child with the
deployer). The rite cycles it and pushes it `primordial-00558` and `portal-chips-00562`: Ymir holds
what a Portal needs — the torches, and the engine chips that draw any Being's data — not hexlet's
own (its `nerve-*` domains, its settings filed as chips). A fresh Portal works out of the box and
starts empty (Day 00562). It keeps its own mesh secret; Atomize reaches it through
`~/.hexcraft/secrets/mesh-secret-ymir` (ref `mesh-secret-node`).

portal-cycle.sh = pm2 spawn probe (throwaway `--version`, catches the post-update dyld
hang) → `pm2 restart <app>` (never --update-env) → poll /api/health → △ align. hexlet is
--detach'd; its restart+health result lands in ~/.hexcraft/logs/portal-cycle-portal-hexlet.log.

hexpass is pull-only (Mark.build_mode = pull): it takes the code, nothing is built for it.

**The paper trail (hch-021).** Every ignition is a `torch-run` Thing (🧾 in the output); every write
the rite makes — on any node — carries its id as Link.run. The rite records the commit it shipped on
the run, and each portal-cycle appends its node's outcome (Mark.cycle_<app>), the detached hexlet
cycle included. The whole story of a deploy: `▼ extract trail <run id>` on each node.

**Stepped (Day 00559).** The rite is stages — each a named block, so any one re-runs alone
(`-i only=<stage>`) or a halted rite resumes (`-i from=<stage>`). The last stage,
`hexlet-relics`, is `when-named`: a plain ignite skips it. Hexlet's restart is the rite's last
step (it kills the daemon running the rite), so the detached cycle re-ignites just that stage
once the NEW hexlet daemon is healthy (`portal-cycle.sh … --then`): hexlet takes its relics
through its new receiver, never one deploy behind (hch-025). Its outcome lands on this run as
Mark.then_portal_hexlet, and as its own torch-run.

Impress with: ▲ xo impress torches/circle-of-salt.md --ring torch   (from Reliquary-Veiled)
Dry run:      ▲ torch circle-of-salt
Ignite:       ▲ torch circle-of-salt -i
One stage:    ▲ torch circle-of-salt -i only=nodes
Resume:       ▲ torch circle-of-salt -i from=deploy

The gates: both trees clean, main fast-forwarded from Atomize, the commit recorded on the run.

```portal gates
> git -C /path/to/drive/Sacred-Lab diff --quiet HEAD
> git -C /path/to/drive/Atomize diff --quiet HEAD
> git -C /path/to/drive/Sacred-Lab fetch -q /path/to/drive/Atomize 00541-atomize && git -C /path/to/drive/Sacred-Lab merge-base --is-ancestor HEAD FETCH_HEAD && git -C /path/to/drive/Sacred-Lab merge -q --ff-only FETCH_HEAD
let commit = > git -C /path/to/drive/Sacred-Lab rev-parse HEAD
▲ gem {run} ruby.commit {commit}
```

Atomize first: built and cycled before anything else moves.

```portal atomize
> zsh -lc 'cd /path/to/drive/Atomize/HexOS/Portal/rust && cargo build --release'
> /path/to/drive/Atomize/HexOS/Portal/bin/portal-cycle.sh portal-atomize
```

This Portal's own checks, then its backup — before any node changes.

```portal checks
△ verify
△ align
▼ compress moons --execute
▼ backup
```

```portal deploy
▲ mesh deploy
```

The other nodes: cycled onto the new build, then given their relics.

```portal nodes
> /path/to/drive/Sacred-Lab/HexOS/Portal/bin/portal-cycle.sh portal-hexperiment
> /path/to/drive/Sacred-Lab/HexOS/Portal/bin/portal-cycle.sh portal-ymir
> HX_SOCKET=$HOME/.hexcraft/portal-atomize.sock HEXCRAFT_DB_NAME=atomize $HOME/bin/hx '▼ mesh sync push ymir --ring primordial-00558 --relic --url http://127.0.0.1:3337'
> HX_SOCKET=$HOME/.hexcraft/portal-atomize.sock HEXCRAFT_DB_NAME=atomize $HOME/bin/hx '▼ mesh sync push ymir --ring portal-chips-00562 --relic --url http://127.0.0.1:3337'
> HX_SOCKET=$HOME/.hexcraft/portal-atomize.sock HEXCRAFT_DB_NAME=atomize $HOME/bin/hx '▼ mesh sync push hexperiment --ring chip --relic --url http://127.0.0.1:3334'
> HX_SOCKET=$HOME/.hexcraft/portal-atomize.sock HEXCRAFT_DB_NAME=atomize $HOME/bin/hx '▼ mesh sync push hexperiment --ring primordial-00558 --relic --url http://127.0.0.1:3334'
```

Hexlet last: restarted detached, then this rite's `hexlet-relics` stage on its new daemon.

```portal hexlet
> /path/to/drive/Sacred-Lab/HexOS/Portal/bin/portal-cycle.sh portal-hexlet --detach --then "HX_SOCKET=$HOME/.hexcraft/portal-hexlet.sock HEXCRAFT_DB_NAME=hexlet $HOME/bin/hx '▲ torch circle-of-salt -i only=hexlet-relics'"
```

```portal hexlet-relics when-named
> HX_SOCKET=$HOME/.hexcraft/portal-atomize.sock HEXCRAFT_DB_NAME=atomize $HOME/bin/hx '▼ mesh sync push hexlet --ring chip --relic --url http://127.0.0.1:3333'
> HX_SOCKET=$HOME/.hexcraft/portal-atomize.sock HEXCRAFT_DB_NAME=atomize $HOME/bin/hx '▼ mesh sync push hexlet --ring primordial-00558 --relic --url http://127.0.0.1:3333'
```
