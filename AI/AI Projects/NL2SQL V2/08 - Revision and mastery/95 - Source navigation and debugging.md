# Source navigation and debugging

Read the actual V2 code in this order; skip unrelated framework code at first.

| File | Find and explain |
|---|---|
| v2/graph.py | build_graph; edge types; RelationGraph.forward |
| v2/model.py | encode_ids, _texts, encode_schema, encode |
| v2/model.py | step, teacher, decode, verification_logit |
| v2/grammar.py | dynamic_candidates, targets, legal, terminal_indices, advance |
| v2/ir.py | QueryIR.from_sql/compile, binding canonicalization and validation |
| v2/data.py | recover_records, link_labels, prepare_targets |
| v2/training.py | initialize, train, verifier_samples, compatibility/restore |
| v2/calibration.py | temperature fitting, risk/coverage |
| v2/runtime.py | register_schema, answer, bounded_execute, authenticated app |
| v2/facade.py / scripts/train_v2.py | orchestration, resume and evaluation |
| v2/evaluation.py | denominators, predictions, reported metrics |

Debug method: write input/output types next to every function, then trace one example with breakpoint/logs. Record T,N,K,L; print shape, min/max, finite mask, component losses and action accuracy; inspect candidate coverage before debugging weights. Avoid logging real private database values.

Tests: test_v2_ir.py, test_v2_neural.py, test_v2_training.py, test_v2_runtime.py and test_v2_persistence.py. Read what each asserts, not merely the name. Use the pinned source links below for consistency. [[83 - End-to-end tensor trace]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/grammar.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/grammar.py)
- [src/nl2sql/v2/graph.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/graph.py)
- [src/nl2sql/v2/ir.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/ir.py)
- [src/nl2sql/v2/data.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/data.py)
- [src/nl2sql/v2/training.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/training.py)
- [src/nl2sql/v2/calibration.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/calibration.py)
- [src/nl2sql/v2/runtime.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/runtime.py)
- [src/nl2sql/v2/facade.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/facade.py)
- [src/nl2sql/v2/evaluation.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/evaluation.py)
- [scripts/train_v2.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/scripts/train_v2.py)
