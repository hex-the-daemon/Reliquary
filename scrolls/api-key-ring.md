---
Kind: ring
Name: api-key
Body:
  title: "API key reference — stores the env variable name and service info, NOT the actual key"
Mark:
  order_by: time
  gem_schema:
    - { label: "Key Name", gem_type: Name, required: true }
    - { label: "Env Variable Name", gem_type: Body, required: true }
    - { label: "Service Config", gem_type: Mark, required: false }
Access:
  visibility: private
---

# api-key (Ring)

Where `△ key` looks. Each member is a **reference** to an API key: its Name,
the environment variable that holds it (`Body.title`), and service details
in `Mark` (e.g. `env_file`). The key itself stays in that `.env` file — never
in a Thing. `△ key get <name>` only checks that the variable is set.

Genesis: Day 00545 — the command audit found fresh Portals (Ymir) had no
`api-key` ring, so `△ key` failed there. Bring-up now impresses this page.

```hx
▲ xo impress floppies/scrolls/api-key-ring.md
△ key
```
