---
Name: seed-segment-zero-downtime-deploy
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

# seed-segment-zero-downtime-deploy

Reseeds the `zero-downtime-deploy` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `ac237914-8af9-433f-a663-6d4d42d1bace`.

```portal
▲ segment new zero-downtime-deploy zero-downtime-deploy
▲ segment gap add zero-downtime-deploy zdd-001 implementation 10 "Add wait_ready: true, listen_timeout: 5000, kill_timeout: 3000 to ecosystem.config.js. pm2 will wait for ready signal before killing old process."
▲ segment gap add zero-downtime-deploy zdd-002 implementation 15 "Portal sends ready signal to pm2 after server is listening. In Rust: after axum bind succeeds, write to pm2 IPC or send SIGUSR2. process.send ready in Node — Rust equivalent via stdout or signal."
▲ segment gap add zero-downtime-deploy zdd-003 implementation 10 "Change mesh deploy to use pm2 reload instead of pm2 restart on remote nodes. Local hexlet uses reload too. SSH command: pm2 reload hexos-portal."
▲ segment gap add zero-downtime-deploy zdd-004 implementation 20 "Graceful shutdown handler in Portal — on SIGTERM, stop accepting new connections, wait for in-flight requests to complete (max 3s), then exit. Axum graceful_shutdown with tokio signal handler."
▲ segment gap add zero-downtime-deploy zdd-005 implementation 25 "Binary copy in mesh deploy writes directly to target path — ETXTBSY when binary is running on Linux. Fix: scp to target.new then atomic mv into place. Same fix applied to pipe fallback."
```
