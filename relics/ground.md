---
Name: ground
Kind: help
Body:
  title: Exports and imports — the earth commands
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# ▼ Ground — exports and imports

Earth (▼) commands move things between Portal and the filesystem: backups,
exports of its formats, and imports.

## Backups and extraction

```thing
Name: ▼ backup
Kind: command
Body:
  title: Backup path
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: '▼ backup /tmp/…: 8.6 MB gzipped dump of ymir'
    status: works
  base_name: backup
  category: ground
  domain: ground
  handler: cmd_earth_backup
Data:
  element: -1
  sort_order: 2
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /-1 0
  summoner: portal
ring: commands
```

```thing
Name: ▼ extract
Kind: command
Body:
  title: Ring extraction
Mark:
  audit:
    day: 545
    nodes: hexlet
    note: ▼ extract relic round-trips all 17 relics byte-for-byte
    status: works
  base_name: extract
  category: ground
  domain: ground
  handler: cmd_earth_extract
Data:
  element: -1
  sort_order: 1
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /-1 1
  summoner: portal
ring: commands
```

## Imports

```thing
Name: ▼ import
Kind: command
Body:
  title: Grimoire filesystem import
Mark:
  audit:
    day: 545
    nodes: hexlet
    note: '▼ import grimoire floppies/torches (dry run, then real: 7 new, 1 updated)'
    status: works
  base_name: import
  category: ground
  domain: ground
  handler: cmd_earth_import
Data:
  element: -1
  sort_order: 0
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /-1 -1
  summoner: portal
ring: commands
```

## Format exports

```thing
Name: ▼ init
Kind: command
Body:
  title: Init format export
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: prints the combined shell init (colors, prompt, aliases, ssh) for eval
    status: works
  base_name: init
  category: ground
  domain: ground
  handler: cmd_earth_init
Data:
  element: -1
  sort_order: 6
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /-1 1
  summoner: portal
ring: commands
```

```thing
Name: ▼ prompt
Kind: command
Body:
  title: Prompt format export
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: prints the hex-prompt chip snippet
    status: works
  base_name: prompt
  category: ground
  domain: ground
  handler: cmd_earth_prompt
Data:
  element: -1
  sort_order: 5
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /-1 1
  summoner: portal
ring: commands
```

```thing
Name: ▼ colors
Kind: command
Body:
  title: Color scheme export
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: prints the hex-colors chip snippet
    status: works
  base_name: colors
  category: ground
  domain: ground
  handler: cmd_earth_colors
Data:
  element: -1
  sort_order: 4
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /-1 1
  summoner: portal
ring: commands
```

```thing
Name: ▼ ssh
Kind: command
Body:
  title: SSH config export
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: prints ssh aliases from the alias ring
    status: works
  base_name: ssh
  category: mesh
  domain: mesh
  handler: cmd_earth_ssh_config
Data:
  element: -1
  sort_order: 2
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /-1 1
  summoner: portal
ring: commands
```
