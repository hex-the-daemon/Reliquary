---
Kind: agent
Name: blacksmith-assay
Body:
  title: "blacksmith-assay — sample mask (the real one is in the veiled reliquary)"
Link:
  daemon: lumen-blacksmith
Mark:
  mask: blacksmith
  acts_as: lumen
  task: "(veiled)"
  wake:
    scheduled: "blacksmith-assay — Sunday 00:30 on hexlet (after the daily tick seals Saturday)"
  tools:
    - △ gaps
    - △ spiral
    - △ segment
    - △ thing
    - △ xo search
    - △ xo read
    - /help
    - ▲ xo impress
  # Read the source; write only its own assay file.
  extra_tools:
    - Read
    - Grep
    - Glob
    - "Write(//tmp/hexcraft-beings/lumen/**)"
  add_dirs:
    - "{tree}"
    - /tmp/hexcraft-beings/lumen
  budget:
    max_turns: 80
    timeout_s: 2400
  outward: propose
Access:
  visibility: private
---

# blacksmith-assay (sample)

This is the public shape of the `blacksmith-assay` agent: its gems, tools and wake are as
they are, its instructions are not. The real mask lives in the private reliquary-veiled
repo; impress that one on a node.
