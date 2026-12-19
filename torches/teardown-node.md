---
Kind: torch
Name: teardown-node
Mark:
  rerun: halts
  rerun_note: "Needs -i confirm=<name>; refuses the hearth's own nodes."
---

# Teardown Node — remove a spawned node completely (spawn-node's inverse)

Genesis: Day 00544 (2026-12-04).

  ▲ torch teardown-node -i name=ymir dir=Ymir confirm=ymir

Stops and deletes its pm2 app, drops its database, deletes its folder.
Its registry row here is left (a re-spawn updates the same address).
No defaults for name/dir/confirm: an unset {name} skips every step.

```portal
default root = "/path/to/drive"
default db_admin = "hex"
let home = > printf %s ~
let tree = "{root}/{dir}"
secret db_password = > grep '^HEXCRAFT_DB_PASSWORD=' "{home}/HEXCRAFT/Sacred-Lab/.env" | cut -d= -f2-
> test "{confirm}" = "{name}" || { echo "pass -i confirm={name} to tear down {name}"; exit 1; }
> case "{name}" in hexlet|hexperiment|atomize|vacuum) echo "refusing to tear down {name}"; exit 1;; esac
> pm2 delete portal-{name} >/dev/null 2>&1; pm2 save >/dev/null; echo "pm2: portal-{name} gone"
> PGPASSWORD="{db_password}" dropdb -h localhost -U {db_admin} --if-exists "{name}" && echo "dropped database {name}"
> test -d "{tree}" && rm -rf "{tree}" && echo "removed {tree}" || echo "no folder at {tree}"
> rm -f "{home}/.hexcraft/secrets/mesh-secret-{name}" && echo "forgot its mesh secret"
```
