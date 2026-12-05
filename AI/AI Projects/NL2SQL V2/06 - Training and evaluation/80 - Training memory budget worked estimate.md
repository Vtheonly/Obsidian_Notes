# Training memory budget by hand

Reported pretrained CPU V2: 5,316,005 unique parameters. FP32 weights alone ≈21.26 MB decimal; FP16 weights ≈10.63 MB. FP32 parameter + gradient + two Adam moment arrays ≈85.06 MB, excluding allocator overhead, activations, temporary tensors, cached graphs, tokenizer and Python.

For a hypothetical 150M-parameter model, four FP32 arrays use ≈2.4 GB. Mixed precision changes weight/activation storage but can retain FP32 master weights and moments. On a 15 GB GPU, neither estimate guarantees a fit. Schema attention uses N²; decoder unrolls many actions and stores history; training activations may dominate.

Gradient accumulation increases effective batch without simultaneously storing all microbatch activations. Gradient checkpointing recomputes backbone activations during backward. FP16 autocast can reduce memory; BF16 is not a safe assumption on T4. Scaler helps FP16 underflow.

Actual smoke sampled RSS about 634 MB, not peak GPU VRAM. Report model precision, graph sizes, action lengths, max allocated/reserved CUDA bytes and p95 latency on target T4. [[81 - Attention memory and resource limits]].

## Source snapshot
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
- [src/nl2sql/v2/training.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/training.py)
