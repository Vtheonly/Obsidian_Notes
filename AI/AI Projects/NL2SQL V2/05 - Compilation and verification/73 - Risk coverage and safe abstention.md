# Risk, coverage and safe abstention

Risk = wrong among answered / answered = 1−conditional accuracy. Given candidate probabilities [.99,.97,.91,.7,.4] with labels [1,1,0,1,0], threshold .97 accepts 2/5, risk 0; .91 accepts 3/5, risk 1/3; .7 accepts 4/5, risk 1/4. Largest feasible coverage under a risk target is not necessarily lowest threshold if risk is nonmonotonic.

Actual V2 iterates thresholds at observed probabilities; chooses maximal coverage satisfying empirical target accuracy .95 and min_answers=20 by default. If none feasible, threshold=1.0 and runtime immediately abstains. A tiny calibration set may make policy infeasible even with high probabilities.

Reported Spider smoke: 30 candidates, T=1.1910, Brier .1997, ECE .0106 on fitting set; policy infeasible, threshold 1.0. Thus normal V2 answer short-circuits. These candidate-level metrics do not guarantee query-level 95% correctness. Need independent DB-held-out calibration/test and uncertainty intervals.

Do not lower threshold merely to hide abstention: measure underlying candidate quality and decide acceptable risk. [[90 - Reading the real V2 benchmark]].

## Source snapshot
- [src/nl2sql/v2/calibration.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/calibration.py)
- [src/nl2sql/v2/runtime.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/runtime.py)
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
