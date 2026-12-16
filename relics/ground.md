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
    note: '▼ import grimoire torches (dry run, then real: 7 new, 1 updated)'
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

```thing
Name: ▼ import pdf
Kind: command
Body:
  title: A text-heavy PDF (a research paper) into Things
  body: |
    # ▼ import pdf

    `▼ import pdf <file.pdf> [--under <ring>] [--dry-run]` — the default ring is grimoire › papers.

    A front end on `▼ import grimoire` — no new stack. pdf-inspector turns the PDF into Markdown
    (italics off, page markers kept, headers/footers stripped); a cleanup pass joins line-break
    hyphens (compounds like non-trivial keep theirs) and drops the arXiv margin stamp; the paper is
    split at its section level and staged as Markdown pages in `~/.hexcraft/imports/pdf/<paper>/`;
    the grimoire importer makes the Things, chunks and embeds them, and `▼ import undo` reverses it.

    **What it makes** — the paper's own ring under `grimoire › papers`:
    - `paper` — title, front matter, contents with page spans, a list of every figure and table
      caption with its page; Mark: authors, arxiv, doi, published, venue, category (looked up at
      arXiv or Crossref from the id printed in the PDF); Data: page_count, sections, figures,
      tables, sha256; Loc.path: a kept copy of the PDF
    - `paper-section` — one per section, Data.pages = the pages it spans; every chunk records the
      page it starts on, so `△ xo search` cites "section · p. N"
    - `citation` — one per bibliography entry, in a `references` ring: authors, title, year, doi,
      arxiv. A citation whose arXiv id or DOI matches a paper in this Portal gets Mark.resolves —
      both ways, so importing a cited paper later links it up instead of duplicating it

    **Re-importing** the same PDF updates the same Things (stable Names). `--dry-run` shows the plan.

    **Limits** — scanned PDFs (pages that need OCR) are refused; figure images stay out; tables come
    through as Markdown and complex ones (merged cells) garble; a paper that sets subsections in its
    section heading size splits at those too, and a heading the font sizes don't mark is missed.
    Uploading a PDF over HTTP isn't supported yet — import by path.
Mark:
  audit:
    day: 556
    nodes: atomize
    note: 'ResNet (12 pp → 9 sections, 50/50 references), GPT-3 (75 pp → 20 sections, 139 references), BERT (16 pp; GPT-3''s [DCLT18] resolved to it)'
    status: works
  base_name: import pdf
  category: ground
  domain: ground
  handler: cmd_earth_import_pdf
Data:
  element: -1
  sort_order: 1
Access:
  privilege: forge
  tags:
  - help
Link:
  parent: /-1 -1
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
