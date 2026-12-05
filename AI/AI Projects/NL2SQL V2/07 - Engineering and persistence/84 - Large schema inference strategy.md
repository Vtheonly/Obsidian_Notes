# Large schema inference strategy

Current V2 does not prune nodes from learned retrieval. It refuses >512 schema nodes, rather than silently throwing away tables. This protects correctness within its bounds but leaves enterprise-scale schemas unsupported.

A possible adaptive system (not implemented): cheap cached bi-encoder/lexical shortlist → graph expansion for bridges and foreign keys → contextual reranking → structural decode → expand if uncertainty or no valid candidates. Track each dropped required node during evaluation. An ANN index may accelerate first-stage search; a sparse/hierarchical graph attention design may reduce contextual cost.

Consider 3,000 nodes and cap 512. Choosing top 512 by lexical overlap could omit a junction table whose name is not mentioned. Expand via key relationships before applying strict budget. If still impossible, abstain with explicit reason.

Do not use gold schema during production inference. Evaluate recall@k for tables and columns, FK-path recall, fraction hitting cap, end-to-end accuracy and latency. Current learned modulation [1,2] retains all nodes, not a learned top-k mechanism. [[52 - V2 retrieval objective by hand]], [[81 - Attention memory and resource limits]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/runtime.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/runtime.py)
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
