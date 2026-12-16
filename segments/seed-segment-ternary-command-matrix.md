---
Name: seed-segment-ternary-command-matrix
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

# seed-segment-ternary-command-matrix

Reseeds the `ternary-command-matrix` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `62ec1298-a207-4350-8734-60a5d8042720`.

```portal
▲ segment new ternary-command-matrix ternary-command-matrix
▲ segment gap add ternary-command-matrix being-daemon-matrix implementation 50 being-daemon-matrix
▲ segment gap add ternary-command-matrix command-echo-linked-parts specification 50 # Command Echo with Linked Parts ## Position in FID Constellation This gap sits at the intersection of several FIDs — it's the **output rendering layer** that consumes what those FIDs produce: ### Dependencies (needs these to fully resolve tokens) - **flags-as-things** FID (`0734eb0b`) - `command-flag-obsidian` — link command Things to flag Things via obsidian.flags - `generic-flag-parser` — resolve flags from Things at runtime - `flag-db-resolver` — db::get_flags_for_command(cmd_id) - Without these: flags in commands can't be linked to their Thing definitions - **ternary-command-matrix** FID (`62ec1298`) — parent FID - `hexcube-path-separation` — sibling gap; hexcube clicks become real /path commands - Without this: path tokens have no Thing to link to ### Consumers (these benefit from echo infrastructure) - **vision-command-grammar** FID (`b224a9c2`) — unified peek/gaze/sight grammar - Dot-chaining syntax becomes visible when echoed with parsed parts - **gaze** FID - `syntax-from-gem` — syntax derived from gem definitions - Command echo would show how gem syntax resolves ## Design: Four Token Types Every command breaks into exactly four token types: | Type | Recognition | Links to | Color | |------|-------------|----------|-------| | **command** | First token, starts with `/` | command Thing (sapphire:commands) | cyan | | **flag** | Matches flag Thing for parent command | flag Thing (sapphire:flag) | yellow | | **path** | Contains `/`, `~`, or `.` segments | path Thing or filesystem | green | | **string** | Everything else | raw display | white | ### Examples ``` /pulse 257 gaps ^ ^ ^ cmd str flag(if flag Thing exists, else str) /0 gaze ~/HEXCRAFT/The-Grimoire ^ ^ ^ cmd flag path /xo search ring:memory day:257 ^ ^ ^ ^ cmd flag str(filter) str(filter) /being status ^ ^ cmd flag(subcommand) ``` ## Resolution Flow 1. Parse command string into tokens (split whitespace, respect quotes) 2. Token 0: look up command Thing by onyx name (e.g. onyx:pulse for /pulse) 3. Remaining tokens: for each... a. If command Thing has obsidian.flags, check if token matches a linked flag Thing b. If token contains path separators, try to resolve against path Things c. Otherwise: string literal ## Implementation The echo happens in the **output formatting layer**, not in parse_and_execute itself. After a command returns its CommandResult, the echo line is prepended: ```rust // In command_result_to_json or equivalent let echo = parse_command_tokens(raw_input); // echo = vec![Token::Command("pulse", Some(uuid)), Token::String("257"), Token::Flag("gaps", Some(uuid))] ``` For terminal: ANSI-colored tokens. For web vessel: each token is a span with data-type, data-uuid, and click handler. ## What This Unlocks - Commands become self-documenting in output - Click-to-explore in web vessel (click a flag to see its definition) - Command history shows anatomy, not just raw strings - Autocomplete can leverage the same token resolution
▲ segment gap add ternary-command-matrix glyph-polarity-parsing specification 10 glyph-polarity-parsing
▲ segment gap add ternary-command-matrix hexcube-path-separation documentation 50 Hexcube clicks currently use `outputSelectionToTerminal()` — a purely client-side function that writes address paths directly to the terminal via `term.writeln()`. This bypasses the WebSocket entirely, meaning: - No Portal command is executed - No history is logged - No server-side state change occurs - Clicks fail silently if the terminal is unavailable (but work even when the socket is down) **Goal:** Replace `outputSelectionToTerminal()` with `sendHxCommand()` calls that route through the hx:// WebSocket, so hexcube clicks become real Portal commands with server-side awareness. **Design:** 1. **New command:** `/path <address>` or extend `/go <address>` to handle hexcube navigation - e.g. clicking a ring sends `/go Fire` or `/path 🜂.Fire` - clicking an item sends `/go Fire.item-name` or `/path 🜂.Fire.item-name` - clicking a lid sends `/go sibling-set-name` 2. **Server-side handler:** `cmd_path` or extend `cmd_go` to: - Update navigation state (current position in hexcube) - Return a `CommandResult` with visual output (like pulse does) - Log the navigation in command history 3. **Client-side change:** In `onWorldClick`, replace `outputSelectionToTerminal(obj)` with: ``` sendHxCommand("/go " + buildAddressPath(obj)); ``` 4. **Backwards compat:** Keep `outputSelectionToTerminal` as fallback if socket is down **Depends on:** The hexcube address/path system being formalized as a navigable structure.
▲ segment gap add ternary-command-matrix matrix-help-system documentation 100 matrix-help-system
▲ segment gap add ternary-command-matrix migrate-bare-commands implementation 200 migrate-bare-commands
```
