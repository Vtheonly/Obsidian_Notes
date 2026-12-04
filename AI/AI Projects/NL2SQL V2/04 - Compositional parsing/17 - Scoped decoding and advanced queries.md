---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 17 - Scoped decoding and advanced queries

A grammar state tracks open query scopes, visible relations, aliases, derived output columns and expected field type. A pointer mask excludes bindings not visible in the current scope. A nested query can refer to an outer alias only when correlated references are legal. Alias identity matters even for self-joins.

A recursive CTE defines a named result with an anchor SELECT and a recursive SELECT using the CTE output. The decoder must predict the structure, column compatibility, recursion and joins. The compiler checks shape and resource policy; actual recursion may still be expensive or cyclic. Do not silently insert DISTINCT to change the meaning.

Windows have function, partition keys, order keys, and optional frame. Set operations combine compatible SELECT outputs. Complex expressions have arity and types; e.g. CASE has conditions and branch expressions, CAST has a target type. AND/OR need tree structure to preserve precedence. NULL predicates require IS NULL rather than `= NULL`.

This is why V2 needs hierarchical composition instead of a finite full-plan class. Create supervised action sequences for every supported construct and test combinations never seen as a complete template. Coverage must include both SQL-to-IR and IR-to-SQL paths. [[03 - Advanced SQL structures]] gives the semantic foundations.

## Project references
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
