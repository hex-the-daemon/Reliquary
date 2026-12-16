---
Name: xo
Kind: help
Body:
  title: Hexocampus knowledge base
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# 📜 Hexocampus — the knowledge base

Search and navigate the sacred document corpus.

## 🔍 Search and read

```thing
Name: △ xo
Kind: command
Body:
  title: Search, read, status
Mark:
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  base_name: xo
  category: knowledge
  domain: knowledge
  handler: cmd_stem_hexocampus
  mcp:
    exposed: true
Data:
  element: 0
  sort_order: 0
Access:
  privilege: public
  tags:
  - help
Link:
  parent: /0 1
  summoner: portal
ring: commands
```

| Command | What it does |
|---|---|
| `/xo <query>` | Semantic search across all documents |
| `/xo search <query>` | Same as `/xo <query>` |
| `/xo r <1-5>` | Read a search result by number |
| `/xo read <uuid>` | Read a document by UUID |

To read a result straight from search, by number or UUID:

```thing
Name: ▼ xo
Kind: command
Body:
  title: Read document by search result number or UUID
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: grounding help'
    status: works
  category: knowledge
  mcp:
    exposed: true
    schema:
      properties:
        args:
          description: Result number (1-5) or document UUID
          type: string
      type: object
  parent: /xo
  usage: ▼ xo <1-5|uuid>
Data:
  element: -1
Access:
  tags:
  - read
  - retrieve
  - hexocampus
  visibility: public
Link:
  parent: /-1 0
  summoner: portal
ring: commands
```

## 📊 Status

| Command | What it does |
|---|---|
| `/xo status` | Hexocampus stats (docs, chunks, vectors) |
| `/xo stats` | Same as `/xo status` |

## 🔄 Changing the corpus

Impressing, editing and quarantining documents:

```thing
Name: ▲ xo
Kind: command
Body:
  title: Edit/impress/quarantine
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: impress/edit help'
    status: works
  base_name: xo
  category: knowledge
  domain: knowledge
  handler: cmd_forge_hexocampus
Data:
  element: 1
  sort_order: 0
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /1 0
  summoner: portal
ring: commands
```

| Command | What it does |
|---|---|
| `/△ scroll sync` | Sync filesystem scrolls to the database |
| `/xo reindex` | Rebuild vector embeddings |

## 💡 Search tips

- Use natural language queries.
- Semantic search finds related concepts.
- Results are ranked by similarity score.

Aliases: `/xo`, `/hexocampus`.

## 🧰 The xo subcommands

Each takes an argument — run bare, the read-type ones search for their own name instead.

```thing
Name: △ xo search
Kind: command
Body:
  title: Search Hexocampus with semantic query
Mark:
  aliases:
  - /xo s
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    note: bare searches for "search"; △ xo search <query> works
    status: needs arguments
  category: knowledge
  handler: cmd_hexocampus_search
  mcp:
    exposed: true
  parent: /xo
  usage: /xo search <query>
Data:
  element: 0
Access:
  tags:
  - search
  - knowledge
  - hexocampus
  visibility: public
Link:
  parent: /0 1
  summoner: portal
ring: commands
```

```thing
Name: △ xo read
Kind: command
Body:
  title: Read full document by ID (result-number shorthand only works inside the interactive TUI)
Mark:
  aliases:
  - /xo r
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    note: bare searches for "read"; △ xo read <uuid> works
    status: needs arguments
  category: knowledge
  handler: cmd_hexocampus_read
  mcp:
    exposed: true
  parent: /xo
  usage: /xo read <id>  (result-number shorthand is TUI-only)
Data:
  element: 0
Access:
  tags:
  - read
  - document
  - hexocampus
  visibility: public
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

```thing
Name: △ xo context
Kind: command
Body:
  title: Get RAG context for Muse communion
Mark:
  aliases:
  - /xo c
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    note: bare runs a search for the word "context"; △ xo context <query> works (RAG context)
    status: needs arguments
  category: knowledge
  handler: cmd_hexocampus_context
  mcp:
    exposed: true
  parent: /xo
  usage: /xo context <query>
Data:
  element: 0
Access:
  tags:
  - rag
  - context
  - muse
  - hexocampus
  visibility: public
Link:
  parent: /0 1
  summoner: portal
ring: commands
```

```thing
Name: △ xo facet
Kind: command
Body:
  title: Show gem value facets - unique values and counts
Mark:
  aliases:
  - /xo f
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    note: bare searches for "facet"; △ xo facet <kind> works
    status: needs arguments
  category: knowledge
  handler: cmd_hexocampus_facet
  mcp:
    exposed: true
  parent: /xo
  usage: /xo facet <gem>
Data:
  element: 0
Access:
  tags:
  - facet
  - gem
  - hexocampus
  visibility: public
Link:
  parent: /0 1
  summoner: portal
ring: commands
```

```thing
Name: △ xo status
Kind: command
Body:
  title: Show Hexocampus statistics - documents, chunks, embeddings
Mark:
  aliases:
  - /xo st
  audit:
    day: 544
    nodes: hexlet · hexperiment · Ymir
    status: works
  category: knowledge
  handler: cmd_hexocampus_status
  mcp:
    exposed: true
  parent: /xo
  usage: /xo status
Data:
  element: 0
Access:
  tags:
  - status
  - stats
  - hexocampus
  visibility: public
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

Changing what's in the corpus:

```thing
Name: ▲ xo impress
Kind: command
Body:
  title: Import file into Hexocampus
Mark:
  aliases:
  - /xo i
  audit:
    day: 545
    nodes: hexlet
    note: relics, torches, charters and scrolls impressed Day 545
    status: works
  category: knowledge
  handler: cmd_hexocampus_impress
  mcp:
    exposed: true
  parent: /xo
  usage: /xo impress <path>
Data:
  element: 1
Access:
  tags:
  - import
  - file
  - hexocampus
  visibility: public
Link:
  parent: /1 1
  summoner: portal
ring: commands
```

```thing
Name: ▲ xo edit
Kind: command
Body:
  title: Edit a document in Hexocampus knowledge base
Mark:
  aliases:
  - /hexocampus
  audit:
    day: 545
    nodes: Ymir
    note: usage — ▲ xo edit <document_uuid>
    status: needs arguments
  category: knowledge
  handler: handle_xo
  usage: /xo <query>
Data:
  element: 1
Access:
  tags:
  - search
  - knowledge
  visibility: public
Link:
  parent: /1 0
  summoner: portal
ring: commands
```

```thing
Name: ▼ xo quarantine
Kind: command
Body:
  title: Manage quarantined documents awaiting approval
Mark:
  aliases:
  - /xo q
  audit:
    day: 545
    nodes: Ymir
    note: reports quarantine (empty on Ymir)
    status: works
  category: knowledge
  handler: cmd_hexocampus_quarantine
  mcp:
    exposed: true
    min_role: guardian
  parent: /xo
  usage: /xo quarantine [list|approve|reject]
Data:
  element: -1
Access:
  tags:
  - quarantine
  - moderation
  - hexocampus
  visibility: public
Link:
  parent: /-1 -1
  summoner: portal
ring: commands
```

```thing
Name: ▼ xo reindex
Kind: command
Body:
  title: Batch chunk and embed pending documents
Mark:
  aliases:
  - /xo ri
  audit:
    day: 545
    nodes: hexlet
    note: '▼ xo reindex chronicle: 218 docs re-embedded'
    status: works
  category: knowledge
  handler: cmd_hexocampus_reindex
  mcp:
    exposed: true
    min_role: guardian
  parent: /xo
  usage: /xo reindex [type]
Data:
  element: -1
Access:
  tags:
  - reindex
  - embed
  - hexocampus
  visibility: public
Link:
  parent: /-1 0
  summoner: portal
ring: commands
```
