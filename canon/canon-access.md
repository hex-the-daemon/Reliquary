---
Kind: scroll
Name: canon-access
Body:
  title: "Who can see a Thing"
Mark:
  corpus:
  - muse
  canon: true
Data:
  tier: 1
Access:
  visibility: authenticated
---
# Who can see a Thing

**Nothing is visible by default.** A Thing with no visibility set is private. A viewer can see a Thing when any of these holds:

- `Access.visibility` is **public** (everyone) or **authenticated** (anyone logged in);
- its amulet carries the **witness crown** (everyone) or the **viewer's crown** (that viewer, even if private);
- the viewer **owns** it, or is the **system** or the **architect**.

One rule, `can_see`, is used by the database, the Rust routes and `/api/things` alike. Credential Kinds (daemons, sessions, fingerprints) are never listed. Entombed Things are left out of lists too.
