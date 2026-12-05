# Attention and search complexity

Schema attention: N nodes, d hidden, H heads. Attention scores HN², compute roughly O(N²d) plus projection. At N=512,H=4: 1,048,576 scores, 4 MiB FP32 for one dense tensor. There may be multiple intermediates; optimized kernels change allocation, not mathematical pairwise dependence.

Question-schema cross-attention costs O(TNd); two directions independently. Decoder history attention at step t reads t earlier states, so across L actions total history work is roughly O(L²d), in addition to O(L(T+N)d). Dynamic pointer logits cost O(LKd). Beam width adds repeated decoder states, grammar copies and candidate expansion.

Actual encode caps N=512, K=4096, T=512; decode max 512 actions and timeout; schema graph edge list remains sparse but schema attention bias is dense. Training target max actions defaults 2048, so some train targets may exceed default inference action budget. Measure length distribution and reject/adjust policy transparently.

Large schema retrieval must eventually limit candidate context without silently losing true nodes. See [[84 - Large schema inference strategy]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/grammar.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/grammar.py)
- [src/nl2sql/v2/data.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/data.py)
