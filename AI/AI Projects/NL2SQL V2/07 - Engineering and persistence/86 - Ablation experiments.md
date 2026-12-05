# Ablation experiments: isolate each component's benefit

An ablation removes or replaces a component to measure its contribution while holding other factors constant. Design independent experimental variants: no graph messages; no relation bias; no cross-attention; gate replaced by simple residual; no relevance modulation/auxiliary retrieval loss; no span auxiliary loss; greedy vs beam; raw parser rank vs verifier; calibrated vs uncalibrated ranking.

Do not merely zero a module at inference and declare its learned value: this introduces distribution shift. Retrain relevant variants from same seed/initialization, same dataset, same optimizer budget and validation protocol. Report parameter/time differences. Keep test set held out; use several seeds when feasible.

Measure label coverage (unchanged grammar should preserve it), schema recall, oracle beam execution, ranking quality, selective accuracy vs coverage, latency and memory. For graph ablation, separately measure multi-hop joins. For span ablation, measure literal grounding. For verifier, condition on correct candidate available. These isolate different causal mechanisms.

Current report does not contain full ablation evidence. The experiment design is a learning and future engineering guide, not a claimed result. [[89 - Compare V1 and V2 fairly]].

## Source snapshot
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
