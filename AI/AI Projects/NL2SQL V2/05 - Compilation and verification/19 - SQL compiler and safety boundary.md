---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 19 - SQL compiler and safety boundary

The compiler is deterministic, not another learned model. It takes a typed query candidate, verifies legal scopes and identifiers, converts to SQLGlot AST, serializes to the target dialect, and applies security policy. Reject unknown columns/tables, disallowed references, unsafe functions, multi-statements, mutations and invalid constructs. Quoting or parameters must prevent literal injection.

Permissions come from trusted server identity/policy, never solely from caller-provided allowlists or neural scores. Check both table and column access; enforce database privileges and RLS where available. Value lookup and verifier context must not leak forbidden data. A read-only connection and resource limits provide defense in depth.

SQLite baseline executes read-only candidates with `PRAGMA query_only` and a statement gate/timeouts; other registered DBs may use EXPLAIN-only checks. Dialect transpilation is not proof of live compatibility. V2 calls for explicit PostgreSQL/MySQL integration, scoped CTE/alias validation and secure registration/query authentication. Schema-only mode cannot supply execution evidence without a DB.

A valid AST is not necessarily semantically correct. A perfectly legal query can count the wrong records. That is why [[20 - SQL verification and ranking]] is separate. Compiler changes must preserve semantics: any default LIMIT or automatic rewrite should be explicit.

## Project references
- [docs/architecture.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/architecture.md)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
- [src/nl2sql/engine.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/engine.py)
