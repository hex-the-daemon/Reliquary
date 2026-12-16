---
Name: seed-segment-obsidian-jewelry-chain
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

# seed-segment-obsidian-jewelry-chain

Reseeds the `obsidian-jewelry-chain` segment and its 43 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `0bd54f83-06d4-452e-80c0-96a9db1f3684`.

```portal
▲ segment new obsidian-jewelry-chain obsidian-jewelry-chain
▲ segment gap add obsidian-jewelry-chain auth-being-functions implementation 20 Update validate_session_token, authenticate_by_fingerprint, create_session, rotate_fingerprint to read beings from Things
▲ segment gap add obsidian-jewelry-chain auth-code-things-migration implementation 20 Update Portal auth code to read beings/daemons/fingerprints from Things instead of beings db
▲ segment gap add obsidian-jewelry-chain auth-daemon-functions implementation 20 Update list_daemons, authenticate_daemon, spawn_daemon, rotate_daemon_fingerprint, revoke_daemon to read daemons from Things
▲ segment gap add obsidian-jewelry-chain auth-preference-functions implementation 20 Update get_world_preference, get_world_preferences_by_module, get_all_world_preferences, set_world_preference to read from Things
▲ segment gap add obsidian-jewelry-chain being-id-to-obsidian-being implementation 20 ## Being ID Migration Move `being_id` column into `obsidian.being` to unify all relationships in the jewelry chain. ### Current State - `being_id` is a column on `things` table - Indicates ownership/creation ### Target State - `obsidian.being` holds the owner UUID - `being_id` column deprecated (like ring_id) ### Migration Steps 1. Add obsidian.being to all Things with being_id 2. Update queries to read from obsidian.being 3. Keep column for backward compat during transition 4. Eventually drop column
▲ segment gap add obsidian-jewelry-chain being-ring implementation 20 Create being ring definition - identity as Things with role, realm, fingerprint refs
▲ segment gap add obsidian-jewelry-chain block-chip-linking integration 20 block-chip-linking
▲ segment gap add obsidian-jewelry-chain crown-access-inheritance specification 100 crown-access-inheritance
▲ segment gap add obsidian-jewelry-chain crown-authority-check implementation 40 crown-authority-check
▲ segment gap add obsidian-jewelry-chain crown-based-editability implementation 20 ## Crown-Based Editability Implement write gates based on crown archetype. ### Permission Model | Crown | Visibility | Editability | |-------|------------|-------------| | daemon | public | system only | | architect | private | owner | | scribe | authenticated | owner | | builder | public | owner | ### Layers Protected - Layer 0-2: Gem/Ring/Crown definitions → daemon crown → immutable by beings - Layer 3: System instances → daemon crown → system only - Layer 4: Being instances → scribe/architect/builder → owner edits ### Implementation 1. Add crown lookup on mutation endpoints 2. Enforce editability rules in db::update_thing() 3. Return 403 for unauthorized edits
▲ segment gap add obsidian-jewelry-chain daemon-ring implementation 20 Create daemon ring definition - spawned processes with parent being, permissions, expiry
▲ segment gap add obsidian-jewelry-chain daemon-visibility-filter implementation 80 daemon-visibility-filter
▲ segment gap add obsidian-jewelry-chain database-consolidation implementation 20 ## Database Consolidation Portal uses only `things` and `beings` databases. Clean up the rest. ### Phase 1: Drop Empty/Deprecated **Databases to drop:** - `moons` - Empty duplicate of things schema **Tables to drop (in things db):** - `mesh_nodes` - 2 rows, replaced by Things with mesh-node ring (11 active) - `hex_crowns` - 8 rows, replaced by Things with sapphire='crown' - `hex_gem_sacks` - 0 rows, never used - `hex_lattices` - 1 row, unused ### Phase 2: Evaluate for Consolidation | Database | Decision | |----------|----------| | `muse_memory` | 20 docs → migrate to Things? | | `presence` | Keep or merge with beings? | | `vending_machine` | Keep for economy | | `coins` | Keep for economy | | `cosmos` | Empty moons, evaluate | | `stripe_api` | Keep for future payments | ### Phase 3: Column Migration After `being-id-to-obsidian-being` gap is complete: - Drop `being_id` column from things - Drop `created_by` column (redundant?) ### Safety 1. Backup before any drops 2. Verify no code references deprecated tables 3. Update any tooling that queries old tables
▲ segment gap add obsidian-jewelry-chain fid-gap-visibility implementation 60 fid-gap-visibility
▲ segment gap add obsidian-jewelry-chain fingerprint-ring implementation 20 Create fingerprint ring - auth tokens with issuance, revocation, being/daemon refs
▲ segment gap add obsidian-jewelry-chain forge-role-from-crown implementation 30 forge-role-from-crown
▲ segment gap add obsidian-jewelry-chain hexocampus-search-visibility implementation 50 hexocampus-search-visibility
▲ segment gap add obsidian-jewelry-chain jewelry-from-obsidian implementation 60 jewelry-from-obsidian
▲ segment gap add obsidian-jewelry-chain jwl-001 implementation 30 Add meta flag to hex_gems
▲ segment gap add obsidian-jewelry-chain jwl-002 implementation 30 Add slot capacity to hex_jewelry
▲ segment gap add obsidian-jewelry-chain jwl-003 implementation 30 Add amulet and staff jewelry types
▲ segment gap add obsidian-jewelry-chain jwl-004 implementation 30 Migrate beings.roles to jewelry
▲ segment gap add obsidian-jewelry-chain jwl-005 integration 40 Permission check functions
▲ segment gap add obsidian-jewelry-chain jwl-006 integration 40 Portal jewelry commands
▲ segment gap add obsidian-jewelry-chain jwl-007 implementation 40 # Daemon Token → Being → Crown Chain ## Current State - scrd_dmn_ tokens created and passed to Portal - Token validation returns being: null - No crown access → "Need Scribe crown or higher" error - Automation bypasses Portal entirely ## Required - Daemon tokens linked to fingerprint/being - Being has crowns (Scribe, Builder, etc.) - Token resolution returns being with crown info - Forge commands work in daemon mode ## Impact Without this, all automation (Claude, scripts) must bypass Portal and use direct SQL.
▲ segment gap add obsidian-jewelry-chain layer-detection implementation 20 ## Layer Detection Distinguish between template Things and instance Things. ### Templates (Layers 0-2) - sapphire = 'gem' → Gem definition - sapphire = 'ring' → Ring/template definition - sapphire = 'crown' → Crown/archetype definition ### Instances (Layers 3-4) - Has obsidian.ring pointing to a ring - sapphire matches the ring's onyx (torch, scroll, chip, etc.) ### Detection Logic ```rust fn is_template(thing: &Thing) -> bool ❴ matches!(thing.sapphire.as_str(), "gem" | "ring" | "crown") ❵ fn is_instance(thing: &Thing) -> bool ❴ thing.obsidian.ring.is_some() && !is_template(thing) ❵ ```
▲ segment gap add obsidian-jewelry-chain migrate-beings-to-things implementation 20 Migrate being_index_nodes to being Things, update all obsidian.being references
▲ segment gap add obsidian-jewelry-chain migrate-daemons-to-things implementation 20 Migrate daemon_index_nodes to daemon Things, update obsidian.daemon references
▲ segment gap add obsidian-jewelry-chain migrate-fingerprints-to-things implementation 20 Migrate fingerprint_history to fingerprint Things with full revocation history
▲ segment gap add obsidian-jewelry-chain migrate-preferences-to-things implementation 20 Migrate being_world_preferences to preference Things
▲ segment gap add obsidian-jewelry-chain ojc-001 implementation 50 Migrate existing ring_id column values to obsidian.ring gem for all Things
▲ segment gap add obsidian-jewelry-chain ojc-002 implementation 100 Update all ring_id column queries to use obsidian.ring gem path
▲ segment gap add obsidian-jewelry-chain ojc-003 implementation 30 Add obsidian.crown support for crown jewelry references
▲ segment gap add obsidian-jewelry-chain ojc-004 implementation 20 Add obsidian.amulet and obsidian.staff for full jewelry chain
▲ segment gap add obsidian-jewelry-chain ojc-005 specification 10 Document obsidian jewelry chain schema (ring→crown→amulet→staff)
▲ segment gap add obsidian-jewelry-chain ojc-006 implementation 20 Drop ring_id column from things table after full migration verified
▲ segment gap add obsidian-jewelry-chain preference-ring implementation 20 Create preference ring - world/module settings with being ownership
▲ segment gap add obsidian-jewelry-chain proto-crown-visibility implementation 150 proto-crown-visibility
▲ segment gap add obsidian-jewelry-chain remove-beings-db-fallback implementation 20 After dual-read stable, remove fallback to beings db and drop tables
▲ segment gap add obsidian-jewelry-chain remove-hex-jewelry-stubs implementation 20 remove-hex-jewelry-stubs
▲ segment gap add obsidian-jewelry-chain ring-id-column-drop implementation 50 ring-id-column-drop
▲ segment gap add obsidian-jewelry-chain rings-as-hierarchy specification 100 # Rings as Hierarchy Root ## Problem `/triangle triangle rings` shows rings, crowns, amulets, and staffs as FOUR flat sections at the same level. Crowns/amulets/staffs all show 0 members because the query joins everything on `obsidian.ring` — but Things wear crowns via `obsidian.crown`, amulets via `obsidian.amulet`, staffs via `obsidian.staff`. ## Current Data Shape 156 Things wear crowns (via obsidian.crown): - architect: 96 Things - witness: 18 - scribe: 9, builder: 9 - daemon: 8 - daemon: 6, guardian: 3 But the rings query shows all crowns at 0 because it only checks obsidian.ring. ## The Hierarchy IS Implied Jewelry types are themselves Things that sit on rings: ``` crown ring (sapphire:ring, onyx:crown) ├── architect crown (sapphire:crown, obsidian.ring → crown ring) │ └── 96 Things wear this via obsidian.crown ├── witness crown │ └── 18 Things ├── scribe crown │ └── 9 Things ... amulet ring (sapphire:ring, onyx:amulet) ├── traveler amulet (sapphire:amulet, obsidian.ring → amulet ring) ├── seeker amulet ├── witness amulet staff ring (sapphire:ring, onyx:staff) ├── god staff (sapphire:staff, obsidian.ring → staff ring) ├── angel staff ``` Rings are ALWAYS the top level. Everything else is a Thing on a ring. Crowns, amulets, staffs are just specialized rings whose members link via their own obsidian key instead of obsidian.ring. ## Fix: /triangle triangle rings as Hierarchy Show ONLY rings at top level. Within each ring, if that ring contains jewelry (crown/amulet/staff Things), show them nested with their correct member counts: ``` /triangle triangle rings Ring Things (55 rings, 6168 total members) commands 35 things gap 515 things moon 363 things crown 8 things (156 wearing) architect 96 via obsidian.crown witness 18 via obsidian.crown ... amulet 3 things (0 wearing) traveler 0 via obsidian.amulet ... staff 2 things (0 wearing) god 0 via obsidian.staff ... material 77 things (includes crown/amulet/staff duplicates for material system) ``` ## Query Design Two queries compose: 1. **Ring members**: existing query (obsidian.ring → ring UUID) — this is correct for rings 2. **Jewelry wearers**: NEW query per jewelry type: - `COUNT(*) FROM things WHERE obsidian.crown = <crown_uuid>` - `COUNT(*) FROM things WHERE obsidian.amulet @> <amulet_uuid>` - `COUNT(*) FROM things WHERE obsidian.staff = <staff_uuid>` ## Duplicate Jewelry on Material Ring Crowns/amulets/staffs exist on BOTH their type ring (crown ring, amulet ring, staff ring) AND the material ring. The material ring versions are probably for the material system's gem signature definitions. The /rings display should either: - Deduplicate (only show on their type ring) - Or annotate the material ring versions differently ## Related - `obsidian-jewelry-chain` FID (SARS 9.0 — complete) — defined the obsidian chain - `jewelry` FID (SARS 8.1) — crown/amulet/staff system - `rings-as-things` FID (SARS 9.0 — complete) — rings as Things migration
▲ segment gap add obsidian-jewelry-chain sync-ownership-visibility implementation 40 sync-ownership-visibility
```
