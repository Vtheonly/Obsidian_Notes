---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 27 - Hugging Face persistence and reproducibility

Training artifacts are not just weights: raw dataset archives (only when licensing permits), extracted databases, schemas, value indexes, processed record shards, split manifests, tokenized inputs, model artifacts, optimizer/scheduler/scaler/RNG states, logs, evaluation results and config snapshots. Each has compatibility requirements.

The inspected persistence branch implements private Hugging Face storage, manifests and checksum verification, local caches, checkpoint/resume and progress reporting. HF_TOKEN comes from Colab Secrets/environment; do not serialize credentials. No Google Drive integration in the new workflow. A checkpoint records epoch/batch position and optimizer/RNG state so training can resume, but only verified remote uploads survive loss of local disk.

Content-based fingerprints should incorporate dataset, schema, tokenizer, model, grammar version and relevant code. Cache stable preprocessing; do not cache dynamic trainable activations as if fixed. Separate V1 and V2 parser targets and optimizer state; reuse compatible raw/schema/linker assets with explicit validation. V2 verifier must retrain on new candidates.

Handoff records HF 429 commit-quota incident: batching 16 artifacts, retaining local completed work and flushing at boundaries were introduced, but full live recovery was not proven. Distinguish local complete vs remotely verified. Back off respecting limits, coalesce uploads, preserve checksum-valid data, and test interrupted uploads and resume. No raw private DB value upload by default.

## Project references
- [docs/persistent-training.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/persistent-training.md)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
- [src/nl2sql/pipeline.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/pipeline.py)
