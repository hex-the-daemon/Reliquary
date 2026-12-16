---
Name: seed-segment-video-vessel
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

# seed-segment-video-vessel

Reseeds the `video-vessel` segment and its 8 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `cea9a8c8-e4f2-4263-ae04-6faaf31e17a9`.

```portal
▲ segment new video-vessel video-vessel
▲ segment gap add video-vessel vv-001 specification 30 "Embed contract. OG: og:type=video.other, og:title, og:description, og:image (poster URL), og:image:width/height, og:video (canonical /v/<handle>), og:video:type=video/mp4, og:video:width/height, og:video:duration. Twitter: twitter:card=player, twitter:title, twitter:description, twitter:image, twitter:player=/v/<handle>, twitter:player:width/height. oembed at /v/<handle>/oembed.json: type=video, version=1.0, title, author_name (Being onyx), html (iframe), width, height, thumbnail_url. HTML head adds <link rel=alternate type=application/json+oembed href=/v/<handle>/oembed.json>."
▲ segment gap add video-vessel vv-002 implementation 80 "Thumbnail extraction in impress_video_file (commands/hexocampus.rs). After ffprobe metadata pass, run: ffmpeg -ss <duration*0.25> -i <path> -frames:v 1 -q:v 2 <poster_dir>/<doc_id>.jpg. poster_dir from config chip 'video_poster_dir' (default ~/.hexos/posters), created if missing. On success, gem_values[Loc][poster_path]=<written_path>. On failure, log warning, continue without poster."
▲ segment gap add video-vessel vv-003 implementation 40 "GET /v/<handle>/poster.jpg route in server/at_routes.rs. Resolve handle to Thing, read Loc.poster_path, serve as image/jpeg with cache headers (Cache-Control: public, max-age=31536000, immutable — poster is content-addressed by doc_id). 404 if no poster."
▲ segment gap add video-vessel vv-004 implementation 60 "Update render_video_vessel: emit OG/Twitter meta tags from gem_values + handle. Helper fn build_video_embed_meta(gv, handle, host). Inject into <head> alongside existing canonical link. Twitter player iframe = /v/<handle>?embed=1 (the existing vessel rendered without lyric panel/footer chrome)."
▲ segment gap add video-vessel vv-005 implementation 50 "GET /v/<handle>/oembed.json route. Returns oembed JSON per vv-001 contract. Content-Type: application/json+oembed."
▲ segment gap add video-vessel vv-006 integration 40 "Integration check: paste /v/<handle> into a draft Bluesky post and verify card renders (manual). Automated: curl /v/<handle>, grep for og:image / og:video / twitter:player, assert poster.jpg returns 200 with image/jpeg, assert oembed.json parses + has html field."
▲ segment gap add video-vessel vv-007 documentation 20 "Brief section in GEMS.md or new VIDEO.md noting the embed contract for downstream consumers."
▲ segment gap add video-vessel vv-standalone-note documentation 1 ARCHITECTURE NOTE (pointer): streaming is a STANDALONE crate — hexos-stream (RTMP ingest :1935 → HLS :8443, own clap binary), NOT embedded in Portal. Portal was built WITHOUT --features stream, so its --stream flag is a vestigial no-op. Runs as its own pm2 app. The video FIDs can read as if streaming is in-Portal; it isn't. Full detail in CLAUDE.md → Portal Boot (hexlet). Edge ingest still needs TCP :1935 forwarded (RTMP ≠ HTTP).
```
