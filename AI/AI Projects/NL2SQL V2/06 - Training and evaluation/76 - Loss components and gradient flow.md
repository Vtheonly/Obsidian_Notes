# The actual V2 parser objective

Five losses are summed, with equal explicit weights in current code:
- action: mean masked CE over structural action steps;
- pointer: mean CE over terminal choices;
- value_span: mean start/end CE for pointed question spans;
- linking: BCE-with-logits over schema nodes;
- retrieval: mean negative log-softmax of cosine/0.1 over positive nodes (when positives exist).

Toy action loss .5, pointer .8, span .4, linking .3, retrieval .9 → total 2.9. The averaging denominators differ: actions vs leaves vs spans vs nodes. Equal coefficients do not imply equal gradient magnitudes. If no span exists, that term is differentiable zero. The action/pointer mean losses are distinct from parser_score: negative sum of both divided by number of actions.

Gradients: action and pointer flow through GRU/attention into memories, graph, fusion and shared backbone; linking through MLP and memory, dense loss through cosine; span through span heads and q. Retrieval MLP also affects parser via schema modulation. Verifier/confidence frozen.

The graph is learned indirectly from these losses; no separate FK classification loss is implemented. Print component losses, gradient norms, and validation accuracy separately before reweighting. [[46 - Gradients through shared representations]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/training.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/training.py)
