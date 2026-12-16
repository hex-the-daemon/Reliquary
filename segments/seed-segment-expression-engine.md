---
Name: seed-segment-expression-engine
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

# seed-segment-expression-engine

Reseeds the `expression-engine` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `da8871c5-e8c6-4084-b7ce-850103fedf60`.

```portal
▲ segment new expression-engine expression-engine
▲ segment gap add expression-engine exe-001 specification 50 Pratt parser with operator precedence, gem path resolution, parentheses, multi-op chains. ExprValue type system: Num(f64), Text(String). Tokenizer, AST, recursive descent evaluator.
▲ segment gap add expression-engine exe-002 implementation 80 Variables as Things — sapphire=variable, onyx=name, topaz.value=number. let binding creates/updates Thing. Identifier resolution in Pratt parser queries DB. Persistent, queryable, gem-colored variables.
▲ segment gap add expression-engine exe-003 implementation 30 Scientific notation input (3.1e-12, 1e-9) in tokenizer. Handles e/E with optional +/- sign and digit run.
▲ segment gap add expression-engine exe-004 implementation 60 Function-Things — sapphire=function, pearl.body=expression template with parameter placeholders. Invoke with arguments, parser substitutes and evaluates. Enables F_manifest(a) = F_manifest(0) * beta * a.
▲ segment gap add expression-engine exe-005 implementation 100 Native numerical integration — Simpson rule over function-Things. Evaluate integral of G(t) from 0 to t with configurable step count. Enables C_u_sc(t) = C_u_sc(0) + alpha * integral(G, 0, t).
```
