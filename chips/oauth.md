---
Name: oauth
Kind: chip
Body:
  title: oauth
Mark:
  category: init
  content_type: text/css
  type: css
Loc:
  realm: portal
  world:
  - all
Time:
  edited: 1797126167
  sacred-day: 389
Access:
  visibility: public
Link:
  summoner: portal
---

# oauth

The exact body served at `/init/chips/oauth.css`.

```css
*{margin:0;padding:0;box-sizing:border-box}
body{background:var(--bg);color:var(--text);font-family:var(--font-family-system-mono, 'SF Mono',SFMono-Regular,Menlo,monospace);display:flex;justify-content:center;align-items:center;height:100vh}
.card{background:var(--surface);border:var(--border-thin, 1px) solid var(--border);border-radius:var(--radius-xl,12px);padding:var(--space-10, 2.5rem);max-width:560px;width:90%;text-align:center;box-shadow:0 4px 24px rgba(112,112,112,0.2) /* token: art */}
.glyph{font-size:var(--font-size-3xl, 2.5rem);margin-bottom:var(--space-2, 0.5rem)}
h1{color:var(--border);font-size:var(--font-size-lg, 1.2rem);margin-bottom:var(--space-4, 1rem);font-weight:var(--font-weight-normal, 400)}
.client{color:var(--accent);font-weight:var(--font-weight-semibold, 600);font-size:var(--font-size-md, 1.1rem)}
.scope{color:var(--link);font-size:var(--font-size-label, 0.85rem);margin:var(--space-4, 1rem) 0;padding:var(--space-2, 0.5rem);background:color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 10%, transparent);border-radius:var(--radius-sm,4px)}
.actions{margin-top:var(--space-6, 1.5rem);display:flex;gap:var(--space-4, 1rem);justify-content:center}
button{padding:var(--space-2-5, 10px) var(--space-6, 28px);border-radius:var(--radius-md,6px);font-family:inherit;font-size:var(--font-size-label, 0.9rem);cursor:pointer;border:none;transition:opacity var(--duration-normal, 0.2s)}
.approve{background:var(--border);color:var(--swatch-grey-11, #fff)}
.approve:hover{opacity:0.85}
.deny{background:transparent;border:var(--border-thin, 1px) solid var(--swatch-chrome-border);color:var(--muted)}
.deny:hover{border-color:var(--muted);color:var(--swatch-chrome-text)}
.ok{color:var(--swatch-chrome-success);font-size:var(--font-size-md, 0.95rem);margin-bottom:var(--space-6, 1.5rem)}
.remote{background:var(--swatch-chrome-deep-bg);border:var(--border-thin, 1px) solid var(--swatch-chrome-border);border-radius:var(--radius-md,6px);padding:var(--space-4, 1rem);text-align:left;margin:var(--space-4, 1rem) 0;font-size:var(--font-size-caption, 0.75rem);word-break:break-all;color:var(--link);position:relative;cursor:pointer}
.remote:hover{border-color:var(--link)}
.label{color:var(--muted);font-size:var(--font-size-sm, 0.8rem);margin-bottom:var(--space-2, 0.5rem);text-align:left}
.note{color:var(--muted);font-size:var(--font-size-caption, 0.75rem);margin-top:var(--space-4, 1rem)}
.copied{position:absolute;top:0.5rem;right:0.5rem;color:var(--swatch-chrome-success);font-size:var(--font-size-caption, 0.7rem);opacity:0;transition:opacity var(--duration-slow, 0.3s)}
```
