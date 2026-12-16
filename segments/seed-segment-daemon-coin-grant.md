---
Name: seed-segment-daemon-coin-grant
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

# seed-segment-daemon-coin-grant

Reseeds the `daemon-coin-grant` segment and its 12 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `39382121-adbd-4cb0-8564-441d3e7ae16d`.

```portal
▲ segment new daemon-coin-grant daemon-coin-grant
▲ segment gap add daemon-coin-grant dcg-001 implementation 20 Coin grant command — ▲ coin grant <being> <amount> transfers .coin from authenticated being to target. Creates a transaction Thing.
▲ segment gap add daemon-coin-grant dcg-002 implementation 10 Daemon balance visibility — △ daemon balance <name> lets god-role beings check a daemon balance without switching identity.
▲ segment gap add daemon-coin-grant dcg-003 implementation 15 Spending limits — optional topaz.coin_limit on daemon Things as a cap on daily spending. Prevents runaway Muse consumption.
▲ segment gap add daemon-coin-grant ole-001 implementation 30 OLLAMA_MISTRAL_7B_RATE=0.50 OLLAMA_LLAMA31_8B_RATE=0.75 OLLAMA_QWEN25_14B_RATE=1.50 sacred_ollama_cost() function
▲ segment gap add daemon-coin-grant ole-002 integration 1 After Muse response: - Count tokens (input + output) - Calculate .coin cost via sacred_ollama_cost() - Deduct from balance - Show cost to user
▲ segment gap add daemon-coin-grant ole-003 implementation 1 Use Ollama API for actual token counts instead of word estimate
▲ segment gap add daemon-coin-grant tmr-001 implementation 30 10+ wallet scripts duplicating token math: - sacred_wallet_openai.sh - sacred_wallet_gemini.sh - sacred_wallet_vertex.sh - sacred_wallet_gcp.sh - sacred_token_logger.sh Should source Sacred_Lib/rituals/common/sacred_token_math.sh and use sacred_dollar_cost(), sacred_coin_from_dollars()
▲ segment gap add daemon-coin-grant tmr-002 implementation 20 Refactor sacred_wallet.sh — SUPERSEDED BY things-economy:tec-008
▲ segment gap add daemon-coin-grant tmr-003 implementation 15 Refactor sacred_wallet_openai.sh — SUPERSEDED BY things-economy:tec-008
▲ segment gap add daemon-coin-grant tmr-004 implementation 10 Refactor sacred_wallet_gcp.sh — SUPERSEDED BY things-economy:tec-008
▲ segment gap add daemon-coin-grant tmr-005 implementation 10 Refactor sacred_token_logger.sh — SUPERSEDED BY things-economy:tec-008
▲ segment gap add daemon-coin-grant tmr-006 implementation 30 Refactor vending_machine.sh — SUPERSEDED BY things-economy:tec-008
```
