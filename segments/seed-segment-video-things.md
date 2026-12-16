---
Name: seed-segment-video-things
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

# seed-segment-video-things

Reseeds the `video-things` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `af9f183c-e6d9-4b90-a43e-3185c8ea522f`.

```portal
▲ segment new video-things video-things
▲ segment gap add video-things vt-001 implementation 40 Video impress — ▲ xo impress for video files mp4/mov/mkv/webm. Creates sapphire=video Thing with citrine.path. Extracts metadata via ffprobe into topaz and ruby. Pearl.title from filename or embedded title tag.
▲ segment gap add video-things vt-002 implementation 30 Ring-as-directory — import maps directory structure to rings. Export reverses: recreates directory tree from ring membership. Ring context decides if it means folder or tag.
▲ segment gap add video-things vt-003 integration 25 HLS bridge — streaming binary reads citrine.path from video Things, serves HLS on demand. API endpoint /api/stream/:id returns manifest.
▲ segment gap add video-things vt-004 implementation 35 Video player chip — init-video-player chip renders HLS.js player on Being pages. Thumbnail grid, click to play inline. Reusable in any world.
▲ segment gap add video-things vt-005 integration 15 Video AT Protocol — video Things federate as dev.hexcraft.video records. Metadata only, not the file. Discoverable via PDS.
▲ segment gap add video-things vt-006 implementation 30 Rich metadata extraction — ffprobe parses into gems: topaz (duration, width, height, fps, bitrate, filesize, audio_channels), ruby (codecs, container, color_space, hdr, subtitles), emerald (created_at, encoded_date), pearl (title, description from tags). Chapter markers as obsidian.chapters.
```
