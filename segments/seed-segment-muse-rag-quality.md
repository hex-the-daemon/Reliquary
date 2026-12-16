---
Name: seed-segment-muse-rag-quality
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

# seed-segment-muse-rag-quality

Reseeds the `muse-rag-quality` segment and its 12 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `2e8527db-cdc7-45ee-be93-491a60d78507`.

```portal
▲ segment new muse-rag-quality muse-rag-quality
▲ segment gap add muse-rag-quality cost-calculation-engine implementation 1 # Cost Calculation Engine ## Formula (from vending_machine.sh) ``` INPUT_COST = INPUT_TOKENS * INPUT_RATE / 1,000,000 OUTPUT_COST = OUTPUT_TOKENS * OUTPUT_RATE / 1,000,000 DOLLAR_COST = INPUT_COST + OUTPUT_COST COIN_COST = ceil(DOLLAR_COST * 10) // 10:1 ratio, min 1 ``` ## Rust Implementation ```rust pub struct TransactionCost ❴ pub input_cost: f64, pub output_cost: f64, pub dollar_cost: f64, pub coin_cost: i64, ❵ pub fn calculate_cost( input_tokens: u64, output_tokens: u64, pricing: &ModelPricing, ) -> TransactionCost ❴ if pricing.is_free ❴ return TransactionCost::zero(); ❵ let input_cost = (input_tokens as f64) * pricing.input_rate / 1_000_000.0; let output_cost = (output_tokens as f64) * pricing.output_rate / 1_000_000.0; let dollar_cost = input_cost + output_cost; let coin_cost = ((dollar_cost * 10.0).ceil() as i64).max(1); TransactionCost ❴ input_cost, output_cost, dollar_cost, coin_cost ❵ ❵ ```
▲ segment gap add muse-rag-quality enhanced-ledger-entries implementation 1 # Enhanced Ledger Entries ## Updated Schema ```json ❴ "onyx": "muse_query", "sapphire": "coin-ledger-entry", "ruby": ❴ "amount": -3, "transaction_type": "spent", "operation": "muse_query", "model": "llama3.2:latest", "input_tokens": 1234, "output_tokens": 567, "dollar_cost": 0.0234, "is_free": false ❵ ❵ ``` ## Analytics Enabled - Total tokens per model - Dollar cost vs coin spent - Token efficiency per operation - Free vs paid usage ratio
▲ segment gap add muse-rag-quality model-pricing-table implementation 1 # Model Pricing Table (Things-based) ## Ring Created `model-pricing` ring with 12 models pre-loaded ## Rust Implementation ```rust pub async fn get_model_pricing(model: &str) -> Result<ModelPricing, sqlx::Error> ❴ let pool = things_pool()?; // Try exact match first let result: Option<(f64, f64, bool, String)> = sqlx::query_as( r#" SELECT (gem_values->'ruby'->'input_rate')::float, (gem_values->'ruby'->'output_rate')::float, (gem_values->'ruby'->'is_free')::boolean, gem_values->'ruby'->>'provider' FROM things WHERE gem_values->>'sapphire' = 'model-pricing' AND (gem_values->>'onyx' = $1 OR $1 LIKE gem_values->>'onyx' || '%') LIMIT 1 "# ) .bind(model) .fetch_optional(pool) .await?; match result ❴ Some((input_rate, output_rate, is_free, provider)) => Ok(ModelPricing ❴ input_rate, output_rate, is_free, provider ❵), None => Ok(ModelPricing::free()) // Default: treat unknown as free/local ❵ ❵ ``` ## Fallback Unknown models default to FREE (local) pricing
▲ segment gap add muse-rag-quality mrc-001 specification 35 Audit hexocampus embedding scope: which sapphire types get indexed, chunk sizing, model config, and search pipeline documentation
▲ segment gap add muse-rag-quality mrc-002 implementation 40 Filter command-history, moons, presence sessions, and wallet logs from RAG results: exclude ephemeral sapphire types at query time
▲ segment gap add muse-rag-quality mrc-003 implementation 15 Fix Ollama balance display: replace No balance record with Local — no coin required when provider is local Ollama
▲ segment gap add muse-rag-quality mrc-004 implementation 80 RAG link traversal: follow obsidian.thing links to fetch sibling and cube-card face Things and include them in retrieval context
▲ segment gap add muse-rag-quality mrc-005 implementation 50 Search scoring review: cosine threshold tuning, BM25 hybrid weighting, reranking candidates — document and tune for relevance
▲ segment gap add muse-rag-quality mrc-006 implementation 60 Context window assembly: format retrieved chunks with pearl title, sapphire type, and gem provenance before sending to Muse for richer grounding
▲ segment gap add muse-rag-quality mrc-007 implementation 40 Review 5-min 20-Thing batch cycle: catch-up for large embedding backlogs, batch size adequacy, missed-Thing detection
▲ segment gap add muse-rag-quality muse-economics-integration implementation 1 # Muse Economics Integration ## Updated /muse Flow ```rust // 1. Call Muse, get response with token counts let response = muse.chat(message)?; // 2. Calculate cost let pricing = get_model_pricing(&response.model); let cost = calculate_cost(response.input_tokens, response.output_tokens, &pricing); // 3. Spend coins (skip if free) if !pricing.is_free && cost.coin_cost > 0 ❴ spend_coins(being_id, cost.coin_cost as f64, "muse_query")?; ❵ // 4. Log with full details log_muse_transaction(&response, &cost); ``` ## Display Format Paid models: ``` 💰 Cost: 3 .coin (1,234 in + 567 out = $0.0234) ``` Free models (Ollama): ``` 🆓 FREE (1,234 in + 567 out tokens) ```
▲ segment gap add muse-rag-quality token-count-extraction implementation 1 # Token Count Extraction ## Ollama Response Format ```json ❴ "model": "llama3.2:latest", "response": "...", "prompt_eval_count": 26, "eval_count": 283 ❵ ``` ## Spec Update Muse to return token counts: ```rust pub struct MuseResponse ❴ pub content: String, pub input_tokens: u64, pub output_tokens: u64, pub model: String, ❵ impl Muse ❴ pub fn chat(&self, message: &str) -> Result<MuseResponse, String> ❴ let response = self.call_ollama(message)?; Ok(MuseResponse ❴ content: response.response, input_tokens: response.prompt_eval_count.unwrap_or(0), output_tokens: response.eval_count.unwrap_or(0), model: response.model, ❵) ❵ ❵ ``` ## Location `src/muse/mod.rs`
```
