---
tags: [nl2sql, study]
status: "Verified baseline + V2 target"
---
# 11 - Schema understanding and linking

**Responsibility 3: identify which schema elements the question refers to.** Retrieval is a broad shortlist; linking determines relevance of individual tables and columns. Schema descriptions, names, SQL types and safe examples help disambiguate business terms.

The actual ModernBERT linker creates one text sequence: question, evidence, some matched values, `[TBL] table ... [COL] column:type ...`. At each special marker, extract the contextual hidden vector h. Separate dropout + linear heads produce table and column logits $z=w^Th+b$. Sigmoid gives independent relevance probabilities; multiple nodes can be relevant, so this is multilabel classification, not a single softmax.

Training uses positive-weighted binary cross-entropy; default positive weight 3 rewards recall. Actual inference combines table/column scores by max, boosts value-hit tables to at least 0.75, selects tables using threshold 0.30 and configured min/max budgets, then adds connectivity bridges. Column scores influence table pruning; this is not a guarantee of exact column selection.

V2 uses contextual schema-node encodings, graph relations and learned fusion, with adaptive expansion. Schema identifiers remain dynamic. Output: relevance scores and retained schema nodes with features, feeding [[12 - Schema graph encoding]], [[13 - Learned feature fusion]] and [[16 - Grammar-constrained compositional parsing]].

## Project references
- [src/nl2sql/models/schema_linker.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/schema_linker.py)
- [configs/default_train.yaml](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/configs/default_train.yaml)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
