---
Name: veil-map
Kind: secret-ref
Body:
  title: The veil map — which real values never leave the hearth, and their stand-ins
  body: |
    A pointer, not a secret. The map itself is in ~/.hexcraft/secrets/veil-map on each
    hearth that extracts relics (chmod 600), or in HEXCRAFT_VEIL_MAP, which wins. Portal
    reads it with db::hearth::secret(). Never put its lines in this Thing, a floppy, or git.
Mark:
  file: ~/.hexcraft/secrets/veil-map
  env: HEXCRAFT_VEIL_MAP
  used_by:
  - ▼ extract chip
  - Reliquary-Veiled/veil.py
  scope: real machine paths, network addresses and remotes → public stand-ins, one pair per line (real<TAB>stand-in); any other Tailscale address (100.64.0.0/10) becomes 100.64.0.9
  pattern: hearth-key   # same as ~/.hexcraft/secrets/cloudflare-api
Access:
  visibility: private
---

# The veil map

When `▼ extract` meets a page holding a real value, it writes the real page to the private
Reliquary-Veiled and its public twin — every real value swapped for its stand-in — to the
Reliquary, and refuses the twin if a real value survives. This map says what is real.

Set it once per hearth, one pair per tab-separated line (`#` starts a comment):

    mkdir -p ~/.hexcraft/secrets && chmod 700 ~/.hexcraft/secrets
    $EDITOR ~/.hexcraft/secrets/veil-map && chmod 600 ~/.hexcraft/secrets/veil-map

A file readable by group or others is refused.
