---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 24 - Complete worked example

This is an **illustrative V2 forward pass**, not a measured trace. Question: “Which customers spent more than 1000?” Schema/rows are in [[02 - Relational data and SQL semantics]].

| Step | Input → output |
|---|---|
| Register | DDL → tables, columns, keys, relationships |
| Retrieve | question + metadata → customers, orders, optional value hits |
| Understand | tokens → contextual question vectors [T,d] |
| Link | question/schema → high relevance for name, amount, keys |
| Graph | FK edges → enriched key/table vectors and join path |
| Fuse | lexical + dense + graph + cross-attention + value signals → node scores/context |
| Extract value | “1000” → numeric literal 1000; comparison cue “more than” |
| Parse | context + partial grammar state → SELECT, JOIN, SUM, GROUP BY, HAVING, GT actions and pointers |
| Compile | typed tree → validated SQL |
| Execute | SQL on read-only DB → Ada, 1100 |
| Verify | question + candidate + result summary → correctness score |
| Calibrate | score + margin + policy → return or abstain |

```sql
SELECT c.name, SUM(o.amount) AS total
FROM customers c JOIN orders o ON c.id = o.customer_id
GROUP BY c.id, c.name
HAVING SUM(o.amount) > 1000;
```

A hard negative replaces HAVING with `WHERE o.amount > 1000`. It may execute but misses Ada's combined spending. Another groups by name alone and conflates same-name customers. The verifier should rank these below the correct query, but no score guarantees it.

**Exercise:** change “more than” to “at least”, then “including customers with no orders”. Which actions and join/aggregation semantics change? Answer: GE instead of GT; second requires reasoning about LEFT JOIN, NULL, and whether zero spending qualifies.

## Project references
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
- [docs/architecture.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/architecture.md)
