---
tags: [nl2sql, study]
status: "Verified baseline + V2 target"
---
# 04 - Neuro-symbolic architecture and V1 versus V2

Neural parts estimate uncertain semantic decisions; symbolic parts enforce exact constraints. A grammar can guarantee legal syntax, but cannot determine whether “revenue” means gross or net. A neural verifier can estimate correctness, but cannot guarantee permission enforcement.

**Verified branch baseline:** BGE-small retrieval, ModernBERT schema linker, hashed-word linear query-plan classifier, SQLGlot compiler, ModernBERT verifier. V1 has a finite catalog (default maximum 256 plus abstention) and typed slot binding. It cannot reliably compose unseen full query shapes.

**V2 design:** shared compact encoders, schema graph, cross-attention, learned fusion, dynamic pointers, grammar-constrained compositional decoder, learned grounding and ranking, calibrated verifier. The inspected branch adds the handoff and persistence changes, not these neural V2 implementations. This vault teaches them as the intended architecture. Exact decoder hidden sizes, layer count and model sharing are open design choices.

Nine AI responsibilities are not necessarily nine separately loaded models. A shared encoder and several prediction heads can implement multiple responsibilities. Some tasks are trained jointly; others may be trained separately.

**Constraints:** no general-purpose LLM or free-form SQL text generation; target comfortably below 500M unique parameters if feasible, hard ceiling about 1B; T4-class ~15 GB memory budget. Preserve V1 as an explicit baseline, never a concealed fallback.

Next: [[05 - End-to-end map]].

## Project references
- [docs/architecture.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/architecture.md)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
- [configs/default_train.yaml](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/configs/default_train.yaml)
