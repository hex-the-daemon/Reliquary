---
Name: login-flow
Kind: scroll
Body:
  title: "Logging in — fingerprints, sessions, Travelers, and every door into a Portal"
Mark:
  segment: token-hardening
  gap: th-007
  status: current
---
# Logging in

**Day 00556.** How a Being proves who it is to a Portal, through each door, and what never
leaves the browser.

## The three things involved

| | What it is | Lifetime | Where it lives |
|---|---|---|---|
| **Fingerprint** | 64 hex characters. *The* secret: whoever has it is that Being | until rotated | a private `fingerprint` Thing linked to the Being |
| **Session token** | `scrd_…`, handed out in exchange for a fingerprint | 24 h, renewed each time it's used | a `session` Thing; in the browser, the `hex_session` cookie (30 days) |
| **Traveler** | an anonymous Being (`Traveler_xxxx`, witness crown) with its own `scrd_trav_…` session | ephemeral | made automatically when a browser connects without a valid session |

A fingerprint is typed once, swapped for a session, and then forgotten. Everything after that
runs on the session. **A fingerprint never travels over `/hx` and never lands in command
history** — Portal masks anything shaped like one (and any `scrd_` token) before it writes
history, keeping only the last 4 characters.

## On the web (Runeboard)

Type into the Runeboard composer:

```
/login <fingerprint>
```

That line is **handled in the browser** and never sent to Portal as a command:

1. The composer catches `/login` before the glyph prefix is applied. The echo shows the
   fingerprint masked (`/login ••••1a2b`).
2. The browser posts the fingerprint to `POST /api/aware/login` — the one place it is sent.
3. Portal answers with a session token and the Being's name.
4. The browser stores the session in the `hex_session` cookie, scoped to the base domain, so it
   carries across subdomains (`hex.`, `portal.`, …).
5. Both sockets — the Runeboard's `/hx` and the terminal chip's — reconnect, and the server now
   reads the cookie and knows who you are. Interactions are then recorded as you, not as a
   Traveler.

`▼ being aware <fingerprint>` does the same thing (the older glyph form — earth is auth).

**Logging out:** `/logout`. The tab is marked logged-out, so a leftover cookie won't sign you
back in on reload. The session is ended server-side (`DELETE /api/aware/logout`), the cookie
is cleared, and the sockets reconnect as a fresh Traveler. Only an explicit `/login` clears
the logged-out mark.

## Without logging in

Every visitor without a session becomes a **Traveler**. The `/hx` connection makes one and
the server hands back its cookie. Portal's feed shows an `arrival` for it (`Mark.bot` says
whether the user agent looks automated). Clicks, keys and scrolls are recorded as
`interaction` Things for that Traveler by `capture.js`. The user agent stays on the
Traveler, which is private.

## The other doors

| Door | How | Notes |
|---|---|---|
| **Terminal chip** (web) | `/login <fingerprint>`, `/logout`, `/token` | the same exchange, in the browser |
| **Forge app** | `/login`, `/token`, `/logout` | vessel commands, handled in the app, not sent to Portal |
| **`hx` on the node** | the local socket `~/.hexcraft/portal-<db>.sock` | trusts the machine it runs on — no fingerprint |
| **MCP / daemon** | `▲ daemon auth <name>` → a `scrd_dmn_…` token, used as `Authorization: Bearer` | 24 h; run again to renew, then reconnect |
| **`being aware <token>`** | an existing **session token**, over `/hx` | Portal refuses raw fingerprints here |
| **HTTP API** | the `hex_session` cookie, or a Bearer token | e.g. `POST /api/things/ingest` needs a real session |

## Rotating a fingerprint

Rotate when a fingerprint has been typed somewhere it shouldn't have been: a chat, a
terminal, a shared screen, a command that went to the server.

1. `GET /api/aware/generate-fingerprint` returns a fresh one. Keep it somewhere safe first.
2. `POST /api/aware/rotate` with
   `{"current_fingerprint": "…", "new_fingerprint": "…", "revocation_reason": "…"}`.
   The old fingerprint stops working and its sessions end.
3. Log in again with the new one.

Send the body from a file or stdin (`curl --data @rotate.json`), never inline on a command
line — shell history keeps command lines.

## What can go wrong

- **"Authentication failed: not_found"** — that fingerprint belongs to no Being on this
  node. Fingerprints are per node; a fresh node needs the Being made there.
- **Logged in, but the page still shows a Traveler** — the cookie was set for another domain,
  or the tab is marked logged-out. Run `/login` again in that tab.
- **MCP tools say "Insufficient privilege"** — the daemon token has expired (24 h). Run
  `▲ daemon auth <name>` and reconnect MCP.
- **`/login` typed somewhere that isn't the Runeboard or terminal** — it may have reached a
  server. Rotate.

## History

Before Day 00556 the Runeboard composer only caught `being aware <fingerprint>`. A plain
`/login <fingerprint>` went to Portal as an ordinary command, failed, and was stored in
command history in full. The same happened to `being aware scrd_…` tokens. Portal now masks
credentials before writing history, the composer handles `/login` and `/logout` itself, and
existing history rows were scrubbed on every node.
