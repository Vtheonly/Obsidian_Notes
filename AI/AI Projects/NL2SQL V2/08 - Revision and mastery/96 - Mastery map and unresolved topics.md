# Mastery map and unresolved topics

You have understood this project when you can reconstruct its design without opening code, then inspect code to verify your explanation.

- [ ] Explain intent vs syntax, relational grain, nulls, alias scopes and equivalence.
- [ ] Draw exact V2 shared encoder/projection, graph, relation bias, two-direction attention, gate, retrieval MLP and candidate memory.
- [ ] Derive a tiny attention, graph aggregation, fusion, pointer and loss example.
- [ ] Explain 128-wide external heads versus backbone-specific dimensions; compute parameter counts.
- [ ] Trace one decoder action, terminal pointer, GRU state, history and grammar stack; explain beam ranking.
- [ ] Trace gold SQL to labels, parser losses, verifier BCE and calibration policy; identify frozen parameters at each stage.
- [ ] Diagnose 0% accuracy using coverage, raw beam, rank and policy probes rather than assuming one failure.
- [ ] Explain why compiler, auth, permissions and resource checks remain deterministic.
- [ ] Design fair V1/V2 tests, ablations and an unseen recursive SQL capstone.
- [ ] Explain artifact versioning, checkpoint restoration and HF limitations.

Open engineering questions: full benchmark training; adaptive schema expansion; complete partial scope/type masks; identifier deduplication and richer value normalization; learned complex queries; actual T4 performance; stronger verifier, independent calibration; real private Hub recovery; broader dialect and security coverage. These are not hidden missing lessons: they are unresolved project implementation/acceptance questions.

When the engine changes, add dated notes beside the existing chapter, preserve original explanations and link superseding corrections. Start at [[00 - NL2SQL V2 advanced roadmap]]; revisit [[32 - V2 implementation update 2026-12-05]] before making claims.

## Source snapshot
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
