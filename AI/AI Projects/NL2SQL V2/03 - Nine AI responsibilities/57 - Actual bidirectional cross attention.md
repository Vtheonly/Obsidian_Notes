# Actual bidirectional cross-attention

Given q=[1,T,d] and schema s=[1,N,d], V2 computes qc=q_to_s(q,s,s) and sc=s_to_q(s,q,q), with separate trainable projections. q+qc becomes the final question memory. sc=[1,N,d] represents schema nodes informed by original question features.

Question→schema answers “which schema information helps this token?” Schema→question answers “which question information helps this node?” Their softmax axes differ: N schema keys in first, T question keys in second. At T=12,N=20,H=4, each has 960 scores but organizes them in different axes.

Actual fusion concatenates raw node embeddings, schema self-attention output and sc to compute a per-feature gate. It mixes sc and graph output, not qc. Decoder later has additional cross-attention reads over q and fused s. Those are distinct modules, not reused weights.

**Exercise:** trace q_to_s vs decoder_q: first Q comes from every question token; second Q comes from one decoder state. Output lengths T versus 1. See [[43 - Cross attention numerical alignment]] for numeric calculation.

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
