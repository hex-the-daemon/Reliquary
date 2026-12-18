---
Kind: ring
Name: command-history
Body:
  title: Command execution history - logged by Portal
Mark:
  order_by: time
Access:
  visibility: public
---

# command-history (Ring)

Every command a Portal runs is logged as a `command-history` Thing in this Ring
(`db::log_command_history`) — what ran, how it ended, how long it took, and who ran it.
Credentials typed into a command are masked before anything is written, and a visiting
binary logs nothing (hch-017).

Without this Ring a node logs **no** history at all, silently: the logger looks the Ring
up by name and skips when it isn't there. Impress it once per fresh instance (bring-up does).

```
▲ xo impress rings/command-history.md
```
