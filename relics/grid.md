---
Name: grid
Kind: help
Body:
  title: The ternary navigation grid
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# ✦ The grid — navigation by element

Three elements, each a row: air (0) observes, fire (1) acts, earth (-1)
preserves. A cell is `/<element> <motion>`; the bare element is its row.

## The rows

```thing
Name: /0
Kind: command
Body:
  body: Observation commands for viewing artifacts.
  title: Observe - list and inspect sacred artifacts
Mark:
  aliases:
  - △
  - /△
  - /observe
  - /gaze
  audit:
    day: 545
    nodes: Ymir
    note: stem hub
    status: works
  category: navigation
  handler: handle_triangle
  usage: /△ <type> [name]
Data:
  element: 0
Access:
  tags:
  - observe
  - list
  visibility: public
Link:
  summoner: portal
ring: commands
```

```thing
Name: /1
Kind: command
Body:
  body: Transformation commands for creating artifacts.
  title: Transform - create and modify artifacts
Mark:
  aliases:
  - ▲
  - /▲
  - /forge
  - /transform
  audit:
    day: 545
    nodes: Ymir
    note: interactive (TUI) — over the socket it says so
    status: works
  category: navigation
  handler: handle_triangle_up
  usage: /▲ <action> [args]
Data:
  element: 1
Access:
  tags:
  - transform
  - create
  visibility: authenticated
Link:
  summoner: portal
ring: commands
```

```thing
Name: /-1
Kind: command
Body:
  body: Grounding commands for exporting and syncing.
  title: Ground - export and sync artifacts
Mark:
  aliases:
  - ▼
  - /▼
  - /earth
  - /ground
  audit:
    day: 545
    nodes: Ymir
    note: earth hub
    status: works
  category: navigation
  handler: handle_triangle_down
  usage: /▼ <action> [args]
Data:
  element: -1
Access:
  tags:
  - ground
  - export
  visibility: public
Link:
  summoner: portal
ring: commands
```

## Air (0) — observing

```thing
Name: /0 0
Kind: command
Body:
  title: Observe - view what is
Mark:
  aliases:
  - △ △
  - △○
  - /△ △
  audit:
    day: 545
    nodes: Ymir
    note: system status
    status: works
  category: air
  handler: cmd_matrix_air_neutral
  matrix:
  - 0
  - 0
  parent: /0
  usage: /0 0 [noun]
Data:
  element: 0
Access:
  tags:
  - observe
  - status
  - air
  visibility: public
Link:
  summoner: portal
ring: commands
```

```thing
Name: /0 1
Kind: command
Body:
  title: Search - explore and discover
Mark:
  aliases:
  - △ ▲
  - △⊕
  - /△ ▲
  audit:
    day: 545
    nodes: Ymir
    note: Air positive — search
    status: works
  category: air
  handler: cmd_matrix_air_positive
  matrix:
  - 0
  - 1
  parent: /0
  usage: /0 1 [noun]
Data:
  element: 0
Access:
  tags:
  - search
  - explore
  - air
  visibility: public
Link:
  summoner: portal
ring: commands
```

```thing
Name: /0 -1
Kind: command
Body:
  title: History - view the past
Mark:
  aliases:
  - △ ▼
  - △⊖
  - /△ ▼
  audit:
    day: 545
    nodes: Ymir
    note: Air negative — history
    status: works
  category: air
  handler: cmd_matrix_air_negative
  matrix:
  - 0
  - -1
  parent: /0
  usage: /0 -1 [noun]
Data:
  element: 0
Access:
  tags:
  - history
  - observe
  - air
  visibility: public
Link:
  summoner: portal
ring: commands
```

## Fire (1) — acting

```thing
Name: /1 1
Kind: command
Body:
  title: Create - make new artifacts
Mark:
  aliases:
  - ▲ ▲
  - ▲⊕
  - /▲ ▲
  audit:
    day: 545
    nodes: Ymir
    note: Fire positive — enhance
    status: works
  category: fire
  handler: cmd_matrix_fire_positive
  matrix:
  - 1
  - 1
  parent: /1
  usage: /1 1 [noun] [name]
Data:
  element: 1
Access:
  tags:
  - enhance
  - edit
  - fire
  visibility: public
Link:
  summoner: portal
ring: commands
```

```thing
Name: /1 0
Kind: command
Body:
  title: Enhance - refine and improve
Mark:
  aliases:
  - ▲ △
  - ▲○
  - /▲ △
  audit:
    day: 545
    nodes: Ymir
    note: Fire neutral — create
    status: works
  category: fire
  handler: cmd_matrix_fire_neutral
  matrix:
  - 1
  - 0
  parent: /1
  usage: /1 0 [noun] [name]
Data:
  element: 1
Access:
  tags:
  - create
  - forge
  - fire
  visibility: public
Link:
  summoner: portal
ring: commands
```

```thing
Name: /1 -1
Kind: command
Body:
  title: Destroy - unmake and archive
Mark:
  aliases:
  - ▲ ▼
  - ▲⊖
  - /▲ ▼
  audit:
    day: 545
    nodes: Ymir
    note: Fire negative — destroy (help only)
    status: works
  category: fire
  handler: cmd_matrix_fire_negative
  matrix:
  - 1
  - -1
  parent: /1
  usage: /1 -1 [noun] [name]
Data:
  element: 1
Access:
  tags:
  - destroy
  - archive
  - fire
  visibility: public
Link:
  summoner: portal
ring: commands
```

## Earth (-1) — preserving

```thing
Name: /-1 0
Kind: command
Body:
  title: Anchor - persist and save state
Mark:
  aliases:
  - ▼ △
  - ▼○
  - /▼ △
  audit:
    day: 545
    nodes: Ymir
    note: Earth neutral — anchor
    status: works
  category: earth
  handler: cmd_matrix_earth_neutral
  matrix:
  - -1
  - 0
  parent: /-1
  usage: /-1 0 [noun] [name]
Data:
  element: -1
Access:
  tags:
  - anchor
  - persist
  - earth
  visibility: public
Link:
  summoner: portal
ring: commands
```

```thing
Name: /-1 1
Kind: command
Body:
  title: Export - release to filesystem
Mark:
  aliases:
  - ▼ ▲
  - ▼⊕
  - /▼ ▲
  audit:
    day: 545
    nodes: Ymir
    note: Earth positive — export
    status: works
  category: earth
  handler: cmd_matrix_earth_positive
  matrix:
  - -1
  - 1
  parent: /-1
  usage: /-1 1 [noun] [name]
Data:
  element: -1
Access:
  tags:
  - export
  - release
  - earth
  visibility: public
Link:
  summoner: portal
ring: commands
```

```thing
Name: /-1 -1
Kind: command
Body:
  title: Import - absorb from filesystem
Mark:
  aliases:
  - ▼ ▼
  - ▼⊖
  - /▼ ▼
  audit:
    day: 545
    nodes: Ymir
    note: Earth negative — import
    status: works
  category: earth
  handler: cmd_matrix_earth_negative
  matrix:
  - -1
  - -1
  parent: /-1
  usage: /-1 -1 [path]
Data:
  element: -1
Access:
  tags:
  - import
  - absorb
  - earth
  visibility: public
Link:
  summoner: portal
ring: commands
```
