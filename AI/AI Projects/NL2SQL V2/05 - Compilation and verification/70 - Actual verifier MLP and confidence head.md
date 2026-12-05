# Actual verifier MLP and confidence head

Unlike V1's separate ModernBERT cross-encoder verifier, V2 reuses parser representations. Input: mean q [1,d], candidate final decoder state [1,d], three execution features (success, log1p(row count), schema-only flag), and parser score. Concatenate [1,2d+4]=[1,260] → Linear(260,128) → GELU → Linear(128,1) → verifier logit z.

A separate confidence head receives [z,parser_score,execution_success] and produces a scalar c. Both train with BCE; confidence receives gradient through z as well because no detach occurs. Verifier training freezes shared encoder/decoder; candidate states are computed with teacher-forced structural actions.

Example success=1, rows=9 gives log1p=ln(10)≈2.303, schema-only=0. These features do not contain full result rows. The candidate tree is encoded implicitly in decoder state; the verifier is not a full independent proof of semantic correctness.

Runtime ranks by sigmoid(confidence/temperature), not raw verifier logit. Schema-only inference has no execution proof and uses distinct features; training mostly executable examples may cause distribution shift. [[71 - Binary cross entropy worked example]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/training.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/training.py)
- [src/nl2sql/v2/runtime.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/runtime.py)
