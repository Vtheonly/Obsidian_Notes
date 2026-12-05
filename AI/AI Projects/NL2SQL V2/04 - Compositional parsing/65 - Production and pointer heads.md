# Production and pointer heads

A production head is fixed-size Linear(d,A): it predicts grammar vocabulary entries, not whole query templates. A terminal head is dynamic: W_p h dot candidate matrix transpose / √d, yielding K scores.

Toy legal actions are SUM, AVG, COUNT with logits [2,1,0]; an invalid node has logit 10. After mask, softmax [0.665,0.245,0.090] ignores the invalid node entirely. If gold SUM, loss 0.408. Without mask the invalid action would dominate.

After selecting a typed leaf, choose among candidates whose kind is legal; e.g. string versus number. The previous leaf embedding is added to the next action's embedding. Thus selecting a value changes later decoder context.

The actual implementation computes pointer logits at every step, but only trains/scores them for terminal actions. It uses a bias-free d→d pointer transform. Candidate indices are local to this question/schema and must match target inventory. Gold pointer -100 signals no terminal loss, not a real candidate. See [[60 - Dynamic terminal candidate inventory]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/grammar.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/grammar.py)
