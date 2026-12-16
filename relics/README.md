# Relics

A **relic** is one page that holds several Things: its own frontmatter is
one Thing (a help topic), and each ` ```thing ` block is another (its
commands), placed where the prose explains it. Impressing the relic
upserts every one of them and links them both ways automatically — no
"see also" lines to keep in sync. Prose `[[links]]` still work; code is
never read for links.

```hx
▲ xo impress floppies/relics/xo.md          # the topic + its 3 commands
▼ extract relic xo floppies/relics/         # the same file back, from any node
```

A Thing lives in exactly one relic; other pages `[[link]]` to it.
