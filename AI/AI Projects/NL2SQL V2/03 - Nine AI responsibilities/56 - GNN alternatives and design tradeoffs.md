# GNN alternatives — understand why this graph is compact

GCN: average neighbor features with a shared transform; simple, but edge meaning can vanish. R-GCN: separate relation transformations W_r; powerful but can multiply parameters. GAT: learn neighbor importance through attention; standard GAT doesn't automatically distinguish typed relations. A relational Transformer uses learned pairwise relation bias.

Actual V2 combines shared message transform + learned relation embeddings + per-edge sigmoid gate + declared/inferred confidence + dense relation-biased attention. Shared transforms keep size small, while relation embeddings distinguish ownership and foreign keys.

This is not a standard R-GCN or GAT implementation. You could compare a relation-free baseline, gate-free baseline or no-graph baseline, keeping encoder, data, action grammar and training steps equal. Count graph parameters and measure FK-bridge recall, join accuracy, held-out execution and runtime. A larger graph is not automatically better.

One-hop explicit messages may be insufficient for long join paths. Global attention provides another path but doesn't guarantee correct semantic join ranking. V2 currently learns joins through structural actions; a distinct path-ranking head is not implemented. [[68 - Join decisions and aliases]].

## Source snapshot
- [src/nl2sql/v2/graph.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/graph.py)
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
