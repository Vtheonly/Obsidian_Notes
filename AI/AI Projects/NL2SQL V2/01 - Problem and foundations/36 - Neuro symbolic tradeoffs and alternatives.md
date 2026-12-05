# Neuro-symbolic tradeoffs

| Design | What it learns | Main weakness |
|---|---|---|
| Template classifier (V1) | whole plan class | unseen combinations |
| Free-text LLM | next text token | hallucinated identifiers, costly/unsafe output |
| V2 structural decoder | production and dynamic terminal decisions | long action sequences and difficult search |
| Pure hand-written rules | nothing statistical | brittle paraphrases and domain shifts |

V2 uses an encoder (not a general-purpose LLM generator) and a recurrent structural decoder. It is generative over a bounded formal structure, not generative over unconstrained SQL text. This distinction matters: grammar limits which action is possible; semantic supervision determines which is preferable.

Tradeoffs: separate retrieval can reduce cost but destroy recall; retaining all nodes protects recall within explicit bounds but has quadratic attention cost. Shared encoder reduces duplicate parameters but can create gradient interference. A verifier adds cost yet can select a better candidate; if no correct candidate exists, no verifier can recover it. A confidence threshold sacrifices coverage for safety.

Evaluate each tradeoff on identical data and resource policies, not parameter count alone. [[89 - Compare V1 and V2 fairly]].

## Source snapshot
- [docs/neural-v2-usage.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-usage.md)
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
