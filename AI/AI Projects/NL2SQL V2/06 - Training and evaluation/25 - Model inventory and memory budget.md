---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 25 - Model inventory and memory budget

| Baseline component | Actual default / shape |
|---|---|
| Dense encoder | BAAI/bge-small-en-v1.5; normalized first-token vector |
| Schema linker | answerdotai/ModernBERT-base; two scalar heads |
| Parser | linear classifier on 2048 hashed features; max 256 plans + abstain |
| Verifier | answerdotai/ModernBERT-base; first-token scalar head |
| Calibration | one fitted temperature buffer |

Full default parser head has $(2048+1)\times257=526593$ parameters. Actual catalog can be smaller. The two ModernBERT instances are separate in the baseline unless explicitly shared; V2 proposes compact shared/reused encoders and new graph/cross-attention/structural heads. Do not infer exact V2 layer counts, model size or total parameter count from its nine responsibilities.

Parameter count is only one memory term. FP16/BF16 weights need about 2 bytes each, FP32 about 4. Training also stores gradients, optimizer moments and activations; sequence length affects attention memory (dense score matrix scales quadratically). AdamW usually has two moment buffers; precision and master weights affect footprint. 500M FP16 weights alone ≈1 GB, not a training-memory estimate.

Mixed precision, gradient accumulation (effective batch ≈ microbatch × accumulation × devices), gradient checkpointing (recompute activations), sequential stages and cached frozen embeddings help fit T4 ~15 GB. T4 does not natively support BF16; choose supported precision. Measure unique parameters, actual peak memory, latency and accuracy. V2 target <500M if feasible, ~1B hard ceiling. [[22 - Datasets labels and training losses]].

## Project references
- [configs/default_train.yaml](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/configs/default_train.yaml)
- [docs/architecture.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/architecture.md)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
- [src/nl2sql/models/schema_linker.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/schema_linker.py)
- [src/nl2sql/models/verifier.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/verifier.py)
- [src/nl2sql/retrieval/schema_retriever.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/retrieval/schema_retriever.py)
