---
Name: seed-segment-content-tokens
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

# seed-segment-content-tokens

Reseeds the `content-tokens` segment and its 12 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `e22f0ea8-a6e4-471f-a3d9-d71f69318623`.

```portal
▲ segment new content-tokens content-tokens
▲ segment gap add content-tokens ct-001 specification 60 Pearl schema rename. pearl.title becomes pearl.h2 (descriptive subtitle); pearl.body becomes pearl.p (default block) with array support for multiple paragraphs. pearl.cid stays put. Update GEMS.md to document the new sub-fields and reserved sub-paths. Define the migration path: writers may emit either old (title/body) or new (h2/p) shape; readers normalize on read until a one-time backfill runs.
▲ segment gap add content-tokens ct-002 specification 40 H1-H6 multi-heading semantics. pearl.h1..h6 are ordered display headings. h1 SHOULD equal onyx (the canonical name); when omitted, renderers fall back to onyx. h2 is the human-friendly subtitle (current pearl.title). h3-h6 are only present on Things with nested structure (e.g. distilled scrolls, decks). Rendering order in chip and △ xo read mirrors HTML semantics.
▲ segment gap add content-tokens ct-003 specification 60 Block content types P / UL / OL. pearl.p accepts string OR array-of-strings (each entry is a paragraph). pearl.ul and pearl.ol accept array-of-strings or array-of-blocks for nested lists. Serialization to Markdown is mechanical: h1-h6 become headings, p becomes paragraphs separated by blank lines, ul/ol become "- " or "1. " lines. The reverse direction (Markdown → pearl) lives in the distillation pipeline.
▲ segment gap add content-tokens ct-004 specification 80 The 0-6 token hierarchy spec. Depth 0 = Document (the Thing itself). Depth 1 = Block (named pearl sub-field h1-h6/p/ul/ol). Depth 2 = Sentence. Depth 3 = Part (clause). Depth 4 = Phrase (NP/VP/named entity). Depth 5 = Word. Depth 6 = Glyph (grapheme cluster). Depths 0-1 live inline on the parent Thing; depths 2-6 may be promoted to first-class child Things keyed by sapphire=sentence|part|phrase|word|glyph with diamond.kin linking back.
▲ segment gap add content-tokens ct-005 implementation 120 Sentence Thing schema. sapphire=sentence. pearl=❴h1: sentence_text, p: optional_context❵. diamond.kin: ❴ parent: <block_or_thing_uuid>, ordinal: <int> ❵. topaz.byte_weight, topaz.content_cid. Reuse the rune-generation extraction algorithm at sentence boundaries (sd-002/sd-003 already split on sentences) but emit at depth 2 instead of depth 2/3.
▲ segment gap add content-tokens ct-006 implementation 100 Part/clause tokenization. Split a sentence on clause separators (, ; — : —) preserving balanced quotes. sapphire=part. diamond.kin=❴ sentence: <sentence_uuid>, ordinal: <int> ❵. Optional ruby.kind = "main" | "subordinate" when grammatical role is detectable.
▲ segment gap add content-tokens ct-007 implementation 200 Phrase tokenization. Extract noun phrases, verb phrases, and named entities. Likely depends on the AI muse for non-trivial parsing — start with named entities (regex + dictionary) then layer NP/VP via the muse only on demand. sapphire=phrase, ruby.kind=NP|VP|NE.
▲ segment gap add content-tokens ct-008 implementation 80 Word tokenization. Use Unicode word boundary segmentation (UAX #29 word boundaries). sapphire=word. Cheap and deterministic — can be computed lazily from any block. Mostly useful as an index target for embeddings and search-by-word.
▲ segment gap add content-tokens ct-009 implementation 80 Glyph tokenization. Unicode grapheme cluster segmentation (UAX #29 grapheme boundaries). sapphire=glyph. Smallest addressable unit. Wire to existing glyph machinery if present (commands/glyph, runeboard glyph cells). diamond.kin links back up the chain word → phrase → part → sentence → block → Thing.
▲ segment gap add content-tokens ct-010 integration 150 Pearl renderer migration. Update init-being-profile chip and △ xo read so they prefer the new pearl.h1/h2/h3-h6/p/ul/ol shape, falling back to legacy pearl.title/pearl.body. Concretely: title cascade becomes pearl.h1 → onyx → pearl.title (legacy) → fallback. Body cascade becomes pearl.p → pearl.body (legacy). Render h2 as the italic subtitle (already shipped for definition Things via Task 1).
▲ segment gap add content-tokens ct-011 integration 100 API exposure. /api/being/:name/things returns the new pearl sub-fields (h1, h2, p, ul, ol) alongside the legacy title/body for back-compat. New columns in the SELECT projection; the existing title/body fields remain populated via fall-through (legacy first, then h2/p). Once all clients migrate, the legacy fall-through can be removed.
▲ segment gap add content-tokens ct-012 documentation 80 Hierarchy reference doc. Take one canonical Thing (e.g. a small scroll) and show its decomposition at every depth: the Thing itself (0), its blocks (1), one block split into sentences (2), one sentence split into parts (3), one part into phrases (4), one phrase into words (5), one word into glyphs (6). Lives in GEMS.md or its own docs file; linked from the FID body.
```
