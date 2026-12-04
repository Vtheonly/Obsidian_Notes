---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 22 - Datasets labels and training losses

BIRD and Spider provide natural-language questions, databases/schemas and reference SQL; BIRD may provide evidence. The pipeline acquires data, builds schema/value caches, creates records and split manifests. Preserve original examples and record unsupported labels rather than hiding them. Split by database; for V2 also evaluate held-out structural compositions and schema families. Do not use dev/test gold to build training vocabularies, templates or thresholds.

| Task | Training signal |
|---|---|
| Retrieval | positive table/column vs distractors; contrastive CE |
| Language / schema / graph / fusion | auxiliary relevance labels, downstream gradients |
| Literal | span start/end and value-pointer CE |
| Decoder | gold AST actions and scoped pointers |
| Verifier | correct/incorrect candidates, hard negatives |
| Calibration | held-out correctness labels |

A possible V2 objective is $L=\lambda_a L_{action}+\lambda_p L_{pointer}+\lambda_v L_{value}+\lambda_s L_{schema}+\lambda_o L_{operator}$. Cross-entropy is $-\log p(y)$ for a correct class; BCE handles multiple independent yes/no labels. Weights λ control relative influence. Mask padding and unavailable labels; normalize losses fairly. Backpropagation computes gradients, AdamW updates trainable parameters, validation checks generalization.

Current pipeline stages are embedder → linker → parser → verifier; calibration is part of verifier training. V2 may share encoders and train multiple heads jointly; the handoff does not specify an exact schedule. Use teacher forcing, optional scheduled sampling, hard negatives and CPU overfit tests before expensive training. [[25 - Model inventory and memory budget]].

## Project references
- [src/nl2sql/pipeline.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/pipeline.py)
- [src/nl2sql/training/trainer.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/training/trainer.py)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
- [configs/default_train.yaml](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/configs/default_train.yaml)
