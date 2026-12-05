# Binary cross entropy for ranking

For target y∈{0,1}, BCE=-y log σ(z)−(1−y) log(1−σ(z)). With z=2 and y=1, σ≈.881, loss=.127; with y=0, loss=2.127. Gradient w.r.t. z is σ(z)−y; wrong confident predictions receive larger corrections. Use BCEWithLogits rather than manual sigmoid then log for numerical stability.

V2 sums BCE(verifier_logit,label)+BCE(confidence_logit,label). If verifier z=2 and confidence c=0 for a positive example, combined loss=.127+.693=.820. Loss scale thus differs from single-head BCE. Negative imbalance matters: always negative can look accurate in a bank of mostly negatives; report precision-recall, AUROC and coverage, not only training loss.

Ranking is not trained with a pairwise loss in current code; the per-candidate BCE induces scores that are sorted at inference. Pairwise/listwise ranking could be compared as a future alternative. [[72 - Temperature scaling worked example]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/training.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/training.py)
