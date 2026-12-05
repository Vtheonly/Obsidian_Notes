# From benchmark records to supervised examples

Each raw record includes question, SQL, database ID/path, source and optional evidence. V2 reuses base acquisition and SchemaBundle/value caches, then recover_records reloads raw rows omitted by V1. Matching cached records can supply previously computed value matches.

Split original training databases by seeded DB IDs into training and validation. Official dev records remain test for this pipeline. Debug caps take subsets, so always record actual denominator. V2 checks no train/val DB ID overlap.

For every record:
1. Concatenate question and evidence; enumerate dynamic candidates without gold literals.
2. Build canonical QueryIR from SQL.
3. Replay structural actions and typed terminal pointers against grammar; verify reconstructed IR equals target.
4. Derive table/column relevance from scoped SQL traversal; build schema graph.
5. Cache versioned target/graph; report failures and reasons.

Representable SQL may still be ungroundable: gold value “Y” may not appear in question/candidates. Distinguish IR coverage from grounded target coverage. Unsupported records do not train parser, but remain in evaluation denominator. Cache identity includes SQL, question, values, schema and versions. [[77 - Teacher forcing and exposure bias]].

## Source snapshot
- [src/nl2sql/v2/data.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/data.py)
- [src/nl2sql/v2/grammar.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/grammar.py)
- [src/nl2sql/v2/evaluation.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/evaluation.py)
