---
Name: gateway-grimoire
Kind: chip
Body:
  title: Grimoire gateway page for grimoire.hexcraft.dev
Mark:
  category: gateway
  content_type: text/html
  type: raw_html
Time:
  edited: 1797126160
Access:
  visibility: public
Link:
  summoner: forge
---

# gateway-grimoire

The exact body served at `/init/chips/gateway-grimoire.html`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="hexcraft-identity" content="gateway-grimoire-v2-portal-hexlet.local">
  <title>The Grimoire — HEXCRAFT</title>
  <link rel="stylesheet" href="https://use.typekit.net/emk4feu.css">
  <link rel="stylesheet" href="https://unpkg.com/@phosphor-icons/web@2.1.1/src/fill/style.css">
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: var(--font-family-body, 'hanken-grotesk', sans-serif);
      background: linear-gradient(135deg, var(--swatch-grey-2, #0a0a0a), var(--color-020_11-0_031-144_3, #0d1a0d));
      color: var(--swatch-grey-10, #e8e8e8);
      min-height: 100vh;
      padding: var(--space-12, 3rem) var(--space-4, 1rem);
    }
    .container { max-width: 700px; margin: 0 auto; }
    .header { text-align: center; margin-bottom: var(--space-12, 3rem); }
    .glyph { font-size: var(--font-size-4xl, 3rem); margin-bottom: var(--space-4, 1rem); opacity: 0.7; color: var(--swatch-accent-green, #4caf50); }
    h1 { font-family: var(--font-family-display, 'dazzle-unicase', sans-serif); font-size: var(--font-size-2xl, 2rem); color: var(--swatch-accent-green, #4caf50); margin-bottom: var(--space-2, 0.5rem); }
    .subtitle { color: var(--color-050_32-0_043-144_9, #556b55); font-size: var(--font-size-label, 0.9rem); line-height: 1.6; max-width: 480px; margin: 0 auto var(--space-6, 1.5rem); }
    .back-link { color: var(--swatch-accent-green, #4caf50); text-decoration: none; font-size: var(--font-size-sm, 0.8rem); opacity: 0.7; }
    .back-link:hover { opacity: 1; }
    .section { margin-bottom: var(--space-10, 2.5rem); }
    .section-title { color: var(--swatch-accent-green, #4caf50); font-size: var(--font-size-caption, 0.75rem); text-transform: uppercase; letter-spacing: var(--tracking-wider, 0.1em); margin-bottom: var(--space-4, 1rem); padding-bottom: var(--space-1-5, 0.4rem); border-bottom: var(--border-thin, 1px) solid var(--swatch-accent-green-deep, #1a2a1a); }
    .item {
      background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 2%, transparent);
      border: var(--border-thin, 1px) solid var(--swatch-accent-green-deep, #1a2a1a);
      border-radius: var(--radius-lg, 8px);
      padding: var(--space-5, 1.25rem);
      margin-bottom: var(--space-3, 0.75rem);
      transition: border-color var(--duration-normal, 0.2s);
    }
    .item:hover { border-color: var(--color-037_48-0_066-144_1, #2a4a2a); }
    .item-name { color: var(--color-082_92-0_083-145_8, #a5d6a7); font-size: var(--font-size-md, 0.95rem); margin-bottom: var(--space-1-5, 0.35rem); }
    .item-body { color: var(--color-054_56-0_061-144_7, #5a7a5a); font-size: var(--font-size-sm, 0.82rem); line-height: 1.55; }
    .loading { color: var(--color-043_33-0_064-144_4, #3a5a3a); text-align: center; padding: var(--space-12, 3rem); }
    .empty { color: var(--color-043_33-0_064-144_4, #3a5a3a); text-align: center; padding: var(--space-8, 2rem); font-style: italic; }
    .domain-info { text-align: center; color: var(--swatch-accent-green-deep, #1a2a1a); font-size: var(--font-size-caption, 0.7rem); margin-top: var(--space-12, 3rem); }
  </style>
</head>
<body>
  <div class="container">
    <div class="header">
      <div class="glyph"><i class="ph-fill ph-books"></i></div>
      <h1>The Grimoire</h1>
      <p class="subtitle">The sacred prologue of HEXCRAFT — living mythos, architecture, and divine intent.</p>
      <a class="back-link" href="https://hexcraft.dev">← hexcraft.dev</a>
    </div>
    <div id="content"><div class="loading">loading grimoire...</div></div>
    <div class="domain-info">grimoire.hexcraft.dev</div>
  </div>
  <script>
    (function() {
      const TYPE_LABELS = {
        relic: 'Relics',
        scroll: 'Scrolls',
        chronicle: 'Chronicles',
        shrine: 'Shrines',
      };

      fetch('/api/grimoire/public')
        .then(r => r.ok ? r.json() : null)
        .catch(() => null)
        .then(data => {
          const el = document.getElementById('content');
          if (!data || !data.items || data.items.length === 0) {
            el.innerHTML = '<div class="empty">The grimoire is being transcribed…</div>';
            return;
          }

          // Group by type
          const groups = {};
          for (const item of data.items) {
            const t = item.type || 'other';
            if (!groups[t]) groups[t] = [];
            groups[t].push(item);
          }

          let html = '';
          const typeOrder = ['relic', 'scroll', 'chronicle', 'shrine', 'other'];
          for (const type of typeOrder) {
            if (!groups[type] || groups[type].length === 0) continue;
            const label = TYPE_LABELS[type] || capitalize(type);
            html += '<div class="section">';
            html += '<div class="section-title">' + esc(label) + '</div>';
            for (const item of groups[type]) {
              html += '<div class="item">';
              html += '<div class="item-name">' + esc(item.name || '—') + '</div>';
              if (item.body) {
                const preview = item.body.length > 220 ? item.body.substring(0, 220) + '…' : item.body;
                html += '<div class="item-body">' + esc(preview) + '</div>';
              }
              html += '</div>';
            }
            html += '</div>';
          }
          el.innerHTML = html;
        });

      function esc(s) {
        const d = document.createElement('div');
        d.textContent = String(s || '');
        return d.innerHTML;
      }
      function capitalize(s) {
        return s.charAt(0).toUpperCase() + s.slice(1) + 's';
      }
    })();
  </script>
</body>
</html>
```
