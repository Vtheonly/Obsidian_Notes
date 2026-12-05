# Design a feature generalization benchmark

Make held-out databases and questions whose compositional patterns differ from training. Example: train separate GROUP BY/HAVING examples and simple EXISTS examples; test a query combining group filtering and correlated EXISTS. Do not count new aliases alone as novel composition.

| Feature | Independent test scenario |
|---|---|
| Self-join | employee-manager hierarchy |
| Nested / correlated | products above each category average |
| Windows | running totals and rank within account |
| Sets | UNION vs UNION ALL with duplicates |
| Recursive CTE | descendants in unseen organization tree |
| Join ambiguity | billing vs shipping address |
| Literal grounding | differently cased values and normalized numbers |
| SQL semantics | nulls, empty groups, many-to-many fanout |

Use seeded generated DBs plus human-authored questions and independent expected rows; vary schema/table names, size, and values. Ensure cycles/timeouts are tested separately from recursive-query meaning. Freeze train/validation/calibration/test splits before tuning. Avoid paraphrases of same database/query leaking across sets.

Measure each feature by total questions, IR representation, grounded target coverage, decoded valid candidate rate, oracle execution recall, top-ranked accuracy, abstention and resource use. This is a proposed evaluation suite, not a claim the repo contains all tests. [[94 - Advanced SQL capstone with oracle]].

## Source snapshot
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
- [src/nl2sql/v2/evaluation.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/evaluation.py)
