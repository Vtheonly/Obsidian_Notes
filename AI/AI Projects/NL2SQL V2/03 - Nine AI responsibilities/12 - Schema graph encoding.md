---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 12 - Schema graph encoding

**Responsibility 4: represent relationships, not just names.** A graph contains nodes (tables, columns and later aliases/CTE outputs) and typed edges (contains, foreign key, primary key, data type, join or scope links). A graph can help infer that `orders.customer_id` refers to `customers.id` even when the user never names either key.

Illustrative relational message passing:
$$h_i^{(l+1)}=\sigma(W_0 h_i^{(l)}+\sum_r\sum_{j\in N_r(i)}\alpha_{ijr}W_r h_j^{(l)})$$
Each edge type r has a learned transformation, neighbors send messages, and a node updates its vector. Stacking two layers lets information travel two hops. Degree normalization or attention weights prevent high-degree nodes from dominating. Relation-aware attention is an alternative: add a learned relation bias to query-key scores.

Graph example: customers → customer.id ↔ orders.customer_id ← orders. A bridge table may be essential even if no question word matches its name. Graph features aid join path ranking; foreign keys alone do not resolve ambiguous business semantics. Multiple paths may represent billing vs shipping customer.

Actual V1 uses deterministic join edges, expansion and BFS connectivity; that is **not a trained graph neural network**. V2 handoff calls for learned graph or relation-aware encoding, not a fixed GNN implementation. Output: graph-enriched node features and candidate path representations. [[13 - Learned feature fusion]] and [[18 - Join paths and cardinality]].

## Project references
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
- [src/nl2sql/retrieval/schema_retriever.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/retrieval/schema_retriever.py)
- [src/nl2sql/models/schema_linker.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/schema_linker.py)
