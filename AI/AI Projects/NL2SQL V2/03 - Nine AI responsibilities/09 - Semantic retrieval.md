---
tags: [nl2sql, study]
status: "Verified baseline + V2 target"
---
# 09 - Semantic retrieval

**Responsibility 1: find plausible schema candidates cheaply.** Inputs are the question, schema metadata and optional indexed values. Output: ranked tables/columns, scores, value matches and candidate context.

Sparse retrieval BM25 rewards shared informative terms; its approximate term contribution is $IDF(t)\frac{f(t,D)(k_1+1)}{f(t,D)+k_1(1-b+b|D|/avgdl)}$. It is useful for exact identifiers. Dense BGE retrieval instead encodes question and schema descriptions independently; similar meaning can match despite different words. Train a bi-encoder with positives and negatives (e.g. contrastive softmax over similarities).

**Actual code:** BAAI/bge-small-en-v1.5, first-token pooling and normalization; separate column embeddings, elementwise max-pooling per table, plus table-description vectors. Cached per schema DDL hash. The pooled table vector is not necessarily unit length, so its raw dot product is not strictly cosine. For large schemas the rank is 0.45 normalized BM25 + 0.55 dense dot score + 0.35 if value hit; small schemas pass through. Budget default 24 tables; FK expansion; up to 8 value hits and 3 example hints. These are fixed heuristics, not learned fusion.

V2 keeps lexical recall but learns relevance and adaptive expansion. Missing a required table makes downstream success impossible unless the candidate set expands. Measure recall before precision. Output goes to [[11 - Schema understanding and linking]] and [[13 - Learned feature fusion]].

## Project references
- [src/nl2sql/retrieval/schema_retriever.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/retrieval/schema_retriever.py)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
