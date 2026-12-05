# Join decisions and aliases

A join tree needs left and right relations, join type, predicate and binding names. For employees(id,manager_id,name), employee and manager are separate instances of the same physical table: `FROM employees e JOIN employees m ON e.manager_id=m.id`. Using e.id=e.manager_id would test something different.

Graph FK edges encode which physical columns are plausibly related. The model attends to that graph and predicts Join/Column/Identifier/condition actions. Current V2 does not implement an independent trained join-path ranking head; structural action and pointer supervision carry that responsibility. No automatic join synthesis should substitute for ambiguous intent.

Two possible foreign keys from orders to customers (billing and shipping) are both schema-valid. Test questions explicitly referencing billing vs shipping and a deliberately ambiguous prompt. If confidence is insufficient, abstain.

Repeated physical column names are deduplicated as terminal candidates; alias bindings and final scope validation disambiguate SQL structure, but the embeddings may still lose node specificity. Future scoped candidate keys could include physical identity and scope. [[60 - Dynamic terminal candidate inventory]], [[18 - Join paths and cardinality]].

## Source snapshot
- [src/nl2sql/v2/grammar.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/grammar.py)
- [src/nl2sql/v2/graph.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/graph.py)
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
