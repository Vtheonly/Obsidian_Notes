---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 10 - Language understanding

**Responsibility 2: understand semantic intent.** A compact pretrained encoder processes question and evidence into contextual token representations. It should distinguish quantities, comparisons, temporal expressions, negation, grouping and composition without a brittle regex intent classifier.

“Customers who spent more than 1000” suggests a customer-level result, summation and a greater-than constraint; “orders over 1000” refers to individual order amounts. The words partly overlap, but the structure differs. “At least” means >=, “more than” means >, and “not” changes a predicate. Learned representations preserve these cues for downstream heads.

Input IDs → embedding/encoder layers → [T,d] features → cross-attention with schema nodes → context-aware question features. Auxiliary labels can supervise operators or spans, while decoder action loss can also backpropagate into this encoder. These are proposed training choices; a specific head architecture is not fixed.

Existing baseline uses BGE for retrieval and ModernBERT for question/schema or verifier input, while its parser uses hashed unigrams and bigrams rather than these contextual embeddings. V2 removes that semantic bottleneck. Pretraining is not enough: labeled SQL teaches how language maps to actual query semantics.

Output feeds the graph-conditioned linker, literal grounding and decoder. [[08 - Cross-attention and dynamic alignment]].

## Project references
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
- [src/nl2sql/models/structured_parser.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/structured_parser.py)
- [src/nl2sql/models/schema_linker.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/schema_linker.py)
