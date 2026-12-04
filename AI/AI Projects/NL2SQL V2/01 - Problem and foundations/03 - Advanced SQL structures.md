---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 03 - Advanced SQL structures

Advanced queries combine basic relational operations, often across multiple scopes. V2 must represent these compositions; V1 excludes many of them.

| Construct | Meaning | Example intent |
|---|---|---|
| Self join | Same table, two independent aliases | Employees and managers |
| Subquery | Query nested inside another | Customers above average spend |
| Correlated subquery | Inner scope refers to an outer binding | Customers with no matching orders |
| Set operations | Combine compatible results | Customers from either branch |
| Window | Compute over related rows without collapsing them | Rank orders by customer |
| CTE | Name an intermediate query | Reuse per-customer totals |
| Recursive CTE | Base case plus recursive expansion | All descendants of a category |
| CASE / CAST | Conditional expression / type conversion | Label orders by value |

`UNION` deduplicates; `UNION ALL` retains duplicates. `IN` and `EXISTS` differ especially with NULL. A window can partition, order, and restrict a frame. A recursive CTE needs an anchor and recursive term, a scoped self-reference and execution limits; adding deduplication changes semantics and must not be automatic.

Think in scopes: an alias is a binding in a particular scope, not simply a string. Two aliases can refer to the same physical table and still be different nodes in a query. A CTE output can be referred to like a virtual table.

**Why separate this chapter:** these rules are prerequisites for the typed grammar; the decoder cannot learn a structure the representation cannot express. [[15 - Typed query representation]] and [[17 - Scoped decoding and advanced queries]].

## Project references
- [docs/architecture.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/architecture.md)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
