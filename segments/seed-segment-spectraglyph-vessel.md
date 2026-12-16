---
Name: seed-segment-spectraglyph-vessel
Kind: torch
Loc:
  world:
  - all
Access:
  visibility: public
Link:
  amulet:
  - 0b67eea6-7b9d-4cfa-8dda-7e80a4332b30
Mark:
  rerun: duplicates
  rerun_note: "▲ segment new / gap add do not check for existing — a second run creates a duplicate segment and every gap again (verified on vacuum Day 00543). Ignite once per instance."
---

# seed-segment-spectraglyph-vessel

Reseeds the `spectraglyph-vessel` segment and its 32 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `d2aa2357-8344-4e0a-bb42-d3d7a2ecbfcf`.

```portal
▲ segment new spectraglyph-vessel spectraglyph-vessel
▲ segment gap add spectraglyph-vessel glyph-query-injection implementation 40 "Elemental glyph-state cycling in ForgeEditor: add air/fire/earth/None state mirroring App::cycle_elemental_state, bind Ctrl+S to cycle while forge_editor active, fire-state key resolves current line as Portal query via shell-out and inserts result. Additive to pty-pump-wiring, not a replacement - if PTY ships, same concept ports via send_key."
▲ segment gap add spectraglyph-vessel handle-backfill specification 10 SQL backfill: derive citrine.handle from pearl.title or onyx for all existing video Things missing it.
▲ segment gap add spectraglyph-vessel handle-backfill-run integration 5 Run SQL handle backfill against all existing video Things and verify all have citrine.handle.
▲ segment gap add spectraglyph-vessel handle-derivation specification 30 Derive citrine.handle from pearl.title at xo impress time — lowercase, spaces to hyphens, strip non-alphanumeric. Store on video Things.
▲ segment gap add spectraglyph-vessel handle-impress implementation 50 Wire citrine.handle derivation into impress_video_file — generate at import. Also expose as xo set-handle command for manual override.
▲ segment gap add spectraglyph-vessel lyric-seek implementation 120 Lyric-seek panel — parse VTT cues in JS, render as scrolling lines, highlight active cue during playback, click line seeks video to that timestamp.
▲ segment gap add spectraglyph-vessel lyric-seek-test integration 10 Import a real .vtt file, open the vessel, confirm cue highlighting and seek-on-click both work end to end.
▲ segment gap add spectraglyph-vessel pty-pump-wiring implementation 80 "Wire DaemonTypewriter into the live loop: spawn on entering scroll/torch/fid edit, pump send_key/read_output each tick, render via ScreenBuffer, detect :wq and write back to pearl.body. Currently dead scaffolding never spawned or driven in src/."
▲ segment gap add spectraglyph-vessel route-cid-vessel implementation 40 Upgrade GET /cid/:hash — detect video Things, serve vessel HTML page. Add ?raw param to preserve existing JSON behavior for API consumers.
▲ segment gap add spectraglyph-vessel route-v-handle implementation 30 New route GET /v/:handle — lookup by citrine.handle, serve same vessel HTML. 404 with friendly page if handle not found.
▲ segment gap add spectraglyph-vessel subtitle-import implementation 80 xo impress support for .vtt/.srt files — parse, convert srt to vtt, store at citrine.vtt_path, link to parent video via diamond.video.
▲ segment gap add spectraglyph-vessel subtitle-serve implementation 20 GET /v/:handle/subtitles.vtt and GET /video/:id/subtitles.vtt — serve the linked VTT file with correct Content-Type text/vtt.
▲ segment gap add spectraglyph-vessel subtitle-storage specification 20 Spec how subtitles are stored — WebVTT (.vtt) file at citrine.vtt_path, raw text in pearl.subtitles, or both. Decide at upload time.
▲ segment gap add spectraglyph-vessel sv-001 specification 20 citrine.handle derivation spec — define the algorithm: lowercase pearl.title, collapse runs of non-alphanumeric chars to single hyphens, strip leading and trailing hyphens, max 80 chars, store at citrine.handle on impress
▲ segment gap add spectraglyph-vessel sv-002 specification 30 /cid/:hash HTML vessel spec — when the Thing at that CID has citrine.content_type=video, serve an HTML page (not raw JSON). Add ?raw param to return JSON. Page includes video player, title, description, subtitle track link if citrine.vtt_path is set
▲ segment gap add spectraglyph-vessel sv-003 specification 20 /v/:handle route spec — lookup Thing by citrine.handle exact match, resolve to same HTML vessel as /cid/:hash. 404 if not found or not a video Thing. canonical URL in HTML head points to /cid/:hash for SEO stability
▲ segment gap add spectraglyph-vessel sv-004 specification 40 WebVTT subtitle import spec — at xo impress time, if a .vtt or .srt sidecar file exists alongside the video, convert .srt to .vtt, store the vtt file to disk, set citrine.vtt_path on the Thing. Define the sidecar detection convention
▲ segment gap add spectraglyph-vessel sv-005 specification 30 Lyric-seek UI spec — Apple Music-style subtitle panel in the vessel HTML: parse VTT cues, scroll active cue into view, click any cue line to seek video to that timestamp. Panel scrolls independently of the video player
▲ segment gap add spectraglyph-vessel sv-006 implementation 80 citrine.handle derivation at xo impress — add handle generation to the impress pipeline. After title is set, compute handle from algorithm in sv-001, write to citrine.handle if not already set (never overwrite intentional handles)
▲ segment gap add spectraglyph-vessel sv-007 implementation 120 /cid/:hash HTML vessel in at_routes.rs — modify api_cid_lookup to detect video Things, render HTML template with embedded video player. Pull title from pearl.title, stream URL from /video/:document_id, subtitle src from /v/:handle/subtitles.vtt if vtt_path set
▲ segment gap add spectraglyph-vessel sv-008 implementation 60 /v/:handle route in at_routes.rs — add route handler that queries things by citrine.handle exact match, then delegates to the same HTML render path as sv-007
▲ segment gap add spectraglyph-vessel sv-009 implementation 100 WebVTT and SRT parser — at impress time, detect sidecar subtitle file, parse SRT to WebVTT format, write .vtt file to storage path, set citrine.vtt_path. SRT parser handles timestamps HH:MM:SS,mmm --> HH:MM:SS.mmm conversion
▲ segment gap add spectraglyph-vessel sv-010 implementation 200 Lyric-seek JS panel — vessel HTML JavaScript: fetch vtt_path, parse cue timestamps and text, render scrolling cue list, requestAnimationFrame loop highlights active cue, click handler seeks video. No framework dependencies
▲ segment gap add spectraglyph-vessel sv-011 implementation 30 /v/:handle/subtitles.vtt route — serve the VTT file at citrine.vtt_path as text/vtt with proper CORS headers so the HTML5 track element can load it cross-origin
▲ segment gap add spectraglyph-vessel sv-012 documentation 20 URL architecture doc — document the three URL types: /cid/:hash (permanent content-addressed), /v/:handle (semantic intentional), pearl.cid (current version pointer). Document the version flip workflow and rollback semantics
▲ segment gap add spectraglyph-vessel sv-013 integration 40 End-to-end video vessel test — import an actual video Thing via xo impress with a sidecar .srt file, verify citrine.handle generated, verify /v/:handle loads HTML vessel, verify subtitle track loads and lyric-seek panel works in browser
▲ segment gap add spectraglyph-vessel sv-014 integration 20 Backfill citrine.handle for existing video Things — SQL or xo command to derive and set citrine.handle for all video Things that have pearl.title but no citrine.handle
▲ segment gap add spectraglyph-vessel thing-lens specification 10 "Morphing /thing/ Thing lens (at_routes.rs:1088 serve_dynamic_root + world-feed.js). Host-aware, renders IN the host's existing shell (world-feed/being), never a page takeover. /thing/=all, /thing/<facet>/=facet query (video/pixels/3D/2D), /thing/<facet>/<uuid>=single Thing opened in-place. Facets coexist on a Thing (video carries subtitle text; gnosis entry carries hires images/video); lens orders facets by emphasis DECLARED as a gem on the sapphire=world Thing (not hardcoded). Keep bare /video/:id as raw/embeddable. See Thing-Lens.00382 + Impress-To-Feed.00382 scrolls (orient ring)."
▲ segment gap add spectraglyph-vessel vessel-docs documentation 20 Document citrine.handle convention, /v/ route, and subtitle linking pattern in Portal gem canon.
▲ segment gap add spectraglyph-vessel vessel-html specification 60 Design the video vessel HTML page — title, description, video player, subtitle track, and lyric-seek panel. No framework, plain DOM.
▲ segment gap add spectraglyph-vessel vessel-test integration 10 Test /cid/:hash and /v/:handle round-trip for a real video Thing. Confirm ?raw still returns JSON for API consumers.
▲ segment gap add spectraglyph-vessel vessel-typewriter specification 1 'Add --vessel typewriter to Portal daemon mode: routes AI Muse composition sessions to daemon-typewriter persona context, distinct from general daemon execution. Enables hx --daemon --vessel typewriter to signal Muse writing instrument alongside TUI. Connects forge/vim.rs DaemonTypewriter and Masks/daemon-typewriter/CLAUDE.md. Blocks: AI-driven Torch/Scroll/FID composition via daemon socket.'
```
