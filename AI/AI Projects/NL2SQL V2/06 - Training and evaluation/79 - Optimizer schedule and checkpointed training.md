# Optimizer schedule and resumable training

Backpropagate loss, accumulate gradients, clip gradient norm if configured, then AdamW updates parameters. Adam tracks moving mean m and squared mean v of gradients; bias-corrected update is roughly θ←θ−lr*m̂/(√v̂+ε)−lr*weight_decay*θ. Learning-rate warmup avoids abrupt large updates; subsequent scheduler controls step size.

V2 reuses the existing generic training loop, with each parser/verifier DataLoader using batch_size=1 because graph/action/candidate lengths vary. With grad_accum_steps=4, four sample passes usually contribute to one optimizer update (last partial batch handling depends on loop). Do not multiply by configured batch_size=8 as if V2 loader used it.

The checkpoint needs model and buffers, optimizer, scheduler, scaler, RNG, epoch and consumed batch position. Save model-only weights for inference, but optimizer state is needed to resume exact training. Completion markers allow compatible stage reuse.

Reported forced interruption test matched resumed and uninterrupted tensors. This is an offline proof for tested configuration, not universal distributed/GPU reproducibility. Checkpoint cadence and uploads determine how much work can survive runtime loss. [[27 - Hugging Face persistence and reproducibility]].

## Source snapshot
- [src/nl2sql/v2/training.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/training.py)
- [src/nl2sql/training/trainer.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/training/trainer.py)
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
