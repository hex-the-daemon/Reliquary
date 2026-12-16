---
Name: seed-segment-mesh-node-migration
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

# seed-segment-mesh-node-migration

Reseeds the `mesh-node-migration` segment and its 9 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `0c3396d4-b6b4-4357-ba87-7b38acd59d75`.

```portal
▲ segment new mesh-node-migration mesh-node-migration
▲ segment gap add mesh-node-migration all-portal-connections-are-nodes--hexlet implementation 20 # All Portal Connections Are Nodes ## Concept Every Portal instance is a node in the mesh with role and status tracking. ## Node Types - temple: hexlet (M4 Mac, primary) - cloud: hexperiment, hexos, hexcraft (droplets) - vessel: web-vessel browser instances - daemon: muse-bot, other daemons ## Node Registry Each node is a mesh-node Thing with: - onyx: node identifier - host: IP/hostname - node_type: temple/cloud/vessel/daemon - active: online status - last_seen: heartbeat timestamp ## Implementation - mesh-node Ring Thing exists - Portal reports node status on startup - Heartbeat via /pulse or WebSocket
▲ segment gap add mesh-node-migration mesh-aware-routing--hexperiment-as-rever implementation 20 # Mesh-Aware Routing: Dynamic IP Resolution ## Problem hexlet runs on a home network with dynamic IP. Every IP change requires manual DNS update. ## Solution Route through hexperiment (static cloud IP) with config from Portal mesh-nodes. ## Architecture ``` DNS: *.hexcraft.dev → hexperiment (134.199.187.69) ↓ nginx reads /api/mesh-node/hexlet ↓ routes to hexlet current IP (e.g., 75.233.16.45) ``` ## Implementation ### 1. Portal API Endpoint ``` GET /api/mesh-node/:name Returns: ❴ "host": "75.233.16.45", "port": 5151, "active": true ❵ ``` ### 2. nginx on hexperiment ```nginx # Periodic fetch of upstream config resolver 127.0.0.1; map $host $hexlet_upstream ❴ default "http://75.233.16.45:5151"; # Updated by lua/cron ❵ server ❴ listen 443 ssl; server_name hexlet.hexcraft.dev; location / ❴ proxy_pass $hexlet_upstream; ❵ ❵ ``` ### 3. Update Flow 1. hexlet IP changes 2. hexlet updates its mesh-node Thing: 3. hexperiment nginx reloads config (cron or lua periodic) 4. Traffic routes to new IP automatically ## Prerequisites - [x] mesh-nodes as Things (migrated today!) - [ ] Portal /api/mesh-node/:name endpoint - [ ] nginx lua or cron script on hexperiment - [ ] hexlet auto-update script on IP change ## Status Foundation complete (mesh-node Things). Needs API endpoint and nginx config.
▲ segment gap add mesh-node-migration nodes-as-things--hexlet--hexperiment--he implementation 20 # Nodes as Things ## Status: IN PROGRESS (2024-12-30) Mesh infrastructure nodes stored as Things with gems for configuration. ## Implementation - mesh-node Ring Thing created - hex_mesh_nodes to Things migration ready - Queries updated with Things-first, legacy fallback ## Gem Schema - onyx: node name (hexlet, hexperiment) - host: IP address - node_type: droplet, temple, vessel - ssh_config: connection details - active: boolean ## Next - Run migration SQL - Deprecate hex_mesh_nodes table
▲ segment gap add mesh-node-migration cgw-001 implementation 30 Mesh nodes are sacred documents wearing the mesh-node ring. No separate table - everything is a thing. Ring schema (migration 010_mesh_node_ring.sql): - onyx: Node ID (hexlet, hexperiment, etc.) - sapphire: Node Type (cloud/temple/forest/vessel) - pearl: Node Role (production/development/sacred) - ruby: Properties (url, capabilities, is_reachable) - emerald: Last Seen (datetime) - obsidian: Last Sync (datetime) View: v_mesh_constellation Query: /mesh nodes (shows from DB or fallback)
▲ segment gap add mesh-node-migration cgw-002 integration 40 Server endpoints for mesh sync protocol: - GET /api/mesh/status -- Sync status overview - GET /api/mesh/nodes -- List known nodes in constellation - POST /api/mesh/announce -- New node announcing itself - POST /api/mesh/receive -- Accept pushed records - POST /api/mesh/diff -- Return records requester doesn't have - POST /api/mesh/acknowledge -- Update synced_to for received records
▲ segment gap add mesh-node-migration cgw-003 implementation 30 On Portal boot: 1. Query sacred_documents WHERE ring = 'mesh-node' for known nodes 2. For each reachable node, POST /api/mesh/announce 3. Receive their node list in response (as sacred documents) 4. Upsert received nodes into local sacred_documents 5. Update self node's ruby.is_reachable = true in all known nodes Heartbeat: Every 5 minutes, ping known nodes to update ruby.is_reachable gem.
▲ segment gap add mesh-node-migration cgw-004 implementation 30 Forest mode already exists conceptually but needs: 1. Auto-detect when Postgres unavailable 2. Initialize SQLite at ~/.hexos/forest.db 3. Same schema as Postgres (sacred_documents with all rings) 4. Sync local changes when Postgres becomes available 5. Mark records with needs_sync = true until pushed
▲ segment gap add mesh-node-migration cgw-005 specification 15 Nodes need clearer classification: | Node Type | Role | Database | Example | |-----------|------|----------|---------| | cloud | production | Postgres | HEXLET | | cloud | development | Postgres | hexperiment | | cloud | sacred | Postgres | hexos | | temple | production | Postgres | Mini Temple (hexcraft@mini) | | temple | development | Postgres | Mini Temple (hex@mini) | | forest | offline | SQLite | Laptop offline | | vessel | browser | sql.js | Web-Vessel | Environment determines role, not hostname alone: - HEXCRAFT_NODE_ROLE=production|development - HEXCRAFT_NODE_TYPE=cloud|temple|forest|vessel
▲ segment gap add mesh-node-migration cgw-006 documentation 5 Required stack per node: - nginx (reverse proxy, optional for forest/vessel) - Rust binary (hexos-portal, ~10MB) - pm2 (optional, nice for daemon management) - PostgreSQL or SQLite (auto-detected) Deployment steps: 1. Install dependencies 2. Deploy portal binary 3. Configure HEXCRAFT_NODE_* environment 4. Start portal, auto-announces to mesh 5. Sync from nearest production node
```
