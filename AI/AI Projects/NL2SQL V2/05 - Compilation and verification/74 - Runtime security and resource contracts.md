# Runtime security and resource contracts

V2 requires trained parser, trained verifier and fitted calibration flags. Then checks feasible threshold, registered schema, resource caps, and compiles each candidate using table/column policies. With an authorized SQLite path, bounded read-only execution rejects failures and result overflow. Schema-only path may produce SQL but cannot return actual rows.

API requires a bearer token supplied by NL2SQL_API_TOKEN or explicit server config; /register and /query authenticate, /health exposes state. API registration accepts a SchemaBundle JSON and rejects replacement of existing registration. Live paths and permission policies are server-side. Public DDL endpoint and live PostgreSQL/MySQL validation remain pending.

Bounds currently include schema 512 nodes, candidates 4096, question 512 tokens, default 512 decode actions, default timeout 10s, SQLite execution timeout 3s and max rows 50,000. Finite aliases c0…c63/a0…a63 and grammar depth 64 limit expressive coverage. No hidden V1 fallback.

Security validation is not semantic correctness. Audit permission-filtered schema/value context as well as final SQL, and avoid exposing unauthorized metadata. A shared bearer token alone is not fine-grained multi-user authorization. [[87 - Deployment readiness checklist]].

## Source snapshot
- [src/nl2sql/v2/runtime.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/runtime.py)
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/ir.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/ir.py)
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
