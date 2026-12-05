# Retrieval MLP numerical dimensions

For N=7,d=128: qmean=[1,128], broadcast to [7,128]; fused[0]=[7,128]; raw=[7,128]; dense and lexical are each [7,1]. Concatenation [7,386] → Linear(386,128) → GELU → Linear(128,1) → [7] logits.

The MLP applies the same weights independently to each node; node interactions already exist via graph and attention. Parameter count: 386×128+128 +128+1 =49,665. Labels derived from gold SQL supervise BCE. Cosine auxiliary loss also shapes dense vectors.

Suppose scores for nodes [customers,name,orders,amount]=[1,-1,2,0]. Sigmoid values [.731,.269,.881,.5]; modulation factors [1.731,1.269,1.881,1.5]. No node disappears. Output order is original graph order, not sorted top-k.

This is trainable retrieval/linking but not a separate learned ANN search index. The model first encodes all nodes within cap; adaptive retrieval beyond cap remains pending. [[84 - Large schema inference strategy]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
