# Relational message passing by hand

Actual RelationGraph uses shared W, relation embedding r, gate σ(linear([h_src,h_dst,r])), multiplied by edge confidence c. Message m=W h_src+r. Destination update is LayerNorm(h_dst+Σ w m / max(1,Σw)), where w=gate×c.

Toy d=2: destination h=[1,2]; incoming messages [2,0] with w=.8 and [0,3] with w=.4. Weighted sum=[1.6,1.2], denominator 1.2, aggregate=[1.333,1]. Residual gives [2.333,3], then normalize over features. A confidence .5 with gate .8 yields .4, allowing weaker inferred relations to contribute less.

If total weights <1, denominator is clamped to 1; this prevents tiny weights from being magnified into a full-strength average. Self-edges add a learned self relation in addition to residual.

The code has one RelationGraph block, not a stack of graph convolution layers. Global schema self-attention follows it and can mix non-neighbors. R-GCN and GAT are alternatives, not the actual layer. [[56 - GNN alternatives and design tradeoffs]].

## Source snapshot
- [src/nl2sql/v2/graph.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/graph.py)
