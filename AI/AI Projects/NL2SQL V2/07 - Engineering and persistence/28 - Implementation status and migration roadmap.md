---
tags: [nl2sql, study]
status: "Repository inspection and roadmap"
---
# 28 - Implementation status and migration roadmap

Source inspected: [work/neural-compositional-v2 branch](https://github.com/Vtheonly/nl2sql_engine/tree/work/neural-compositional-v2), compared to main base `017a43d54d7652561f94b3d1b02f2084610cd82f`. Comparison showed 8 commits ahead and 0 behind at inspection. The changes cover persistence and the V2 handoff, not a replacement neural decoder. Branch is mutable; re-audit before expanding implementation-specific notes.

| Stage | Acceptance target |
|---|---|
| P0 | Persistence recovery, CI and HF rate-limit fault tests |
| P1 | Typed IR, scoped SQL round trips, label coverage, new cache namespace, V1 benchmark |
| P2 | Encoder + graph + pointer decoder, loss, beam, save/load, CPU overfit and real-data smoke |
| P3 | Advanced SQL constructs, corpus, learned retrieval/grounding, resource bounds |
| P4 | Verifier/calibration, strict E2E, schema-only, dialect/security tests, full benchmark |

**Currently inspected:** baseline retrieval/linker/parser/verifier code and persistence work. **Target:** all nine learned V2 responsibilities integrated. **Unverified:** precise architecture, trained V2 weights, held-out complex execution accuracy and live private Hub round trip. No exact model widths, graph depth or decoder layer counts are asserted. Do not conflate a design note with a working implementation.

Keep existing source unchanged while studying. When expanding this vault, create new notes in the relevant chapter, link them from its index, and label corrections explicitly rather than duplicating or rewriting existing notes. [[29 - Source code reading guide]].

## Project references
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
- [docs/persistent-training.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/persistent-training.md)
- [docs/architecture.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/architecture.md)
