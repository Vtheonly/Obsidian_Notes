---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 29 - Source code reading guide

Read code only after the conceptual chapters. Start with the interfaces: what goes in, what shape it has, what comes out, and whether that transformation is learned or deterministic.

| File | What to look for |
|---|---|
| `config.py` / default YAML | model IDs, thresholds, training and hub config |
| `retrieval/schema_retriever.py` | DenseTableEncoder.encode, HybridSchemaRetriever.retrieve |
| `models/schema_linker.py` | format_inputs, marker states, BCE, prune_schema |
| `models/structured_parser.py` | feature hash, learned catalog, slot grounding |
| `compiler/query_plan.py` | V1 abstraction and exclusions |
| `compiler/sql_compiler.py` | AST validation and join/security policy |
| `models/verifier.py` | format_pair, scalar logits, temperature |
| `engine.py` | answer: exact inference handoffs |
| `training/trainer.py` | stage training, negatives, calibration |
| `pipeline.py` | prepare_data, train, evaluate, artifact lifecycle |

Read the V2 handoff for proposed replacements and migration gates. Do not expect the current fixed-plan parser to contain the future cross-attention/graph/action decoder. As V2 is implemented, add notes per module describing exact tensors, attention masks, trainable heads, config, losses and checkpoint compatibility; link those to conceptual chapters without replacing theory.

**Self-test:** trace one question from register to response, identify where gradients exist, and find where policy enforcement occurs. Then explain which parts V2 changes and which remain deterministic.

## Project references
- [src/nl2sql/retrieval/schema_retriever.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/retrieval/schema_retriever.py)
- [src/nl2sql/models/schema_linker.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/schema_linker.py)
- [src/nl2sql/models/structured_parser.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/structured_parser.py)
- [src/nl2sql/models/verifier.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/models/verifier.py)
- [src/nl2sql/engine.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/engine.py)
- [src/nl2sql/training/trainer.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/training/trainer.py)
- [src/nl2sql/pipeline.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/pipeline.py)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
