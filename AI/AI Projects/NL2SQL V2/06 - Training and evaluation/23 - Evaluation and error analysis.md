---
tags: [nl2sql, study]
status: "Evaluation methodology + historical reported baseline"
---
# 23 - Evaluation and error analysis

Execution accuracy compares candidate result to reference result, with appropriate ordering and duplicate semantics. Count abstentions and unsupported questions in the overall denominator. Report schema recall, coverage (answered/all), conditional accuracy (correct/answered), AST/action/slot accuracy, literal accuracy, validity, calibration, latency p50/p95, peak CPU RAM/GPU VRAM and artifact size. Compare V1 and V2 on the same data/hardware/precision and policy.

Example: 100 questions, 70 answered, 56 correct. Coverage 70%, conditional accuracy 80%, overall execution accuracy 56%. A high conditional score can hide poor coverage. A syntactically valid query is not necessarily correct; an execution match can occur by coincidence.

The earlier small V1 CPU run reported 0/12 execution accuracy, 87.5% table recall, 636 ms median inference, about 3.13 GB RAM; its finite plan classes did not cover validation shapes. These are historical reported figures, not re-measured here and not V2 performance.

Error attribution: missing required schema → retrieval/linking; wrong literal → grounding; wrong tree/operator → parser; invalid/unsafe → compiler; correct candidate present but not chosen → verifier; overconfident wrong result → calibration. Track oracle candidate recall to distinguish parser failures from ranking failures.

Test real held-out databases, compositional novelty, recursive hierarchy, self-joins, windows, nulls, duplicate rows, ambiguous paths and timeouts. Do not claim V2 success until real trained weights and execution results demonstrate it.

## Project references
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
- [docs/architecture.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/architecture.md)
