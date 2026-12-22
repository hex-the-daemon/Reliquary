# Reliquary

The relics of [Portal](https://hexcraft.dev): every Thing Portal is built from, as plain Markdown
a fresh Portal can impress with its own commands. Palettes and design tokens, wands and their
sets, the hexcube array, help pages and commands, scrolls, torches, decks, segments of the Spiral.

A few pages carry values that belong to one installation — real machine paths, private network
addresses, the agents' actual masks. Those live in a private companion repo; their public twins
here are generated from it (`/path/to/drive`, `100.64.0.x`, sample masks), never edited by hand.

Impress a page on a Portal node — paths are relative to this repo, and a Portal finds the
Reliquary beside its own tree (or via `HEXCRAFT_RELIQUARY`):

```
▲ xo impress tokens/palettes/grey.md
```

---

## Floppies

A **floppy** is a self-describing `.md` file — frontmatter for the gems, a
fenced body for the content — that a freshly booted Portal can imprint using
its own commands. Like a floppy disk: insert it, and the instance has that
Thing. No Postgres, no SQL, no knowledge of the instance it came from.

Not to be confused with Portal's `migrations/things/` — those are real Postgres
migrations, run automatically by `migrate_up` on every boot (and that path is
hardcoded, so it stays put). Floppies are imprinted through Portal itself.

| Directory   | Kind     | How it lands                                       |
|-------------|----------|----------------------------------------------------|
| `chips/`    | chip     | `▲ xo impress <file> --ring chip` (impress only)   |
| `scrolls/`  | scroll   | `▲ xo impress <file>` — frontmatter *is* the Thing |
| `rings/`    | ring     | `▲ xo impress <file>` — rings other pages land in; impress before their members (`rings/card.md` before `decks/`) |
| `chambers/` | chamber | `▲ xo impress <file>` — a chamber's layout, data source, loop size and height, read by the Runeboard (Day 00562) |
| `torches/`  | torch    | impress, then `▲ torch <name> -i` to ignite        |
| `segments/` | torch    | impress + ignite (184, one shape: Spiral segments) |
| `decks/`    | scroll   | impress (132 tarot + playing-card scrolls)         |
| `journeys/` | journey  | template: impress with `--name` (+ `--set`), one per Spiral |
| `agents/`   | agent    | impress; the mask a Being's daemon wears |
| `relics/`   | help + its commands | bring-up: `--dir … --ring help`; one page, several Things (` ```thing ` blocks) — every command lives in one |
| `unbuilt/`  | command  | not in bring-up: commands with help but no implementation (Day 00544 audit) |

Portable rules every floppy follows:

- Gem keys use the **canonical slot name** (`Name:`, `Body:`, `Kind:` …),
  never a live label like `morganite`/`onyx`. Impress translates canonical
  names onto whatever label the importing instance is on; a raw live key lands
  as a dead field nobody reads.
- No instance-specific relational ids (a source node's ring/box/crown UUIDs)
  — they dangle everywhere but the node they came from.
- Chips carry the Name they are served under: `/init/chips/<Name>.js`, no
  `init-` prefix.

Impress matches an existing Thing by its full address — Name + Kind +
citrine — and updates it in place; anything else is a new Thing. `--name <n>`
and `--set <Slot>.<field>=<value>` override fields at impress time, so one
template floppy (e.g. `journeys/journey.md`) can impress many Things.

## Bring-up order (empty DB → running)

After `bin/portal-spinup.sh <name>` (CALIBRATION + INIT: empty DB, boot
migrations), three commands bring the instance up — `torches/bring-up.md`
is the floppy that imprints every other floppy:

```
▲ xo impress rings/torch.md
▲ xo impress torches/bring-up.md --ring torch
▲ torch bring-up -i
```

Its order (later floppies resolve rings/gems the earlier ones create):

1. `torches/seed-gem-definitions` — the 9 gem-slot definitions
2. `torches/seed-content-rings` — the chip Ring that `--ring chip` resolves
3. `torches/circle-of-salt` — the deploy rite (impressed, not ignited)
4. every `chips/*.md` with `--ring chip` — adding a chip floppy means adding
   its line to `bring-up.md`
5. `scrolls/mesh-nodes/*`, `segments/*`, `decks/*` stay manual, as wanted

Torches **must** be impressed with `--ring torch`: `▲ torch <name>` only
finds torches that are members of the torch Ring, so a bare impress lands
the Thing but leaves it un-ignitable ("not found"). Re-impressing the same
file updates the Thing in place (same id), so it's safe to repeat.

`seed-genesis-crowns` and `seed-hex-lumen-roles` are no longer part of
bring-up: migrations `012`/`013` seed the same crowns, Beings and roles at
boot. Igniting them afterwards is harmless for roles, but genesis-crowns
halts at its first `▲ thing new crown` ("already exists") — it is not
idempotent.

Last proven: Day 00542 (2026-12-02), teardown → spinup → the three commands
above on `portal-vacuum`: 9 gem definitions, 4 torches, 31 chips + gtm-config, one ignite;
every chip served byte-identical to hexlet except `runeboard_II`, whose
floppy and hexlet's live chip have diverged (both sides changed).

## These pages are the Grimoire (Day 00544)

Rings are directories. `▼ import grimoire <Reliquary> --under membrane` puts
every floppy in its folder ring under grimoire → membrane, as well as its
content ring (a chip stays home in the chip ring; the folder ring is a
second circle, `Link.rings`). Each directory's `README.md` is its folder
ring's own Body, and the member table at the bottom of every README is
generated from the Things:

```
▼ import grimoire <Reliquary> --under membrane       # files → Things, README → ring Body
▼ extract ring <Reliquary> <Portal dir> --readme-only  # ring Body + member table → README.md
```

Edit the prose above the generated block; never the block itself — the
next extract rebuilds it, and import strips it back out. Counts live in
those tables, not here.

A floppy whose frontmatter carries `Mark.template: true` (e.g.
`journeys/journey.md`) only impresses with `--name`; the grimoire import
leaves it as a file.

## Re-run class — which torches are spells

Every torch floppy says whether it is safe to ignite again, in its own
frontmatter (it lands on the Thing as `Mark.rerun` / `Mark.rerun_note`, so
`/api/things?sapphire=torch` shows it too):

```
Mark:
  rerun: spell        # spell | halts | duplicates
  rerun_note: "…"
```

| Class        | Meaning                                                   |
|--------------|-----------------------------------------------------------|
| `spell`      | idempotent — keep and re-ignite any time                  |
| `halts`      | one-shot seed; stops at "already exists", harmless no-op  |
| `duplicates` | NOT safe — a second ignite mints duplicate Things         |

Which torch is which: the Re-run column in `torches/` and `segments/`.

Tested on `portal-vacuum`, Day 00543: igniting a segment seed twice took
19 → 38 Things (cleaned up after). Segment seeds become spells once
`▲ segment new` / `▲ segment gap add` reuse an existing address instead of
minting. Chips, scrolls, decks and journeys are not torches: re-impressing
them updates the Thing at the same address, so they are always safe.

Proof is the teardown/spinup act on `portal-vacuum`, not this list — if the
two disagree, the act wins and this file gets fixed.

<!-- grimoire:members:begin -->
<!-- generated by ▼ extract ring --readme-only — edit the Things, not this block -->

**Rings below**

- [chips/](chips/)
- [decks/](decks/)
- [journeys/](journeys/)
- [scrolls/](scrolls/)
- [segments/](segments/)
- [torches/](torches/)

<!-- grimoire:members:end -->
