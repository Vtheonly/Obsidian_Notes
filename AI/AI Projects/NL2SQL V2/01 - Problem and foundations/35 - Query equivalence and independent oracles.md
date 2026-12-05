# Query equivalence and independent oracles

Execution equivalence means two queries return equivalent rows on a particular database instance. Semantic equivalence means they agree on every valid database satisfying the constraints. The first is measurable, the second is stronger and often difficult to prove.

Example: a table with amounts 5,5 makes SUM(amount)=10 and COUNT(*)*5=10. Add an amount 7; the outputs diverge (17 versus 15). A verifier label based on one fixture can therefore be noisy. Use independent expected outputs and counterexample databases.

SQL results are bags by default: [A,A,B] differs from [A,B]. Without ORDER BY, row order should normally not determine equivalence. With meaningful ordering, preserve it; tie handling requires care. NULL, float precision, collation and dialect can affect comparison. The repository uses its existing result-equivalence helper; do not assume every equivalence edge case is solved.

**Practice:** design one dataset distinguishing SUM vs AVG, INNER vs LEFT, and COUNT(*) vs COUNT(column). See [[23 - Evaluation and error analysis]] and [[91 - Design a feature generalization benchmark]].

## Source snapshot
- [src/nl2sql/v2/training.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/training.py)
- [src/nl2sql/v2/evaluation.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/evaluation.py)
