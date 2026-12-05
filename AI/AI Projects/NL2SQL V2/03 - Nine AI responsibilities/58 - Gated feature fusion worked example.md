# Gated feature fusion

Actual fusion gate u=σ(W[raw;s;sc]+b) has shape [1,N,d]. Mixed output is LayerNorm(u⊙sc+(1−u)⊙g). It is elementwise, not one scalar per node. raw and s influence the gate; sc and graph g are the values being mixed.

Toy d=3: g=[2,0,1], sc=[0,4,1], u=[.75,.25,.5]. Mixture=[.5,1,1]. LayerNorm centers/scales per node. If u approaches 1, question-conditioned schema dominates; if near 0, relational graph dominates.

Retrieval is a second stage of fusion: an MLP reads qmean, fused node, raw node, cosine, lexical overlap. The relevance logit scales fused memory by 1+sigmoid. Thus the model learns fusion in both representation and score domains.

No hardcoded 0.45/0.55 V1 weights are used here. Explicit indexed values do not feed the retrieval MLP directly as a separate scalar in current V2; they are candidate embeddings for decoder pointers. Do not confuse the original V2 design diagram with actual code. [[59 - Retrieval MLP numerical dimensions]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
