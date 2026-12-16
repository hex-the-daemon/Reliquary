---
Kind: scroll
Name: canon-literate-torches
Body:
  title: "Literate torches — documentation that runs"
Mark:
  corpus:
  - muse
  canon: true
Data:
  tier: 1
Access:
  visibility: authenticated
---
# Literate torches — documentation that runs

A **torch** is a Portal rite written as a page: prose explains each stage, and each stage is a fenced ```` ```portal <name> ```` block that runs when the torch is ignited (`▲ torch <name> -i`). Blocks in any other language (` ```hx `) are examples and never run. Documentation, execution and learning are the same page.

- **Variables:** `default name = …`, `let name = …` (text, a `> shell` capture, or a △▲▼ capture), `secret name = …` (masked everywhere); use them as `{name}`. An unset variable halts the torch.
- **Stages:** `-i only=a,b` runs only those blocks; `-i from=c` resumes from a stage. A failing stage halts the rite.
- A dry run (`▲ torch <name>`) shows every stage without running it.

`spawn-node` and `teardown-node` are the reference examples.
