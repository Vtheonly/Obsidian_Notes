---
tags: [nl2sql, study]
status: "Verified baseline + V2 target"
---
# 16 - Grammar-constrained compositional parsing

**Responsibility 7: construct a query from learned parts.** A small structural decoder (recurrent or Transformer, not yet fixed) predicts actions using the question, schema, literal context and previous partial tree.

Suppose a state expects an aggregate operator. The valid set might be SUM, AVG, COUNT, MIN, MAX; all other logits receive −∞ before softmax. After SUM, the grammar expects a numeric expression. This guarantees an allowable structure, not intended meaning.

For schema pointers, let decoder state $s_t$ and node embeddings $h_i$:
$$z_i=s_t^TW h_i,\quad P(i|s_t)=\operatorname{softmax}_{i\in legal}(z_i)$$
Unlike a permanent vocabulary containing `orders.amount`, the candidates change with the registered database. A structural action classifier predicts production/opcode; pointer heads select schema objects; literal heads select spans or normalized values; stop actions end the tree.

Training: teacher forcing supplies the gold previous action, and masked cross-entropy supervises the next. At inference, the model consumes its own predictions. Beam search retains several legal partial trees, scores cumulative log probability, optionally length-normalizes, then returns complete candidates. An early error can propagate; beam search is not guaranteed exhaustive. Exposure bias and invalid/unsupported labels must be tracked.

V1 instead classifies one of up to 256 learned whole-plan templates plus abstention, then grounds slots with heuristics. V2 should combine known operators into unseen shapes. A precise action vocabulary and layer count remain implementation decisions. [[17 - Scoped decoding and advanced queries]].

## Project references
- [src/nl2sql/models/structured_parser.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/structured_parser.py)
- [docs/architecture.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/architecture.md)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
