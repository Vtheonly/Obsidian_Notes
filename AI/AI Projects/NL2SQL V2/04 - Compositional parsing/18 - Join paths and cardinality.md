---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 18 - Join paths and cardinality

Joining tables can multiply rows. If an order has two items and three payments, joining both child tables by order produces six combinations; summing payment amount then may triple or double-count depending on which side is aggregated. This fan-out is a semantic issue even when SQL executes perfectly.

The schema graph provides possible join edges. A learned path ranker can encode each path and score it against the question; use gold join paths and plausible alternatives as negatives. Example: `shipping_customer_id` vs `billing_customer_id` are two legitimate FKs but “billed customers” chooses only one. A shortest path is not necessarily correct.

V1 has deterministic join synthesis and fan-out guard/rewrites. V2 should learn ambiguous path choice while keeping deterministic validation of identifiers, types and graph consistency. If the query requires preaggregation, it must be expressed by the predicted query or an explicitly documented policy; never silently rewrite meaning.

Join types also change intent: INNER excludes unmatched customers, LEFT preserves them. Check many-to-many bridges, keys, nullability, duplicate rows, and alternative paths. Output: scored join candidates and selected structural joins for the IR. Test with hand-computed independent expected results. [[02 - Relational data and SQL semantics]].

## Project references
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
- [docs/architecture.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/architecture.md)
- [src/nl2sql/compiler/sql_compiler.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/compiler/sql_compiler.py)
