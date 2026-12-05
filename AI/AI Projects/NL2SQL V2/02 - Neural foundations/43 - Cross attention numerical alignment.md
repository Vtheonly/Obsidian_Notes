# Cross-attention by hand

Question token “spent” projected query q=[1,0]. Two schema keys: amount=[2,0], city=[0,2]. Values: amount=[3,1], city=[0,4]. With width 2, scaled scores [1.414,0] yield weights [.804,.196]. Context = .804[3,1]+.196[0,4]=[2.412,1.588].

In the reverse direction each schema node has a query and attends over the question's tokens. That produces a different matrix and different output: forward [T,N], reverse [N,T], with independently trained projections. It is not simply transposing forward weights, since row normalization and parameters differ.

Actual V2: q_to_s(q,s,s) returns [1,T,d]; add it to q. s_to_q(s,q,q) returns [1,N,d] using the original q; fusion uses this and graph features. These operations happen before retrieval modulation.

The resulting vectors encode alignment, not chosen SQL identifiers. Pointer and action heads make later decisions. [[57 - Actual bidirectional cross attention]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
