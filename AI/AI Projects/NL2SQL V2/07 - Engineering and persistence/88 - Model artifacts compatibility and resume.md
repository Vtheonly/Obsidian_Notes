# Model artifacts, compatibility and resume

The V2 model directory contains encoder config, tokenizer, weights.pt and v2.json (IR/grammar versions, actions, terminal keys, hidden/heads/dropout, parameter report). from_pretrained constructs architecture from saved encoder config, verifies grammar/action/terminal compatibility, then loads tensors. Buffers carry training/calibration flags.

V2 structural target cache lives in preprocessing/v2/structural; fixed schema embeddings in preprocessing/v2/embeddings; remote training in training/neural-v2. Training uses a distinct local neural_v2 directory; existing V1 acquisition/schema/processed assets remain reusable if compatible.

Compatibility fingerprint includes train/validation records (excluding local DB paths), schema bundles, backbone config, V2 width/heads/dropout, tokenizer serialization, selected training settings, seed, code/dependency versions. Epoch count intentionally excluded to permit extension; completion marker also checks epochs. Different identity is rejected rather than deleting old state.

Restore compares parser/verifier checkpoint progress and calibration presence; preserves newer local state. Runtime schema memory key includes bundle, model revision and code. Since backbone/graph weights affect cached vectors, embeddings cannot be reused across incompatible trained models.

Remote quota handling, local durable cache and manifests are explained in [[27 - Hugging Face persistence and reproducibility]]. Offline fault injection is reported passing; actual private Hub roundtrip and quota recovery remain pending.

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/training.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/training.py)
- [src/nl2sql/v2/runtime.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/runtime.py)
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
