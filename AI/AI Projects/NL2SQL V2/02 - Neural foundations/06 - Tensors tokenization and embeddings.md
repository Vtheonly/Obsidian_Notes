---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 06 - Tensors tokenization and embeddings

Tokenization maps text to integer IDs; it does not directly produce meaning. “customer_id” may split into several subword tokens. An embedding lookup transforms each ID into a learned vector of width d. Position information helps distinguish order; padding aligns batch lengths and masks prevent attention to padding.

For batch B=2, length T=5 and hidden dimension d=4 (illustrative), IDs have shape [2,5], contextual hidden states [2,5,4]. A pooled sentence embedding has shape [2,4]. A schema with N nodes may have node representations [N,d]. Keep track of axes: the final axis is features, not words or tables.

Static token embeddings depend on the token; contextual embeddings depend on surrounding words. “order” in “order by date” differs from “customer order”. The encoder computes this contextual representation.

The actual dense retriever takes the first contextual token from BGE-small, then L2 normalizes it. BGE's typical default hidden dimension is 384; the code reads the configured model size. This is a compact retrieval representation, not a whole SQL plan. ModernBERT's linker instead reads contextual vectors at special table and column marker tokens.

Dot product $u^Tv=\sum_i u_i v_i$ is a similarity score; cosine similarity divides by both norms. Unit vectors make cosine equal to their dot product. See [[09 - Semantic retrieval]].

## Project references
- [src/nl2sql/retrieval/schema_retriever.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/retrieval/schema_retriever.py)
- [src/nl2sql/models/schema_linker.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/schema_linker.py)
