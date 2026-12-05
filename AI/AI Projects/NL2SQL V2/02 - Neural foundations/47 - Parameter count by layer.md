# Parameter count by layer

Use d=128, H=4, R=9 relation types, A actions, S terminal symbols, D backbone width. The exact A/S depend on grammar and SQLGlot version.

| Module | Count formula |
|---|---|
| Projection | Dd+d |
| RelationGraph | d²+Rd+3d+1+2d |
| Relation attention bias | RH |
| Six MHA blocks | 6(4d²+4d) |
| Fusion + norm | 3d²+d+2d |
| Retrieval MLP | (3d+2)d+d+d+1 |
| Action/terminal embeddings | (A+S)d |
| GRUCell | 15d²+6d |
| Production | dA+A |
| Pointer | d² |
| Span heads | 2(d+1) |
| Verifier MLP | (2d+4)d+d+d+1 |
| Confidence | 4 |

Example: six attention modules = 396,288 parameters; graph message module = 18,177 at d=128, R=9. Counts exclude buffers, tokenizer and activations. The reported tiny-backbone total 5,316,005 includes a 4,385,920-parameter backbone; the rest is 930,085. This is for the reported environment, not universal.

Inspect actual `parameter_report()` and compare named children with your checkpoint's v2.json. No guessing ModernBERT parameter total from the tiny smoke. [[80 - Training memory budget worked estimate]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/graph.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/graph.py)
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
