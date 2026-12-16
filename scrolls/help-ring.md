---
Kind: ring
Name: help
---

# help (Ring)

The ring every `floppies/help/*.md` floppy is filed under on a fresh Portal.
Help topics (`Kind: help`) are what `/help <topic>` reads; they and the
command pages link each other with `[[Name]]`, and backlinks are computed.

```hx
▲ xo impress floppies/scrolls/help-ring.md
▲ xo impress --dir floppies/help --glob '*.md' --ring help
```
