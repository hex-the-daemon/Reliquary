---
Kind: torch
Name: spawn-node
Mark:
  rerun: halts
  rerun_note: "Refuses if the node's folder already exists — tear it down first (teardown-node), or resume a halted run with from=<block>."
---
# Spawn Node

**A fresh, federated Portal on this hearth — made the way a new being would
make one.** Genesis: Day 00544 (2026-12-04). Ymir was the first node it made.

A Portal (the *parent*) runs this rite to bring another Portal into the world:
its own clone of the public repo, its own database, its own identity on the
mesh, its own secrets. Nothing of the parent comes along except the hearth it
runs on. Each block below is one stage, explained right above it; ignite the
whole rite, or only some stages (see *Calling it* at the end).

## The node's shape

Every value is a torch variable. These are the defaults — any of them can be
overridden when you ignite (`-i name=… port=…`). The two secrets are
generated fresh for this node and shown only as `••••`; they live in its pm2
entry, never in a Thing. The database password is the hearth's Postgres
credential: same machine, same Postgres, same role.

```portal setup
default name = "ymir"
default dir = "Ymir"
default port = "3337"
default hearth = "hexlet"
default hearth_host = "100.64.0.1"
default ssh_host = "hexlet"
default db_user = "lumen"
default db_admin = "hex"
default repo = "git@github.com:you/portal.git"
default branch = "main"
default root = "/path/to/drive"
default domains = "[]"
default deployer = "hexlet"   # the Portal whose ▲ mesh deploy (Circle of Salt) builds every node
default sign_identity = "CDAA0290AD67A51D8776CE7F33AD112881084F5B"
let home = > printf %s ~
let user = > id -un
let path = > printf %s "$PATH"
let tree = "{root}/{dir}"
let portal = "{tree}/HexOS/Portal"
let reliquary = "{root}/Reliquary"
let bin = "{portal}/rust/target/release/hexos-portal"
let sock = "{home}/.hexcraft/portal-{name}.sock"
let deployer_sock = "{home}/.hexcraft/portal-{deployer}.sock"
let pm2 = > command -v pm2
secret db_password = > grep '^HEXCRAFT_DB_PASSWORD=' "{home}/HEXCRAFT/Sacred-Lab/.env" | cut -d= -f2-
secret mesh_secret = > openssl rand -hex 32
secret encryption_key = > openssl rand -hex 32
```

## 1 · The repo, as anyone would get it

Nothing local is reused: a real `git clone` of the public repo, a cold build,
then a check that the build really produced a binary (a build step that
silently does nothing can't slip through). The binary is signed with a stable
identity so macOS recognises it across rebuilds instead of asking again.

```portal repo
> test ! -e "{tree}" || { echo "{tree} already exists — tear the node down first"; exit 1; }
> git clone -q -b {branch} {repo} "{tree}"
> "{home}/.cargo/bin/cargo" build --release -q --manifest-path "{portal}/rust/Cargo.toml"
> test -x "{bin}" || { echo "build produced no binary at {bin}"; exit 1; }
> cp -p "{bin}" "{bin}.signing" && codesign --force --sign {sign_identity} --identifier dev.hexcraft.portal "{bin}.signing" && mv -f "{bin}.signing" "{bin}"
```

## 2 · An empty database

Just the database and its two extensions. Everything else — gem slots,
cycles, the journey, rings — comes from the node's own migrations on its
first boot.

```portal database
> PGPASSWORD="{db_password}" createdb -h localhost -U {db_admin} -O {db_user} "{name}"
> PGPASSWORD="{db_password}" psql -q -h localhost -U {db_admin} -d "{name}" -c "CREATE EXTENSION IF NOT EXISTS vector; CREATE EXTENSION IF NOT EXISTS pgcrypto;"
```

## 3 · Its own node

The node starts in a **clean environment** (`env -i`): none of the parent's
secrets, tokens or subscriptions ride along. It is told only who it is — its
hearth, its node name, its database, its own secrets — and to read no `.env`
(`HEXCRAFT_ENV_FILE=none`). Then we wait for it to answer on its port.

```portal start
> env -i HOME="{home}" PATH="{path}" USER="{user}" RUST_LOG=info HEXCRAFT_HEARTH_ID={hearth} HEXCRAFT_NODE_ID={name} HEXCRAFT_DB_NAME={name} HEXCRAFT_DB_USER={db_user} HEXCRAFT_DB_PASSWORD="{db_password}" HEXCRAFT_MESH_SECRET={mesh_secret} HEXCRAFT_ENCRYPTION_KEY={encryption_key} HEXCRAFT_ENV_FILE=none HX_SOCKET="{sock}" "{pm2}" start "{bin}" --name portal-{name} --cwd "{portal}" -- --web --port {port} --static-dir "{tree}/HexOS/Vessels/Web-Vessel/static"
> for i in $(seq 1 90); do curl -sf http://127.0.0.1:{port}/api/health >/dev/null && exit 0; sleep 2; done; echo "portal-{name} not healthy on :{port}"; exit 1
```

## 4 · Bring-up, from the Reliquary

The same three commands that bring any fresh Portal up — sent to the **new**
node's socket, using the relics in the Reliquary beside it. `hx` exits non-zero when
a command or torch fails, so a failed bring-up halts this rite too.

```portal bringup
> HX_SOCKET="{sock}" HEXCRAFT_DB_NAME={name} hx '▲ xo impress {reliquary}/rings/torch.md'
> HX_SOCKET="{sock}" HEXCRAFT_DB_NAME={name} hx '▲ xo impress {reliquary}/torches/bring-up.md --ring torch'
> HX_SOCKET="{sock}" HEXCRAFT_DB_NAME={name} hx '▲ torch bring-up -i'
```

## 5 · The registry: it knows itself, and we know it

A node finds the domains it serves on its own row in the `mesh-node` ring
(`Mark.domains` — its Being subdomains spawn under the wildcard). The new
node gets that ring and its row; then this Portal records the same row, so
the parent can find its child on the mesh — and so does the **deployer** (default
`hexlet`), whose `▲ mesh deploy` is what pulls and builds every node. A node only this
Portal knows is never deployed: Ymir, spawned from Atomize, fell two migrations behind
that way (Day 00558). Last, the new node's own mesh secret is kept for the senders in
`~/.hexcraft/secrets/mesh-secret-{name}` (0600; see ref `mesh-secret-node`) — a
sovereign node refuses the shared secret. Kept only if absent: a resumed run
(`from=`, `only=`) draws a new `mesh_secret` it never gave the node; teardown-node removes it.

```portal registry
> HX_SOCKET="{sock}" HEXCRAFT_DB_NAME={name} hx '▲ xo impress {reliquary}/rings/mesh-node.md'
> HX_SOCKET="{sock}" HEXCRAFT_DB_NAME={name} hx '▲ xo impress {reliquary}/scrolls/mesh-nodes/node.md --ring mesh-node --name {name} --set Loc.host={hearth_host} --set Loc.port={port} --set Loc.ssh_host={ssh_host} --set Loc.repo_paths=["{tree}"] --set Mark.domains={domains} --set Mark.hearth={hearth}'
▲ xo impress {reliquary}/scrolls/mesh-nodes/node.md --ring mesh-node --name {name} --set Loc.host={hearth_host} --set Loc.port={port} --set Loc.ssh_host={ssh_host} --set Loc.repo_paths=["{tree}"] --set Mark.domains={domains} --set Mark.hearth={hearth}> HX_SOCKET="{deployer_sock}" HEXCRAFT_DB_NAME={deployer} hx '▲ xo impress {reliquary}/scrolls/mesh-nodes/node.md --ring mesh-node --name {name} --set Loc.host={hearth_host} --set Loc.port={port} --set Loc.ssh_host={ssh_host} --set Loc.repo_paths=["{tree}"] --set Mark.domains={domains} --set Mark.hearth={hearth}'
> umask 077 && mkdir -p "{home}/.hexcraft/secrets" && { [ -e "{home}/.hexcraft/secrets/mesh-secret-{name}" ] || printf %s "{mesh_secret}" > "{home}/.hexcraft/secrets/mesh-secret-{name}"; }
```

## 6 · Keep it

One restart through `portal-cycle.sh` (sign → probe → restart → health), so
the node boots knowing its own registry row; then `pm2 save` so it comes back
after pm2 itself restarts.

```portal keep
> "{portal}/bin/portal-cycle.sh" portal-{name}
> pm2 save
```

## Calling it

These are examples — a block in any language other than `portal` never runs.

```hx
▲ torch spawn-node                                          # dry run, every block
▲ torch spawn-node -i name=ymir dir=Ymir port=3337          # the whole rite
▲ torch spawn-node -i name=ymir dir=Ymir from=bringup       # resume a halted run
▲ torch spawn-node -i name=ymir dir=Ymir only=registry,keep # just those stages
```

`only=` and `from=` still evaluate every `default`, `let` and `secret` line
(the stages that run need their variables); only the commands of the skipped
stages are left out. The inverse is `teardown-node`.
