---
Kind: scroll
Name: daemon-agents
Body:
  title: "Daemon → Agent — a daemon that can think"
Mark:
  status: design
  genesis: "Day 00544"
---
# Daemon → Agent

**A design, mostly built** (steps 0–2 of the build order below). Genesis: Day 00544 (2026-12-04).
Nothing in this scroll executes — its examples are ` ```hx ` blocks.

## What a daemon already is

A **daemon** Thing (`Kind: daemon`) is a credentialed actor *for a Being*:

| Slot | Today | Meaning |
|---|---|---|
| `Link.staff` | Lumen / Hex | **who** it acts as |
| `Mark.spawn_context` | `being-daemon`, `blacksmith-daemon` | **which mask** it wears |
| `Mark.fingerprint` | (secret) | how it authenticates → `▲ daemon auth <name>` mints a session (`scrd_dmn_…`, 24 h) |
| `Mark.is_active`, `last_active_at` | | liveness |
| `Access` | private | daemons are credential Kinds: never listed by `/api/things` |

`lumen-being` (Lumen's own daemon) and `lumen-forge` (the Blacksmith) are
exactly the identities the masks need. What a daemon lacks is a **mind**:
something to do, the tools to do it with, when to wake, and limits.

## The agent: a linked Thing — the mask a daemon wears

Decided Day 00544:

- **One daemon per Being** — the Being's presence inside Portal: one
  identity, one credential (`lumen-being` for Lumen).
- **One agent per mask**, its own visible Thing (`Kind: agent`), linked to its
  Being's daemon. Masks are switchable; the Being stays the same, and
  everything any mask makes is the Being's.
- **Linked, not embedded** — a clean disconnect either way: entomb the agent
  and the daemon stays; revoke the daemon's credential and the agent's spec
  and history survive, unable to act until relinked. And the agent stays
  readable while the daemon (a credential Kind) is never listed.

```hx
Kind: agent
Name: brilliant
Link:
  daemon: lumen-being             # whose identity + credential it acts with
Mark:
  mask: brilliant
  charter: brilliant-charter      # a scroll Thing: its instructions
  task: "awaken: witness the day …"  # what one wake asks of it
  context: [△ pulse, △ gaps]      # gathered fresh into each wake
  wake:   { at: "00:15" }         # Portal's clock (events later — see below)
  tools:  [△ pulse, △ deck, △ gaps, ▲ xo impress]   # command Things it may call — nothing else
  budget: { max_turns: 12, timeout_s: 600 }
  outward: propose                # actions beyond its own Things wait for approval
```

- **charter** is a Thing (a scroll), so the instructions are versioned,
  visible to their readers, and linkable — the README/Grimoire way.
- **tools** are command Things (the MCP-exposed ones already are). The run
  gets exactly these; the list is the agent's whole reach.
- **wake** reuses Portal's own clock (the midnight tick that already writes
  the pulse and chronicle), not launchd. **Clock only for now:** waking on
  moons would fire on bookkeeping (most moons are `updated` row changes) and
  loop on its own writes; events come after they're filtered to real ones.
- **outward: propose** — see *Safety* below.

## A run

One primitive, `▲ daemon wake <name>` (what the tick calls), does:

1. **Credential** — mint a session for the daemon (as `▲ daemon auth` does),
   scoped to its `tools` list. Never Hex's session, never a god socket.
2. **Context** — the charter, plus whatever its context step gathers (the
   orient hook's pulse + gaps today; a run can declare more).
3. **Mind** — `claude -p` with Portal's MCP tools **restricted to the list**,
   `--max-turns` and a hard timeout. (The midnight chronicle already spawns
   `claude`; it just runs it with no tools and no timeout.)
4. **Record** — the run is sealed as a Thing (`Kind: agent-run`, private,
   owned by the daemon's Being): started, finished, tools used, outcome,
   what it made. Its step moons ride the existing moon log.

```hx
▲ daemon wake brilliant              # run now
▲ daemon wake brilliant --dry        # show the prompt + tool list, run nothing
△ daemon runs brilliant              # its recent runs
```

## Safety

- **Least privilege.** The run's token carries only its tools (this is
  gap `token-hardening/th-001`, scoped tokens — the one genuinely new piece).
- **Its own Things only, by default.** `can_edit` already confines a Being
  to what it owns or is crowned for.
- **Outward actions are proposals.** Anything that leaves its own Things —
  a deploy, a public post, a torch on another node — is written as a
  *proposal* Thing: the torch + its dry run, waiting. You approve
  (`▲ daemon approve <run>`), and only then does it ignite. Torches already
  give this for free: dry run = the plan, halt-on-failure = the brake.
- **Secrets stay masked.** `secret` torch variables and the command-history
  mask already keep values out of everything the run records.
- **A timeout always.** No run outlives its budget.

## The first agent: the Brilliant

It already behaves like one — launchd at 23:44 runs `claude -p "awaken…"`
in `Masks/brilliant/`, which reads its charter, pulls the cards, writes a
scroll and impresses it. Moving it in:

| Today | As a daemon-agent |
|---|---|
| launchd, 23:44 (misses the last 16 minutes) | Portal's tick, 00:15, for the day that ended |
| your session → blips owned by Hex | its own daemon → Lumen's |
| any tool the CLI allows | `△ pulse`, `△ d`, `△ gaps`, `▲ xo impress` |
| no limit | 12 turns, 10 minutes |
| log in `/tmp/brilliant-awaken.log` | an `agent-run` Thing |

## Build order

0. **Commands as floppies** — DONE (Day 00544): command Things (what MCP
   exposes as tools) lived only on hexlet and hexperiment, so fresh Portals
   offered no tools. They now live in `floppies/relics/` (help + commands in
   one page, 17 relics, each command carrying its `Mark.audit`) and bring-up
   impresses them — Ymir came up with `/help` and 28 MCP tools.
1. **The agent Thing + `▲ daemon wake --dry`** — DONE (cf671102): resolves
   daemon → Being, charter, tools → exact `mcp__portal__*` allow-list,
   budget, task, and prints the invocation. Tested: ready on hexperiment;
   on atomize it reports the missing daemon and 0/4 tools.
2. **The run** — DONE (Day 00545), one source for two doors:
   `▲ daemon wake <agent>` (headless: `claude -p` with only its tools,
   `--max-turns`, a hard timeout) and `▲ daemon enter <agent>` (you pop in:
   hx hands your terminal to Claude in the mask's folder). Both mint a fresh
   **Being session** for the daemon's Being (its own reach — never a god
   daemon; `--being` picks another), pass it only through the environment
   (`PORTAL_AGENT_TOKEN`), and record the visit as an `agent-run` Thing —
   door, start/end, exit, the Things made — revoking the session at the end.
   `△ daemon runs [<agent>]` lists both doors. Agents: `brilliant` (Lumen's
   witness mask) and `muse` (🜁 Muse as her own Being — `▲ being new muse
   --agent`; `--cli gemini` opens her Gemini self through the same door).
3. **Wake from the tick** — then retire the launchd job.
4. **Scoped tokens** (`th-001`) — replace the daemon's full session.
5. **Proposals + approval** — for the first agent that needs outward reach.

## Decided (Day 00544)

- The agent is a **linked Thing**, not a block on the daemon.
- **Clock wake only** until events are filtered to real ones.
- **One daemon per Being, one agent per mask.** The per-mask daemon
  `lumen-forge` becomes the blacksmith agent on `lumen-being`.
