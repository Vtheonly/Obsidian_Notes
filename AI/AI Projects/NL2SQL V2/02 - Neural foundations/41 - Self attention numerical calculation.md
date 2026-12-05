# Self-attention by hand

Use two tokens and d_k=2. Let Q=K=[[1,0],[0,1]], V=[[2,0],[0,4]]. Scores are QKᵀ/√2 = [[.707,0],[0,.707]]. Row softmax gives [[.670,.330],[.330,.670]] approximately.

Multiply by V: output for token 1 is [.670×2,.330×4]=[1.34,1.32], token 2=[.66,2.68]. Each token incorporates the other token's value features. Actual Q/K/V are learned projections, not necessarily identical to input.

If token 2 is padding, mask column 2 with -∞ before softmax, yielding row [1,0]. Masking after softmax without renormalizing would lose probability mass. The scale √d_k prevents dot products from growing excessively with width.

Multihead attention repeats this with separate projections then concatenates and mixes output. In V2's 128-wide attention blocks with 4 heads, each head has width 32. Backbone heads may have a different width.

A row of attention is a distribution over keys, not a proof of which word caused a decision. [[42 - Multihead attention and masks]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
