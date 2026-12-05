# Schema node encoding and pooling

For customers(id,name) and orders(id,customer_id,amount), V2 creates seven nodes: two tables and five columns. Each text includes names and metadata, e.g. “column orders.amount DECIMAL nullable=False pk=False unique=False”. Table and column descriptions can add business semantics.

Tokenize each node text independently. For three tokens with projected vectors [1,2], [3,4], [0,0] and mask [1,1,0], masked mean is [2,3], not [1.33,2]. For N nodes and external width d=128, raw memory has shape [N,128]. Shared encoder weights are used for all node texts.

Graph metadata is separate from textual meaning. Ownership and FK edges are built from SchemaBundle, not guessed by attention. Node order must agree with dynamic candidate node indices and link labels. The implementation enumerates table then its columns in each pass.

The graph excludes actual raw values by default; supplied indexed candidates use other embeddings. Schema texts truncate at 96 tokens, so long descriptions may lose details; question length instead has explicit rejection. [[53 - Schema graph construction]].

## Source snapshot
- [src/nl2sql/v2/graph.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/graph.py)
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/grammar.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/grammar.py)
