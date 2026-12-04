---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 13 - Learned feature fusion

**Responsibility 5: combine heterogeneous clues into a useful decision.** Lexical match, dense similarity, question/schema cross-attention, graph context and grounded-value evidence each have different strengths and scales.

An illustrative late-fusion head for node i concatenates normalized features:
$$u_i=[h_i^{schema};h_i^{graph};h_i^{cross};s_i^{BM25};s_i^{dense};s_i^{value}]$$
$$p_i=\sigma(w_2^T\operatorname{GELU}(W_1u_i+b_1)+b_2)$$
The MLP learns the relative importance and nonlinear interactions from relevant/irrelevant node labels. Instead of assuming 0.45 BM25 and 0.55 dense for every question, learned gates may favor exact identifiers on one request and semantic similarity on another.

Early fusion mixes representations before encoding; late fusion combines model outputs or features. Both can coexist. Align feature dimensions, normalize scalar scales, include missing-evidence masks and train with distractors. Test ablations (remove one signal and measure the change).

V1 has fixed retrieval weights and score boosts. V2 calls for learned fusion and adaptive expansion; the equations show one possible implementation, not checked-in weights. Output: fused node scores and context for dynamic schema pointers, decoder and join ranking. [[16 - Grammar-constrained compositional parsing]].

## Project references
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
- [src/nl2sql/retrieval/schema_retriever.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/retrieval/schema_retriever.py)
- [src/nl2sql/models/schema_linker.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/schema_linker.py)
