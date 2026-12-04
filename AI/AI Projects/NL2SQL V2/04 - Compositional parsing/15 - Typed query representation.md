---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 15 - Typed query representation

SQL is hierarchical. An AST is a tree of operations; an intermediate representation (IR) is a typed, versioned form designed for the model and compiler. It separates query meaning from SQL syntax and dialect.

For our example, an illustrative IR is:
```yaml
select:
  - column: [c, name]
  - aggregate: {op: SUM, column: [o, amount], alias: total}
from: {table: customers, alias: c}
joins:
  - {type: INNER, table: orders, alias: o, on: [c.id, o.customer_id]}
group_by: [c.id, c.name]
having: {op: GT, left: {sum: o.amount}, right: {number: 1000}}
```
This is a teaching notation, not the repository's exact schema. Every field has a type and legal children: comparison requires expressions, a table reference needs a valid binding, aggregate requires an operand (or allowed star). A scoped pointer identifies a runtime object, not a SQL text fragment.

Gold SQL → SQLGlot AST → resolve aliases/scopes/types → canonical IR → action labels. Reverse: IR → validated AST → dialect SQL. Round-trip tests should compare semantics, not only strings, because equivalent SQL can look different.

V1 abstracts full single-scope plans with slots and limited tables; V2 requires a new IR representing nested scopes and composition. Bounds on nodes, depth and actions prevent unbounded structures. [[16 - Grammar-constrained compositional parsing]].

## Project references
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
- [docs/architecture.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/architecture.md)
- [src/nl2sql/compiler/query_plan.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/compiler/query_plan.py)
