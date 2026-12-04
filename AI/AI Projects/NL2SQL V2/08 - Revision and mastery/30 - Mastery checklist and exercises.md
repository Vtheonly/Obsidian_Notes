---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 30 - Mastery checklist and exercises

Use retrieval practice rather than memorizing names. Explain each concept without the note, then verify.

- [ ] Write SQL for row filtering, group filtering, a left join, a correlated subquery, a window and a recursive hierarchy.
- [ ] Explain why NL2SQL needs schema and values, not only a question.
- [ ] Derive dimensions for self-attention and question-to-schema cross-attention with T=8, N=20, d=64.
- [ ] Explain retrieval vs linking vs pointer selection; calculate cosine of [1,0] and [1,1].
- [ ] Draw a graph with two FK paths and explain why the shortest can be wrong.
- [ ] Explain the input/output of all nine responsibilities, without calling them nine separate models.
- [ ] Convert a small SQL query to an IR and sequence of legal grammar actions.
- [ ] Compare fixed plan classification with compositional parsing on an unseen combination.
- [ ] Design two executable wrong-SQL negatives and a test fixture that exposes them.
- [ ] Compute overall accuracy, coverage and conditional accuracy; explain calibration.
- [ ] Estimate FP16 weight memory and explain why training needs more.
- [ ] Explain what can and cannot be safely reused from V1 checkpoints.
- [ ] Trace which parts are actually implemented vs planned.

Answers to dimension exercise: self-attention scores 8×8, cross-attention scores 8×20; with value width 64, context output 8×64. Cosine is $1/\sqrt2\approx0.707$. For 100 examples, 40 answered and 30 correct: 40% coverage, 75% conditional and 30% overall accuracy.

Capstone: use the worked example, add a second table of payments and design a query whose fan-out could produce the wrong revenue. Specify how you would train and test V2 to avoid it.
