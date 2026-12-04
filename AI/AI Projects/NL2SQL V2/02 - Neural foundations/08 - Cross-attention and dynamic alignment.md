---
tags: [nl2sql, study]
status: "Verified baseline + V2 target"
---
# 08 - Cross-attention and dynamic alignment

Self-attention uses queries, keys and values from the same sequence. Cross-attention uses queries from one representation and keys/values from another. Let question representations be $H_q\in\mathbb R^{T\times d}$ and schema representations $H_s\in\mathbb R^{N\times d}$.

$$Q=H_qW_Q,\quad K=H_sW_K,\quad V=H_sW_V$$
$$M=\operatorname{softmax}(QK^T/\sqrt{d_k})\quad (T\times N),\quad Z=MV$$

For a token “spent”, a row of M might put high weight on `orders.amount`. “customers” might attend to `customers.name`. The output Z has one schema-informed vector per question token. Reverse-direction attention can produce question-informed schema nodes. These are learned associations, not hardcoded keyword rules.

Attention weights are not guaranteed faithful explanations. Masks can exclude padding or unavailable nodes; actual authorization must still be enforced deterministically.

**Current linker:** concatenates question and schema into one ModernBERT input, so self-attention can already mix question and schema. **V2:** explicitly learn cross-attention over separate question and schema representations, potentially after graph updates. The number of cross-attention blocks is not specified in the handoff.

Cross-attention produces vectors. It does not itself choose a column, compose a query or return SQL. A linking head or pointer consumes those vectors. [[10 - Language understanding]] and [[12 - Schema graph encoding]].

## Project references
- [src/nl2sql/models/schema_linker.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/schema_linker.py)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
