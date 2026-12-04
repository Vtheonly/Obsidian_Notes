---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 07 - Transformer encoder and attention

A Transformer block combines contextual attention, residual connections, normalization and a position-wise feed-forward network. Self-attention lets tokens exchange information. For token matrix $X\in\mathbb R^{T\times d}$, learned matrices produce $Q=XW_Q$, $K=XW_K$, $V=XW_V$.

$$A=\operatorname{softmax}(QK^T/\sqrt{d_k}),\qquad H=AV$$

The score matrix is T×T; each row says how strongly that query token weights key tokens. Softmax normalizes across keys. Multiple heads learn distinct projections, concatenate outputs, then project back to d. The feed-forward network transforms each token's features independently after information mixing. Residuals preserve earlier information and help gradient flow.

A pretrained encoder already learned useful text patterns from its pretraining objective. Fine-tuning changes weights to make representations useful for database tasks. This does not make every output true.

**Encoder vs decoder:** an encoder reads context bidirectionally; a structural decoder predicts successive legal actions or builds a tree. A decoder need not be a general language model. For V2 it predicts grammar operations and pointers, not a vocabulary of arbitrary SQL text.

ModernBERT and BGE have their own real architecture/configuration; the equations here explain the underlying operation, not an assertion that both use identical positional encoding, attention schedules or layers. [[08 - Cross-attention and dynamic alignment]].

## Project references
- [src/nl2sql/models/schema_linker.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/schema_linker.py)
- [src/nl2sql/retrieval/schema_retriever.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/retrieval/schema_retriever.py)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
