# Deployment readiness checklist

Do not promote the existing V1 serving entry point to V2 just because structural or CPU smoke tests pass.

- [ ] Full training on intended BIRD/Spider train splits; independent test results with all denominators.
- [ ] Measured novel schema and complex composition generalization, including recursion.
- [ ] Real verifier ranking and independent query-level calibration; feasible risk policy.
- [ ] T4 FP16/VRAM/latency/throughput acceptance; reproducible resource telemetry.
- [ ] Live private Hugging Face auth/upload/restore/429 recovery using authorized credentials.
- [ ] Explicit support matrix for SQLite, schema-only, PostgreSQL and MySQL; tested driver boundaries.
- [ ] Permission and privacy tests on schema metadata, indexed values and SQL; authentication and authorization fit deployment.
- [ ] Explicit large-schema policy and action/candidate resource limits.
- [ ] Versioned model, grammar, tokenizer, evaluation report, fallback/rollback plan.

A successful SQL compiler test is not a neural accuracy test. Schema-only SQL can compile without execution validation. An answerable tiny subset does not prove production coverage.

The runtime rejects missing training/calibration flags and no-feasible-policy threshold. These are useful guards, not guarantees of semantic safety. Existing V1 remains explicit baseline, not hidden fallback. [[74 - Runtime security and resource contracts]], [[90 - Reading the real V2 benchmark]].

## Source snapshot
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
- [docs/neural-v2-usage.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-usage.md)
- [src/nl2sql/v2/runtime.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/runtime.py)
