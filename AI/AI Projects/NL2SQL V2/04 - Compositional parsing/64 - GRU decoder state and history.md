# GRU decoder state and history

Initial h=[1,d] is mean of final question memory q=[1,T,d]. History begins with h[:,None] → [1,1,d]. Previous action=BOS, previous pointer=-100 (no pointer).

At every step:
- previous action embedding [1,d], add previous terminal's c-vector if present;
- query state [1,1,d] reads q, fused schema s and prior decoder history through three separate attention modules;
- concatenate prev,q_context,s_context,tree_context → [1,4d];
- GRUCell updates h → [1,d]; append it to history after advancing grammar;
- production linear outputs [A] logits; pointer projection produces [K] logits.

The recurrent neural history summarizes earlier decisions; the symbolic grammar owns actual fields and stack. Decoder history attention can recover older context without requiring GRU state alone to remember all previous actions.

At d=128 and step 20, history has about 20 vectors of width 128, while input width is always 512. At beam inference, each branch maintains its own state/history and grammar copy. See [[45 - GRU memory and update gate]] and [[65 - Production and pointer heads]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
