# Actual V2 module inventory

The `NeuralParser` is a PyTorch module containing the shared backbone and specialized trainable heads. Defaults: hidden d=128, heads=4, dropout=.1. Backbone hidden width D is read from its configuration; the pretrained smoke used bert-tiny, not ModernBERT.

| Named child | Shape / role |
|---|---|
| encoder, projection | D → d per token |
| graph, relation_bias | gated messages + relation-specific attention bias |
| schema_attention, q_to_s, s_to_q | three multihead attention modules |
| fusion, fusion_norm | 3d→d gate then LayerNorm |
| retrieval | (3d+2)→d→1, GELU |
| actions, terminal_symbols | learned embeddings for grammar symbols |
| decoder | GRUCell(4d,d) |
| decoder_q, decoder_s, decoder_tree | three attention reads |
| production, pointer | d→A; d→d bias-free |
| span_start, span_end | d→1 each |
| verifier | (2d+4)→d→1 |
| confidence | 3→1 |

Buffers: training-update counters, fitted temperature, calibrated flag, threshold. Buffers are saved with weights but not gradient-trained. There is no LM output vocabulary for SQL text. Unique parameter report counts the shared encoder once. [[47 - Parameter count by layer]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
