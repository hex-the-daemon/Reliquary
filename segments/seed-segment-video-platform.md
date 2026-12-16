---
Name: seed-segment-video-platform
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

# seed-segment-video-platform

Reseeds the `video-platform` segment and its 29 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `37b8f4fb-3a3c-450c-b058-a54f507b80d8`.

```portal
▲ segment new video-platform video-platform
▲ segment gap add video-platform vp-001 specification 200 Canonical video gem schema. Lock down which gem holds duration (sapphire.duration_ms), dimensions (sapphire.width/height), codec (sapphire.codec), fps (sapphire.fps), bitrate (sapphire.bitrate), poster CID (pearl.poster_cid), transcript CID (pearl.transcript_cid). Today these are implicit and inconsistent across the 3K legacy video Things. Doctrine first, backfill follows.
▲ segment gap add video-platform vp-002 specification 150 Clip as derived Thing. A clip is kind=video with citrine.parent pointing at the source video and sapphire.clip_start_ms / sapphire.clip_end_ms. No byte duplication — clip vessel renders the parent stream with media fragment hints. Enables annotation-style clipping without storage explosion.
▲ segment gap add video-platform vp-003 specification 100 Two ingestion paths one schema. Live witness (stream-capture chip via RTMP) and file ingest (video import) must produce identical Thing shape. Normalize at registration time so downstream (vessel, RAG, mesh) sees one model. Currently only the live path exists end-to-end.
▲ segment gap add video-platform vp-004 specification 250 Video collections as Boxes. sapphire=video-collection Things contain ordered video member references via amethyst.position. Vessel renders as playlist with auto-advance. Enables shows seasons sequences without inventing a new entity type. Reuses existing Box mesh-sync.
▲ segment gap add video-platform vp-005 specification 400 Video texture on dice faces. Spec the THREE.VideoTexture rendering rules: autoplay gated by camera distance and visibility, mute on autoplay, single-active-stream policy to bound GPU bandwidth. Tap a face to enter the vessel. This is how video stops being a 2D escape hatch and becomes native to the world.
▲ segment gap add video-platform vp-006 specification 300 Mesh federation strategy. Video metadata (Thing rows) replicate via existing mesh-sync. Bytes stay on origin node — pearl.cid plus origin DID locate them. /v/:handle resolves cross-node via the box manifest work in tb-002. Avoids replicating GB of video while keeping playback global.
▲ segment gap add video-platform vp-007 specification 150 Privacy and visibility model for video. Define ruby.visibility (public, mesh, private) and how it gates /v/:handle, oembed, AT-publish. Default for live-witness recordings is private until explicitly published. Watermarking and embed allowlist as future extensions of this spec.
▲ segment gap add video-platform vp-008 specification 500 World-state replay vs pixel replay. Pixel replay (existing capture chip output) is one mode. World-state replay re-renders past Thing states from event log into a fresh canvas — scrubbable, navigable, no recording needed. Spec the event-stream sampling that makes this possible.
▲ segment gap add video-platform vp-009 implementation 80 ▲ record and ▲ record stop commands. Wrap stream-capture chip lifecycle from glyph shell — no need to remember Shift+R. Verify --stream sidecar is up first, surface friendly error if not. Stop emits the new Thing UUID so user can immediately ▲ at <id> or share /v/<handle>.
▲ segment gap add video-platform vp-010 implementation 300 ▲ video import command. Two modes: local path (mp4/mov/webm) — copy bytes into managed store, hash to pearl.cid, ffprobe for sapphire.* fields. URL mode — yt-dlp pull, normalize same as local. Both register Thing with kind=video and emit handle.
▲ segment gap add video-platform vp-011 implementation 150 △ video list and △ video play stems. Today both error 'not yet implemented'. list shows recent video Things with poster thumbnails in TUI. play <handle> opens vessel in default browser via system open command.
▲ segment gap add video-platform vp-012 implementation 200 △ video clip command. Args: parent handle, start (seconds or HH:MM:SS), end. Creates child kind=video Thing with citrine.parent + clip_start_ms / clip_end_ms gems. No transcode by default — vessel uses media fragment. Optional --bake flag transcodes to standalone file.
▲ segment gap add video-platform vp-013 implementation 600 Whisper transcription pipeline. Async job pulled by pulse-scheduler — pull video bytes, run whisper.cpp locally (on-device first, no API calls), produce WebVTT, write to pearl.transcript_cid, chunk for Muse RAG ingest. Vessel already serves /v/:handle/subtitles.vtt so this immediately lights up captions.
▲ segment gap add video-platform vp-014 implementation 400 CLIP keyframe embedding pipeline. Extract keyframes via ffmpeg scene detection — embed each via local CLIP — store as topaz.frame_embeddings array. Enables visual search 'find videos where the cube is on screen'. Same job emits chapter cue suggestions from scene boundaries.
▲ segment gap add video-platform vp-015 implementation 50 Audio capture in stream-capture chip. Verify and wire MediaRecorder audio track from the canvas captureStream — currently unclear if audio ships with the RTMP push. Without audio the live-witness recordings are mute which kills demos.
▲ segment gap add video-platform vp-016 implementation 250 Webcam and screen-capture chips. Same WS→RTMP path as canvas capture but sources from getUserMedia (webcam) and getDisplayMedia (screen). Activation glyphs: Shift+W for webcam, Shift+S for screen. Lets presence and walkthroughs be witnessed too, not just the world.
▲ segment gap add video-platform vp-017 implementation 800 Adaptive HLS variant generation in hexos-stream sidecar. Today HLS output is single bitrate. Add a transcode ladder (480p/720p/1080p/4K) and master playlist so vessel can switch quality. Cross-references spectraglyph sgp-001.
▲ segment gap add video-platform vp-018 implementation 200 Pearl.cid byte deduplication. Hash incoming video bytes — if cid already exists, register new Thing pointing at existing backing store instead of duplicating. Critical for the 3K backlog where same source likely got ingested multiple times.
▲ segment gap add video-platform vp-019 implementation 400 3K legacy video Thing backfill. One-shot job: probe each existing kind=video Thing, fill missing sapphire.duration/dims/codec via ffprobe, generate poster if missing (vessel needs it), generate citrine.handle if missing (so /v/:handle works), normalize to vp-001 schema. Idempotent — safe to rerun.
▲ segment gap add video-platform vp-020 implementation 500 Video texture rendering in cosmostack. Implement vp-005 spec — THREE.VideoTexture on cube-cards / dice faces with the visibility/distance/single-active-stream gating. Posters as fallback when video paused. This is what makes a video shelf feel alive.
▲ segment gap add video-platform vp-021 integration 200 Muse RAG over video transcripts. Whisper output (vp-013) chunks land in the same RAG index Muse already searches. Natural-language query 'where did I demo gem-rename' returns video Thing with timestamp jump. The integration is mostly making the chunker tag chunks with parent video CID and start time.
▲ segment gap add video-platform vp-022 integration 150 AT-protocol publish for video Things. ruby.visibility=public Things publish to PDS as app.bsky.feed.post with the existing oembed + AT-embed metadata (already shipped in 440dc95). One command: △ video publish <handle>. Cross-references the broader AT-publish work.
▲ segment gap add video-platform vp-023 integration 100 QR code generator per video handle. △ video qr <handle> emits printable PNG/SVG encoding the /v/:handle shortlink. Used for physical objects pointing at digital videos — exhibition labels, business cards, the sticker on a thing.
▲ segment gap add video-platform vp-024 integration 200 Pulse-scheduler hooks for video maintenance. Nightly: drain Whisper transcribe queue, regenerate missing posters, refresh keyframe embeddings for newly-added videos. Weekly: detect orphaned byte stores (Thing deleted but bytes lingering), report disk usage trend.
▲ segment gap add video-platform vp-025 integration 100 Hexocampus full coverage check. kind=video already listed in hexocampus/mod.rs:341 — verify all standard Thing query paths (xo sift, △ search once implemented, mesh fanout) actually surface video Things. Add integration test that creates a video Thing and asserts it appears in every search surface.
▲ segment gap add video-platform vp-026 integration 80 Live witness die appearance. When ▲ record starts, a recording-die appears on the slab in real time, growing/pulsing as bytes accumulate. On stop it settles into the world as the new video Thing. Recording is visible as a Thing in flight, not a hidden background process.
▲ segment gap add video-platform vp-027 documentation 400 video-platform ring document. Crown-frontmatter markdown covering: capture chip activation, ▲ record / △ video commands, gem schema reference (vp-001), vessel routes (/v/:handle, oembed, subtitles, poster), mesh strategy (vp-006), privacy model (vp-007). One canonical document a future contributor reads to understand all of video.
▲ segment gap add video-platform vp-028 documentation 60 Glyph shell help entries for ▲ record and △ video subcommands. Today both stems error with 'not yet implemented' — replace with help text once vp-009 / vp-011 / vp-012 land. Discoverability matters more than features for half-built systems.
▲ segment gap add video-platform vp-029 documentation 80 stream-capture chip operator guide. Quick doc: Shift+R activation, requires --stream sidecar running (RTMP :1935), WebSocket relay path, typical pitfalls (microphone permission, GPU saturation on 4K canvas). Lives next to chip source so it stays in sync.
```
