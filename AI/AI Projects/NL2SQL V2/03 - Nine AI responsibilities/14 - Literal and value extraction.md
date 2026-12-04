---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 14 - Literal and value extraction

**Responsibility 6: connect words to real values and types.** A column pointer is not enough: `status = 'PAID'`, `city = 'Algiers'`, `amount > 1000`, or a date range needs the right literal. The mention in the question may not equal the database spelling.

V1 uses a persistent SQLite FTS5 distinct-value index with bounded sampling plus heuristic normalization and binding. FTS is lexical search, not a trainable extractor. V2 proposes neural span selection and value pointers over retrieved candidates.

For T question tokens, predict start and end logits, mask illegal end positions, then select a span such as “1000”. For K known candidates, predict a softmax over compatible values; allow a normalized direct literal when appropriate. Training uses gold spans where alignable, candidate labels and explicit source choices. Gold SQL values not literally present in the question need careful weak supervision, evidence or normalization.

Example: “last month” requires a reference date and time zone, then deterministic calendar conversion after semantic identification. “1k” may normalize to 1000. Do not silently invent unsupported business mappings. Type checking distinguishes dates, numbers, text and NULL. Quote/parameterize safely and never use raw text as an AST fragment. Sensitive values are subject to access control.

Outputs are typed values, source provenance, and scores for predicate binding. Next: [[15 - Typed query representation]].

## Project references
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
- [docs/architecture.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/architecture.md)
- [src/nl2sql/engine.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/engine.py)
