# V2 implementation update — 2026-12-05

> [!important] Read before the original notes
> [[04 - Neuro-symbolic architecture and V1 versus V2]] and [[28 - Implementation status and migration roadmap]] describe the earlier snapshot. This update supersedes their implementation-status statements, not their underlying theory. The earlier files are preserved.

The V2 branch is now 10 commits ahead of main at inspection, with a real `src/nl2sql/v2/` package. Source snapshot: `98722f2aec1e77792285b7f75f243c0bb8c7949e`.

| Responsibility | Actual implementation |
|---|---|
| Retrieval | cosine auxiliary loss and learned retrieval MLP |
| Language | shared pretrained encoder, projection, question-to-schema attention |
| Schema | same encoder over node text, graph and schema attention |
| Graph | relation embeddings, gated message aggregation |
| Fusion | sigmoid vector gate, normalization, relevance modulation |
| Values | dynamic typed candidates and neural span/pointer scoring |
| Parsing | GRUCell, attention to question/schema/history, grammar productions and terminal pointers |
| Verification | MLP over question and final decoder state + execution features |
| Calibration | confidence linear head, fitted temperature and empirical risk threshold |

These are code paths, not nine independent models. All nine have trainable or fitted mechanisms. The default serving entry point remains V1. Experimental V2 uses hidden width 128 and four heads by default, not an unspecified decoder any longer. See [[38 - Actual V2 module inventory]].

**Evidence:** source verification report records 339 local tests, CPU optimization on one example, a pretrained tiny Spider smoke with 8 train + 8 validation records, and 0/8 held-out execution accuracy on each of internal validation and Spider dev. It does not establish useful generalization. [[90 - Reading the real V2 benchmark]].

Open [[00 - NL2SQL V2 advanced roadmap]] next.

## Source snapshot
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
