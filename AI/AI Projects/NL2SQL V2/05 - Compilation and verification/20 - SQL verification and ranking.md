---
tags: [nl2sql, study]
status: "Verified baseline + V2 target"
---
# 20 - SQL verification and ranking

**Responsibility 8: decide which candidate is most likely to answer the question.** Inputs: question, schema, SQL/tree candidate, execution summary and (V2 target) parser likelihood, graph/linking scores, and other learned evidence. Output: correctness score or ranked candidates.

Actual ModernBERT verifier formats question + candidate SQL + execution summary + schema text. It extracts the first token's hidden vector, applies dropout 0.1 and a linear scalar head; training uses BCE-with-logits. It scores each candidate with sigmoid after temperature scaling. The engine ranks by these scores and can reject failed execution. Without verifier weights, baseline uses heuristic scores 0.85 for OK and 0.15 for failure; strict V2 should abstain instead.

Positive training pairs are correct candidates; hard negatives include queries that execute but have wrong filters, joins, grouping, NULL handling or recurrence. Execution agreement with reference is useful but can be accidental on one database instance. Include adversarial fixtures and diverse values.

A V2 ranker may learn to combine parser likelihood with semantic-match and execution features; train on V2-generated candidates to match real inference distributions. It does not repair an invalid query magically or make a wrong candidate correct. If all candidates are bad, it must be able to abstain. [[21 - Confidence calibration and abstention]].

## Project references
- [src/nl2sql/models/verifier.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/verifier.py)
- [src/nl2sql/engine.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/engine.py)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
