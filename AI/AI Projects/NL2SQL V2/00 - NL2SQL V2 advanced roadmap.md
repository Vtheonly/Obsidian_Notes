# NL2SQL V2 — advanced learning roadmap

> [!important] Start here for the expanded vault
> The original 42 files are preserved. Their design-only status statements are historical: read [[32 - V2 implementation update 2026-12-05]] first. The actual V2 engine source inspected for this expansion is pinned at commit `98722f2aec1e77792285b7f75f243c0bb8c7949e`. The architecture is implemented experimentally; held-out accuracy is not established. All new notes distinguish actual source, toy calculations and future work.

## How to study
Use this roadmap instead of treating the initial foundation index as complete. Read the original chapter index, then its expansion in order. Work the numerical examples yourself. The earlier [[START HERE]] remains valid for the foundational curriculum; this guide adds depth and dated corrections without rewriting those lessons.

## 01 - Problem and foundations

Original foundation: [[Index - 01 - Problem and foundations]]

- [ ] [[32 - V2 implementation update 2026-12-05]]
- [ ] [[33 - Meaning versus SQL syntax]]
- [ ] [[34 - SQL logic and nulls worked example]]
- [ ] [[35 - Query equivalence and independent oracles]]
- [ ] [[36 - Neuro symbolic tradeoffs and alternatives]]
- [ ] [[37 - Follow one question without code]]

## 02 - Neural foundations

Original foundation: [[Index - 02 - Neural foundations]]

- [ ] [[38 - Actual V2 module inventory]]
- [ ] [[39 - Tokenizers offsets and special tokens]]
- [ ] [[40 - Pretrained BERT and ModernBERT roles]]
- [ ] [[41 - Self attention numerical calculation]]
- [ ] [[42 - Multihead attention and masks]]
- [ ] [[43 - Cross attention numerical alignment]]
- [ ] [[44 - Linear layers GELU and layer normalization]]
- [ ] [[45 - GRU memory and update gate]]
- [ ] [[46 - Gradients through shared representations]]
- [ ] [[47 - Parameter count by layer]]

## 03 - Nine AI responsibilities

Original foundation: [[Index - 03 - Nine AI responsibilities]]

- [ ] [[48 - Bi encoder BGE and contrastive retrieval]]
- [ ] [[49 - BM25 and lexical features numerical example]]
- [ ] [[50 - Schema node encoding and pooling]]
- [ ] [[51 - Contextual question and language understanding]]
- [ ] [[52 - V2 retrieval objective by hand]]
- [ ] [[53 - Schema graph construction]]
- [ ] [[54 - Relational message passing by hand]]
- [ ] [[55 - Relation biased schema attention]]
- [ ] [[56 - GNN alternatives and design tradeoffs]]
- [ ] [[57 - Actual bidirectional cross attention]]
- [ ] [[58 - Gated feature fusion worked example]]
- [ ] [[59 - Retrieval MLP numerical dimensions]]
- [ ] [[60 - Dynamic terminal candidate inventory]]
- [ ] [[61 - Literal spans and candidate scoring]]

## 04 - Compositional parsing

Original foundation: [[Index - 04 - Compositional parsing]]

- [ ] [[62 - Query IR and SQLGlot expression trees]]
- [ ] [[63 - Grammar stack and legal action trace]]
- [ ] [[64 - GRU decoder state and history]]
- [ ] [[65 - Production and pointer heads]]
- [ ] [[66 - Beam search numerical trace]]
- [ ] [[67 - Scope masking and post validation]]
- [ ] [[68 - Join decisions and aliases]]

## 05 - Compilation and verification

Original foundation: [[Index - 05 - Compilation and verification]]

- [ ] [[69 - Executable counterexamples and verifier labels]]
- [ ] [[70 - Actual verifier MLP and confidence head]]
- [ ] [[71 - Binary cross entropy worked example]]
- [ ] [[72 - Temperature scaling worked example]]
- [ ] [[73 - Risk coverage and safe abstention]]
- [ ] [[74 - Runtime security and resource contracts]]

## 06 - Training and evaluation

Original foundation: [[Index - 06 - Training and evaluation]]

- [ ] [[75 - From BIRD and Spider to structural supervision]]
- [ ] [[76 - Loss components and gradient flow]]
- [ ] [[77 - Teacher forcing and exposure bias]]
- [ ] [[78 - Fine-tuning and encoder transfer]]
- [ ] [[79 - Optimizer schedule and checkpointed training]]
- [ ] [[80 - Training memory budget worked estimate]]
- [ ] [[81 - Attention memory and resource limits]]
- [ ] [[82 - Training curriculum and debugging experiments]]

## 07 - Engineering and persistence

Original foundation: [[Index - 07 - Engineering and persistence]]

- [ ] [[83 - End-to-end tensor trace]]
- [ ] [[84 - Large schema inference strategy]]
- [ ] [[85 - Diagnose an empty candidate beam]]
- [ ] [[86 - Ablation experiments]]
- [ ] [[87 - Deployment readiness checklist]]
- [ ] [[88 - Model artifacts compatibility and resume]]

## 08 - Revision and mastery

Original foundation: [[Index - 08 - Revision and mastery]]

- [ ] [[89 - Compare V1 and V2 fairly]]
- [ ] [[90 - Reading the real V2 benchmark]]
- [ ] [[91 - Design a feature generalization benchmark]]
- [ ] [[92 - Structural tests versus learned ability]]
- [ ] [[93 - Numerical problem set with answers]]
- [ ] [[94 - Advanced SQL capstone with oracle]]
- [ ] [[95 - Source navigation and debugging]]
- [ ] [[96 - Mastery map and unresolved topics]]

## Recommended final review

- [[83 - End-to-end tensor trace]] — architecture integration.
- [[90 - Reading the real V2 benchmark]] — evidence and limitations.
- [[93 - Numerical problem set with answers]] and [[94 - Advanced SQL capstone with oracle]] — test understanding.
- [[96 - Mastery map and unresolved topics]] — completion and future expansion.

This expansion documents current code; no new engine training was performed. Future lessons should be added to these chapters as the project advances. See [[MAINTENANCE]].
