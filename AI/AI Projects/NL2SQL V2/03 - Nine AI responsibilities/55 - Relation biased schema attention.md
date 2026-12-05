# Relation-biased schema attention

After graph update g=[N,d], V2 creates bias [H,N,N]. For each edge src→dst, bias[:,dst,src] is learned from relation type. Then schema_attention uses g as query, key and value; result s=[1,N,d].

Toy attention scores for node dst over three source nodes: [0.3,0.3,0.3]. Adding FK bias +1 to source 2 gives [0.3,1.3,0.3], softmax [.212,.576,.212]. The relation biases attention without prohibiting non-neighbors. A negative learned bias can discourage a relation.

Important implementation detail: multiple graph edges with identical (dst,src) positions write into the same dense bias cell; do not assume all relation biases sum. Graph message aggregation handles those edges separately. This is a candidate audit issue for composite PK/unique/contains edges.

N=512,H=4 means 1,048,576 bias scalars before other attention intermediates. Sparse graph messages are O(E d) for gathering/aggregation, plus projection compute; attention's pairwise score cost scales as N². [[81 - Attention memory and resource limits]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/graph.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/graph.py)
