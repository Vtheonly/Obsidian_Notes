---
tags: [nl2sql, study]
status: "Verified baseline + V2 target"
---
# 21 - Confidence calibration and abstention

**Responsibility 9: make score magnitudes meaningful.** A classifier's raw logit is not a trustworthy probability by itself. Temperature scaling fits a positive scalar T on held-out examples:
$$p=\sigma(z/T)$$
If z=2, T=1 gives p≈0.881; T=2 gives p≈0.731. Positive temperature preserves order while adjusting confidence. Fit by minimizing validation negative log-likelihood; never calibrate on final test labels.

Reliability diagram: group probabilities into bins and compare average confidence with observed correctness. Expected calibration error (ECE) weights absolute bin gaps by bin frequency. Brier score averages $(p-y)^2$. Calibration can fail under new schemas/domain shifts.

Baseline defaults: confidence threshold 0.45, top-vs-second margin 0.05, reject failed execution and flagged ambiguity. Current cache hit can return 0.99 by heuristic, not a calibrated guarantee. V2 should calibrate decisions for its real candidate generator, strict missing-weight policy, and report accuracy vs coverage. A calibrated estimate of 0.8 still means possible failure.

Abstain when no safe candidate, missing required weights, ambiguity, or low confidence. A human clarification such as “gross or net revenue?” can be better than guessing. [[23 - Evaluation and error analysis]].

## Project references
- [src/nl2sql/models/verifier.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/verifier.py)
- [src/nl2sql/engine.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/engine.py)
- [configs/default_train.yaml](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/configs/default_train.yaml)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
