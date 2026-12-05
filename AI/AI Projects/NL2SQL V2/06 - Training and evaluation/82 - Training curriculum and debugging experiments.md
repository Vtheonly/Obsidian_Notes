# A practical training curriculum

1. Structural label audit: count raw/IR/grounded records by SQL construct and length; identify missing literal and unsupported grammar reasons.
2. Tiny overfit: one example, then 8–32 diverse examples; require valid decoded SQL and correct execution, not only lower teacher loss.
3. Held-out databases: progressively larger BIRD/Spider training, same fixed splits; monitor exact actions, pointer accuracy, candidate oracle recall and execution.
4. Complex curriculum: joins, aggregates, subqueries, windows, recursive CTEs, then mixed unseen compositions.
5. Mine real model negatives after parser has meaningful coverage; train verifier and fit calibration on separate data.
6. Evaluate full risk/coverage and deployment performance; ablations compare every component.

This is a recommended experimental sequence, not implemented curriculum automation. The current stage selector is parser/verifier/calibration/all; each can resume compatible artifacts. If zero valid candidates, investigate parser and search before spending many epochs on verifier. If valid but wrong, improve supervision and grounding.

Do not use held-out test to tune threshold/hyperparameters. Use fixed seeds and report multiple runs when feasible. [[90 - Reading the real V2 benchmark]].

## Source snapshot
- [docs/neural-v2-usage.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-usage.md)
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
- [src/nl2sql/v2/training.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/training.py)
