---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 31 - Tensor interface reference

These are **illustrative V2 interfaces**, not fixed repository tensor specifications. B=batch, T=question tokens, N=schema nodes, d=hidden size, K=value candidates, A=legal action vocabulary size, L=decoder steps, C=candidate queries.

| Component | Input | Output |
|---|---|---|
| Question encoder | IDs [B,T], mask | [B,T,d] |
| Schema encoder | node token batches | [B,N,d] |
| Relation graph | nodes, typed edges | [B,N,d] |
| Cross-attention | question + schema states | [B,T,d], optional reverse [B,N,d] |
| Link/fuse | contextual nodes + retrieval/evidence scalars | [B,N] scores; fused [B,N,d] |
| Literal extractor | token states / retrieved values | [B,T] start/end; [B,K] scores |
| Decoder | context + partial tree | per-step action [B,A], pointer [B,N], value [B,K] logits |
| Compiler | typed AST candidates | SQL + validation metadata |
| Verifier | question, schema, candidate, evidence | [B,C] logits |
| Calibration | logits + threshold/margin policy | scores, return/abstain |

Variable-length schemas/actions need masks; beam search adds a beam axis or flattens it into batch. A node pointer is local to the registered schema and scope, not a global classifier ID. In V1 the actual parser input is [B,2048] hashed features, and output is [B,number_of_plans+1].

For a toy T=8, N=20, d=64, cross-attention has 160 token-node scores per head before batching. A pointer head returns 20 node scores for each legal pointer step. Neither requires fixed names learned at training time. See [[08 - Cross-attention and dynamic alignment]] and [[16 - Grammar-constrained compositional parsing]].
