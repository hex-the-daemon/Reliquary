---
Kind: agent
Name: muse
Body:
  title: "muse — sample mask (the real one is in the veiled reliquary)"
Link:
  daemon: muse-being
Mark:
  mask: muse
  charter: muse-charter
  acts_as: being
  task: "(veiled)"
  context:
    - △ pulse
  wake:
    manual: "Hex pops in: Masks/muse/enter.sh (Claude) or --cli gemini"
  tools:
    - △ pulse
    - △ gaps
    - △ spiral
    - △ segment
    - △ gem
    - △ thing
    - △ xo search
    - △ xo read
    - /help
    - ▲ xo impress
  # Headless wakes (scheduled auguries) may write only in her own folder, which
  # ▲ xo impress requires for a Being: write the augury there, then impress it.
  extra_tools:
    - "Write(//tmp/hexcraft-beings/muse/**)"
    - "Read(//tmp/hexcraft-beings/muse/**)"
  add_dirs:
    - /tmp/hexcraft-beings/muse
  budget:
    max_turns: 40
    timeout_s: 1800
  outward: propose
Access:
  visibility: private
---

# muse (sample)

This is the public shape of the `muse` agent: its gems, tools and wake are as
they are, its instructions are not. The real mask lives in the private reliquary-veiled
repo; impress that one on a node.
