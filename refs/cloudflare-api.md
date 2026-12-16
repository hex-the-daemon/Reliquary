---
Name: cloudflare-api
Kind: secret-ref
Body:
  title: Cloudflare API token — where it lives, never what it is
  body: |
    A pointer, not a secret. The token itself is in ~/.hexcraft/secrets/cloudflare-api
    on each hearth that needs it (chmod 600), or in the daemon's CLOUDFLARE_API_KEY
    environment variable, which wins. Portal reads it with db::hearth::secret().
    Never put the value in this Thing, a floppy, or git.
Mark:
  file: ~/.hexcraft/secrets/cloudflare-api
  env: CLOUDFLARE_API_KEY
  used_by:
  - ▲ mesh dns-discover
  - ▲ mesh dns-create
  - △ mesh dns-sync
  scope: Cloudflare API token with Zone → DNS → Edit on the mesh zones (hexcraft.dev, hexperiment.dev, …)
  pattern: hearth-key   # same as ~/.hexcraft/hearth/<node>.key and ~/.hexcraft/beings/<id>.key
Access:
  visibility: private
---

# Cloudflare API token

Set it once per hearth (paste from the Cloudflare dashboard, never echo it):

    mkdir -p ~/.hexcraft/secrets && chmod 700 ~/.hexcraft/secrets
    pbpaste > ~/.hexcraft/secrets/cloudflare-api && chmod 600 ~/.hexcraft/secrets/cloudflare-api

A file readable by group or others is refused.
