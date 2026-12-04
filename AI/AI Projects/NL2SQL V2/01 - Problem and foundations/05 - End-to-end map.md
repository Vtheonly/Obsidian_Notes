---
tags: [nl2sql, study]
status: "Verified baseline + V2 target"
---
# 05 - End-to-end map

```mermaid
flowchart TD
 Q[Question and evidence] --> QE[Question encoder]
 S[Registered schema and metadata] --> SE[Schema encoder]
 S --> G[Relation graph]
 Q --> R[Lexical and dense retrieval]
 S --> R
 Q --> VAL[Value candidates and spans]
 S --> VAL
 R --> F[Learned feature fusion and schema linking]
 QE --> X[Cross-attention]
 SE --> X
 G --> X
 X --> F
 VAL --> F
 F --> DEC[Grammar-constrained structural decoder]
 X --> DEC
 VAL --> DEC
 DEC --> IR[Typed candidate query trees]
 IR --> C[Deterministic compiler and security]
 C --> EX[Read-only execution or dry run]
 EX --> VER[Learned verifier and ranking]
 C --> VER
 Q --> VER
 VER --> CAL[Calibration and abstention]
 CAL --> OUT[SQL or clarification]
```

This is a **conceptual V2 target**, not a claim of implemented modules or an exact scheduling contract. Retrieval may use precomputed schema embeddings; linking and fusion can interact rather than form a rigid linear chain. The decoder consumes representations, dynamic schema candidates, grounded value candidates, scope state and earlier actions. It outputs trees, not SQL words. The verifier consumes multiple candidate representations and execution evidence.

The existing engine follows a simpler concrete chain: retrieval → allowlist → linker → cache or parser → compiler → execution/dry run → verifier → threshold/margin → response. It can return SQL without returning rows, although candidate execution may occur internally.

Follow the next chapters in numerical order, then replay [[24 - Complete worked example]].

## Project references
- [src/nl2sql/engine.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/engine.py)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
- [docs/architecture.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/architecture.md)
