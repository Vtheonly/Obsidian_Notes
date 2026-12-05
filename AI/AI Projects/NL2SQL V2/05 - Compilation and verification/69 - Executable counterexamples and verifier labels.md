# Executable counterexamples and verifier labels

Verifier labels come from executing reference SQL and candidate SQL, then checking result equivalence. Actual V2 training bank includes gold, decoder-generated candidates (small bounded beam) and controlled AST mutations: swapping columns, reversing GT/LT, SUM→AVG, MAX→MIN, changing numeric literals, flipping sort and adding false predicate.

Suppose gold SUM(amount)=30 for rows 10,20. AVG mutation returns 15, so negative. If table has one row, SUM=AVG and mutation is labeled positive by execution equivalence. Mutation type alone is not a correctness label.

Invalid/unexecutable candidates are skipped in verifier training; the runtime also rejects failed execution when live DB available. This means bank is conditional on executable, groundable candidates, not every possible parser mistake. The current bank may be dominated by mutations if decoder produces few valid queries.

Train/validate on disjoint databases and report bank size, positive ratio and fraction model-generated. Challenge with harder negatives involving nulls, joins and grain. V2 verifier cannot learn an error type absent from its examples. [[70 - Actual verifier MLP and confidence head]].

## Source snapshot
- [src/nl2sql/v2/training.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/training.py)
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
