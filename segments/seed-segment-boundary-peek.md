---
Name: seed-segment-boundary-peek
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

# seed-segment-boundary-peek

Reseeds the `boundary-peek` segment and its 9 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `6606a542-5d23-4fbe-b5db-07ce7bc75691`.

```portal
▲ segment new boundary-peek boundary-peek
▲ segment gap add boundary-peek bp-001 specification 1 "peek-core — ▲ peek <path>: file identity, Spotlight metadata via mdls (codec, duration, resolution, content type, creation date), Portal state check (already impressed? hash match? stale path?), capability report showing which impress path would be taken and what gems would be derived"
▲ segment gap add boundary-peek bp-002 specification 2 "macos-tags — Read kMDItemUserTags via mdls at peek time, decode binary plist, surface as proposed ruby values. Tag strings map to ruby classification. Shown in peek output as proposed gem assignments before any impress occurs"
▲ segment gap add boundary-peek bp-003 specification 3 "directory-identity — Directory gets a UUID-stable Thing on first peek (kind=directory). Identity is NOT path-based. Path stored as citrine.path gem and updated if directory moves. Manifest hash = SHA256 of sorted (relative_path, file_size, mtime) entries — captures shape changes without reading file content"
▲ segment gap add boundary-peek bp-004 specification 4 "peek-as-thing — Every peek invocation persists as kind=peek Thing linked to its subject (file or directory Thing). Records: path, manifest hash, macOS metadata snapshot, Portal state at that moment, derived capabilities. Builds automatic timeline of any watched path"
▲ segment gap add boundary-peek bp-005 specification 5 "peek-delta — Diff between consecutive peek Things for the same subject. Computes: files added, removed, renamed, modified (size or mtime changed). For already-impressed files, delta entries include their Thing IDs. Delta stored on the peek Thing itself as topaz measurements"
▲ segment gap add boundary-peek bp-006 specification 6 "tag-mirror — Bidirectional sync between ruby gem values and macOS Finder tags. Inbound: Finder tags flow in on peek or impress as ruby values. Outbound: ruby mutations on a Thing with a file_path write back to xattr via binary plist encoding. Event-driven at mutation points, not continuous polling"
▲ segment gap add boundary-peek bp-007 specification 7 "peek-impress — ▲ peek <path> --impress shortcut: runs full peek then immediately impresses using peek-derived metadata (skips re-deriving). impress gains --from-peek <peek-id> flag to consume a prior peek Thing directly. macOS tags and manifest hash flow through as first-class gem data"
▲ segment gap add boundary-peek bp-008 specification 3 "directory-set — kind=directory-set Thing groups named directory Things via obsidian links. onyx is the set name (e.g. hexcraft-root). Members are independent kind=directory Things. Peek and impress accept a set name as shorthand for the full member list. Operates on whole set or any individual member. New members can be added without touching siblings."
▲ segment gap add boundary-peek bp-009 specification 3 "directory-template — kind=directory-template Thing defines expected structure: ruby.archetype names the pattern (e.g. sacred-threshold), emerald.expects lists file patterns, emerald.tags lists expected macOS tags, rings lists rings new members inherit. peek <path> --template <name> validates against it and reports match percentage plus deviations. Registering with --template auto-applies rings and gem values from the template."
```
