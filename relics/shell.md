---
Name: shell
Kind: help
Body:
  title: Shell access
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# 🐚 Shell — system access

Execute shell commands with sacred privilege levels.

```thing
Name: ▼ shell
Kind: command
Body:
  title: Shell format export
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: prints the shell-alias chip for eval
    status: works
  base_name: shell
  category: ground
  domain: ground
  handler: cmd_earth_shell
Data:
  element: -1
  sort_order: 3
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /-1 1
  summoner: portal
ring: commands
```

## ⚡ Quick commands

| Command | What it does |
|---|---|
| `!<command>` | Execute a shell command directly |
| `/shell <command>` | Same as `!<command>` |

## 🔐 Privilege levels

| Level | Shell access |
|---|---|
| God | Full shell access, any command |
| Creator | Most commands, some restrictions |
| Guardian | Limited safe commands only |
| Explorer | No shell access |
| None | No shell access |

## ⚠️ Restrictions (non-God)

- No `sudo` / `su`
- No `rm -rf /`
- No system-modification commands

## 💡 Examples

`!ls -la` · `!git status` · `/shell pwd` · `!cat ~/.bashrc`

## 📋 Notes

- Commands execute in Portal's working directory.
- A lone `cd` doesn't persist between commands; chain it instead (`cd dir && …`).
- Output is displayed in Portal's output area.
