# Schema graph construction

`build_graph` creates ordered node texts, edge index [2,E], type IDs [E], and confidence [E]. Nine relations: self, contains, belongs, pk, fk, fk_reverse, inferred, inferred_reverse, unique.

Example: customer table node 0, id node 1, order table node 2, customer_id node 3. Ownership: 0→1 contains, 1→0 belongs; 2→3 contains, 3→2 belongs. PK edge 0→1 is separate from contains. FK 3→1 plus reverse 1→3; direction reflects the stored left/right edge. Every node has a self-edge. Declared and inferred edge types differ.

An edge index is a pair of integer arrays, not a dense adjacency matrix. For edges 0→1 and 2→3, src=[0,2], dst=[1,3]. Message aggregation uses dst as the receiving node. Multiple relations between same pair are separate edges in graph aggregation.

Confidence of inferred FK is metadata from introspection, not a learned correctness probability. Composite constraints are not represented as composite identities currently. Current graph has tables/columns only; CTE and aliases live in the symbolic IR rather than being added as learned graph nodes. [[54 - Relational message passing by hand]].

## Source snapshot
- [src/nl2sql/v2/graph.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/graph.py)
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
