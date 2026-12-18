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

**Chips as relics (hch-018).** `▼ extract chip --all` on Atomize writes every chip to the
Reliquary (not-public ones to Reliquary-Veiled/private; a public chip holding real values
gets its real page in Reliquary-Veiled and its public twin in the Reliquary, from the
`veil-map` secret). Both repos are committed and pushed, then each node impresses them —
a twin defers to its real page, and a chip that is **newer here** than its relic is
refused, which halts the rite before anything overwrites it. hexlet takes its chips
before its own restart: this torch runs on hexlet's daemon, and restarting it ends the torch.

portal-cycle.sh = pm2 spawn probe (throwaway `--version`, catches the post-update dyld
hang) → `pm2 restart <app>` (never --update-env) → poll /api/health → △ align. hexlet is
--detach'd; its restart+health result lands in ~/.hexcraft/logs/portal-cycle-portal-hexlet.log.

hexpass is pull-only (Mark.build_mode = pull): it takes the code, nothing is built for it.

**The paper trail (hch-021).** Every ignition is a `torch-run` Thing (🧾 in the output); every write
the rite makes — on any node — carries its id as Link.run. The rite records the commit it shipped on
the run, and each portal-cycle appends its node's outcome (Mark.cycle_<app>), the detached hexlet
cycle included. The whole story of a deploy: `▼ extract trail <run id>` on each node.

Impress with: ▲ xo impress torches/circle-of-salt.md --ring torch   (from Reliquary-Veiled)
Dry run:      ▲ torch circle-of-salt
Ignite:       ▲ torch circle-of-salt -i

```portal
> git -C /path/to/drive/Sacred-Lab diff --quiet HEAD
> git -C /path/to/drive/Atomize diff --quiet HEAD
> git -C /path/to/drive/Sacred-Lab fetch -q /path/to/drive/Atomize 00541-atomize && git -C /path/to/drive/Sacred-Lab merge-base --is-ancestor HEAD FETCH_HEAD && git -C /path/to/drive/Sacred-Lab merge -q --ff-only FETCH_HEAD
let commit = > git -C /path/to/drive/Sacred-Lab rev-parse HEAD
▲ gem {run} ruby.commit {commit}
> zsh -lc 'cd /path/to/drive/Atomize/HexOS/Portal/rust && cargo build --release'
> /path/to/drive/Atomize/HexOS/Portal/bin/portal-cycle.sh portal-atomize
△ verify
△ align
▼ compress moons --execute
▼ backup
▲ mesh deploy
> HX_SOCKET=$HOME/.hexcraft/portal-atomize.sock HEXCRAFT_DB_NAME=atomize $HOME/bin/hx '▼ extract chip --all'
> git -C /path/to/drive/Reliquary-Veiled add -A -- private $(cd /path/to/drive/Reliquary-Veiled && ls -d chips 2>/dev/null) && (git -C /path/to/drive/Reliquary-Veiled diff --cached --quiet || git -C /path/to/drive/Reliquary-Veiled commit -qm 'chips: extracted from Atomize by Circle of Salt') && git -C /path/to/drive/Reliquary-Veiled push -q
> git -C /path/to/drive/Reliquary add chips && (git -C /path/to/drive/Reliquary diff --cached --quiet || git -C /path/to/drive/Reliquary commit -qm 'chips: extracted from Atomize by Circle of Salt') && git -C /path/to/drive/Reliquary push -q
> /path/to/drive/Sacred-Lab/HexOS/Portal/bin/portal-cycle.sh portal-hexperiment
> HX_SOCKET=$HOME/.hexcraft/portal-hexperiment.sock HEXCRAFT_DB_NAME=hexperiment $HOME/bin/hx '▲ xo impress --dir /path/to/drive/Reliquary/chips --ring chip'
> HX_SOCKET=$HOME/.hexcraft/portal-hexperiment.sock HEXCRAFT_DB_NAME=hexperiment $HOME/bin/hx '▲ xo impress --dir /path/to/drive/Reliquary-Veiled/private/chips --ring chip'
> HX_SOCKET=$HOME/.hexcraft/portal-hexlet.sock HEXCRAFT_DB_NAME=hexlet $HOME/bin/hx '▲ xo impress --dir /path/to/drive/Reliquary/chips --ring chip'
> HX_SOCKET=$HOME/.hexcraft/portal-hexlet.sock HEXCRAFT_DB_NAME=hexlet $HOME/bin/hx '▲ xo impress --dir /path/to/drive/Reliquary-Veiled/private/chips --ring chip'
> /path/to/drive/Sacred-Lab/HexOS/Portal/bin/portal-cycle.sh portal-hexlet --detach
```
