# Comparing V1 and V2 fairly

| Mechanism | V1 | V2 |
|---|---|---|
| Retrieval | BGE + BM25, fixed blend | shared encoder + learned MLP + dense auxiliary |
| Linking | separate ModernBERT marker heads | graph-conditioned node scores |
| Parser | hashed features, whole-plan classes | attention-conditioned GRU, grammar actions and dynamic pointers |
| Structure | single SELECT catalog, limited joins | versioned expression tree and more constructs |
| Verifier | separate ModernBERT scorer | shared representations + MLP + confidence head |
| Calibration | fitted temperature, threshold/margin | fitted temperature, empirical risk/coverage threshold |

Benchmark the same database-disjoint training and test records, encoder budget or clearly declared model IDs, evidence settings, epoch/update/compute budget, hardware, precision, timeout, execution policy and row limits. Include unsupported and abstained questions in overall accuracy. Compare both complete systems and parser oracle candidate recall; do not compare V2 raw search latency to V1 cached SQL lookup.

The actual tiny smoke comparison reports 0/8 each split and full abstention for both. This does not establish V2 superiority or inferiority at useful training scale. Architecture has increased representational flexibility; learned accuracy still needs evidence.

A useful report includes cost per correct answer, coverage at fixed risk, parameter and memory counts, accuracy by structure/DB family and p50/p95 latency. R-VES and schema recall fields require actual computation, not default zeros. [[90 - Reading the real V2 benchmark]].

## Source snapshot
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
- [docs/verification/neural-v2-cpu.json](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/verification/neural-v2-cpu.json)
- [src/nl2sql/v2/evaluation.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/evaluation.py)
