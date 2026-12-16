---
Name: muse
Kind: help
Body:
  title: AI communion
Mark:
  corpus:
  - muse
Link:
  summoner: portal
---
# 🜁 Muse — AI communion

Commune with the sacred AI through natural conversation.

## 🎭 Basic usage

```thing
Name: △ muse
Kind: command
Body:
  title: Muse status and model info
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'status: Ollama local, 2 models (qwen2.5:14b + nomic-embed-text)'
    status: works
  mcp:
    exposed: true
  usage: △ muse [status]
Data:
  element: 0
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

| Command | What it does |
|---|---|
| `/muse` | Enter Muse conversation mode |
| `/muse <message>` | Quick message to Muse |

```thing
Name: ▼ muse
Kind: command
Body:
  title: Commune with AI
Mark:
  audit:
    day: 545
    nodes: Ymir
    note: 'bare: usage — ▼ muse <message> (asks the Ollama Muse)'
    status: needs arguments
  bare: true
  base_name: muse
  category: muse
  domain: muse
  handler: cmd_muse
Data:
  element: 0
  sort_order: 0
Access:
  privilege: public
  tags:
  - help
Link:
  parent: /0 0
  summoner: portal
ring: commands
```

## 💬 In Muse mode

- Type naturally to converse with Muse.
- `/exit` or `/quit` — return to Portal
- `/clear` — clear the conversation history
- `/balance` — check your .coin balance
- `/upload <file>` — upload a file for context

## 💰 Economy

- Each message costs .coin based on token usage.
- The balance is shown in the status bar; `/balance` checks what remains.

## 🔧 Configuration

- Uses the Ollama backend on a mesh node.
- Model: llama3.2 (or the configured model).
- Tunnel: `/mesh tunnel minihex muse --pull`

Aliases: `/m` (when not in a mesh context).
