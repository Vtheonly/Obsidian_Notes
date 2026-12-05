# Structural tests versus learned ability

Four evidence levels:
1. **Representation:** a gold SQL tree converts into IR and back; validates expressiveness.
2. **Supervision:** target replay reconstructs the tree and losses have finite gradients.
3. **Optimization:** training changes weights and a known example decodes correctly.
4. **Generalization:** a trained model answers independent unseen questions/DBs.

A structural recursive CTE test gives the compiler the correct tree. It cannot establish that the neural decoder can invent that recursive tree from a question. A single-example overfit proves the learning path works but is not a benchmark result. A saved model reload giving same output proves artifact compatibility, not quality.

Current source reports all of levels 1–3 for tested examples; tiny level-4 evaluation reports 0%. Full training, unseen complex structures, robust ranking and calibration remain open. Distinguish test counts from task accuracy: 339 passing tests do not mean 339 correct novel queries.

When reading a new test, ask: is gold supplied at inference? Is the example in training? Is there real execution? Was database held out? Are unsupported/abstentions counted? A correct answer should have independently checked result rows. [[32 - V2 implementation update 2026-12-05]].

## Source snapshot
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
