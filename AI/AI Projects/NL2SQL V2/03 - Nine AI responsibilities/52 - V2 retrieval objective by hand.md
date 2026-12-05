# V2 retrieval and linking objectives by hand

The retrieval branch emits one logit per schema node. Gold SQL is traversed to label referenced tables and physical columns, in graph node order. With N=3, labels [1,0,1] and relevance logits [2,-1,0], probabilities [.881,.269,.5]. BCE averaged across nodes ≈(.127+.313+.693)/3=.378.

The dense auxiliary loss instead uses cosine scores divided by 0.1. If cosines [.3,.1,.2], scaled logits [3,1,2] have log-softmax [-.408,-2.408,-1.408]. Average over positive nodes 1 and 3 gives .908. This trains the shared representation; the MLP BCE trains relevance.

Unlike V1, V2 does not hard-prune based on these scores. It multiplies fused node vectors by 1+sigmoid(score), giving scale [1,2]. Thus a low-score node is still available; relevance influences attention/pointer memory rather than excluding it.

Potential weakness: the contrastive loss treats all other nodes as denominator competitors even if two are relevant. Averaging positive targets mitigates but does not eliminate competition. Measure retrieval recall at k, ranking and end-to-end ablations. [[86 - Ablation experiments]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/data.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/data.py)
