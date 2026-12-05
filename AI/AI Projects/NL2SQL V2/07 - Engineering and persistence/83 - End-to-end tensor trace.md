# End-to-end V2 tensor trace

> [!note] Worked shapes, not measured activations
> Use T=12 question tokens, N=7 table/column nodes, E=20 graph edges, K=360 terminal candidates, d=128 and H=4. These lengths are illustrative; the actual smoke used 248 grammar actions and 308 finite symbols, plus dynamic candidates.

| Stage | Input → output |
|---|---|
| Encoder | IDs [1,12] → backbone [1,12,D] → projected q [1,12,128] |
| Node text | token batches → masked mean raw [7,128] |
| Graph | raw, edge_index [2,20], relation IDs [20], confidence [20] → g [7,128] |
| Schema attention | g and relation bias [4,7,7] → s [1,7,128] |
| Bidirectional attention | q and s → qc [1,12,128], sc [1,7,128] |
| Gate | [raw;s;sc] [1,7,384] → fused [1,7,128] |
| Retrieval | [7,386] → 7 logits → modulated fused memory |
| Values | q spans, fused node vectors, grammar embeddings, indexed text → c [360,128] |
| Decoder | h [1,128], three contexts and previous embedding → [1,512] → h′ [1,128] |
| Heads | h′ → action logits [248], pointer logits [360] |
| Compiler | completed legal tree → SQL (no trainable tensors) |
| Verifier | qmean + last h + evidence [1,260] → z → c_logit |
| Calibrate | σ(c_logit/T_temperature) → answer or abstain |

For “Which customers spent more than 1000?” the graph carries customers→orders FK context. Candidate memory contains amount, customer identifiers and numeric 1000. The grammar may construct SUM, grouping and HAVING. The decoder, not the graph or attention alone, chooses these. Correct SQL is shown in [[24 - Complete worked example]]. No actual forward-pass logits are invented.

Every component has a specific boundary: compiler cannot learn, verifier cannot produce missing candidates, calibration cannot fix ordering. See [[31 - Tensor interface reference]] for generic notation, and [[38 - Actual V2 module inventory]] for real module names.

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/runtime.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/runtime.py)
- [docs/verification/neural-v2-cpu.json](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/verification/neural-v2-cpu.json)
