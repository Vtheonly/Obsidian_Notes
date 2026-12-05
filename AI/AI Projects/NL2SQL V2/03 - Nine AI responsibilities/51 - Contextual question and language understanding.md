# Contextual question representation

Input is question plus optional evidence separated by a newline. The shared backbone produces [1,T,D], projection maps to q=[1,T,128]. It contextualizes “more than”, “per”, negation and entity phrases, but does not emit a separate intent label.

Next the question attends to schema, and the result is added to q. Decoder attention reads q at every step; span heads read q at token positions; the retrieval branch uses mean(q); verifier uses mean(q) too. Gradients from action, pointer, linking, dense and span objectives can shape the representation in parser training.

Example: “average salary per department” and “departments with salaries above average” share words but require distinct tree compositions. Encoder context is useful only if the learned heads can exploit it. The model does not explicitly compute logical scope at the token encoder; exact scope is represented in the query tree and checked in compilation.

**Limitation:** no dedicated temporal-intent head or gold operator labels beyond action supervision are shown in current code. The ability to reason about “last month” must be measured, not assumed. [[76 - Loss components and gradient flow]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/runtime.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/runtime.py)
