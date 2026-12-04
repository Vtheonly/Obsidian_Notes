---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 26 - Database registration and inference

The database registry turns live schema metadata into a SchemaBundle using SQLAlchemy introspection. It records names/types, keys, join edges, descriptions, safe sampled values and a DDL hash. The value index supports retrieval; schema embeddings can be cached when compatible. DDL changes require invalidation, but unchanged DDL does not guarantee unchanged cell values or business descriptions.

The engine exposes `/health`, `/register`, `/query`. A query includes a database ID, question, evidence, permission policy, dialect and execution request. Baseline retrieves, filters allowed tables/value hits, links, checks cache, generates candidates, compiles and dry-runs, ranks and returns or abstains. SQL can be produced without returning rows; internal dry-run checks still occur. Non-SQLite baseline uses EXPLAIN where supported.

V2 should also register schema-only DDL/JSON with no live value index, dynamically bind identifiers, and explicitly distinguish no execution evidence from successful execution. Enforce trusted authentication and database privileges. Cache keys must include schema/model versions, evidence, policy, values/time and dialect; exact same question can mean different things in new context.

This chapter is the plumbing around the learned responsibilities, not a tenth trainable model. [[19 - SQL compiler and safety boundary]].

## Project references
- [docs/architecture.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/architecture.md)
- [src/nl2sql/engine.py](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/src/nl2sql/engine.py)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
