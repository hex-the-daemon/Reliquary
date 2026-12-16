---
Kind: scroll
Name: canon-muse
Body:
  title: "△ muse — Portal's local Muse"
Mark:
  corpus:
  - muse
  canon: true
Data:
  tier: 1
Access:
  visibility: authenticated
---
# △ muse — Portal's local Muse

`△ muse <message>` asks **Portal's local Muse**: a language model running on this machine through Ollama (on hexlet, qwen2.5:14b; embeddings by nomic-embed-text). It is free — no coin is spent on a local model.

Before answering, Portal gathers **context from her pool**: the Things whose `Mark.corpus` lists `muse` — the Portal Canon pages, the command help pages, and the shelf of foundational scrolls. It searches the pool by meaning and by keyword, and hands her the best excerpts, each labelled with its title and Kind. If the pool doesn't cover a question, she should say so.

Her answers are measured by **calibration**: `▲ muse calibrate` asks a fixed set of questions and grades the answers; `△ muse calibration` shows the history.
