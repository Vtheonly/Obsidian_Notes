# Multihead attention and masks

For batch-first input [B,T,d], query length T, key length N and H heads, internally projected Q has [B,H,T,d/H], K and V [B,H,N,d/H]. Scores have [B,H,T,N]; softmax over N; head outputs [B,H,T,d/H]; concatenate to [B,T,d], then output linear projection.

V2 defaults d=128,H=4. With 10 question tokens and 40 schema nodes, one cross-attention score tensor has 4×10×40=1600 scalars per example. A schema self-attention score tensor has 4×40²=6400. Relation bias is additive, not an exclusion mask. Padded encoder inputs use attention masks; grammar masks apply later to action logits.

Full attention can attend to all nodes, while graph adjacency defines explicit messages only along graph edges. Distinguish attention `attn_mask` (pairwise bias or restriction) from padding mask (invalid key positions).

MHA with d-dimensional Q,K,V/output matrices has 4d²+4d parameters with biases, so at d=128 it has 66,048. The V2 model uses six such separate blocks. See [[47 - Parameter count by layer]] and [[55 - Relation biased schema attention]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
