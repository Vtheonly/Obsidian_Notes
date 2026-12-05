# Beam search numerical trace

Greedy decoding picks the highest-probability legal action at each step, but that can lead to an invalid completed tree. Beam search retains several partial trees. V2 default beam 4; each step expands up to beam_size legal actions, and for terminal actions up to beam_size typed pointers. Scores accumulate action and pointer log probabilities.

Toy width 2: first choices A=.6, B=.4. Next legal action probabilities under A=.3/.7 and under B=.9/.1. Best joint paths A→2=.42, B→1=.36, A→1=.18, B→2=.04. Retain the two strongest. If A later compiles invalid, B may survive. Greedy can fail despite good local scores.

Code ranks partial/finished by cumulative score divided by steps (mean log probability), deduplicates by SQL and returns top beam. This normalization changes preference toward length; not a calibrated probability. Timeout (default 10s), max actions 512 and grammar depth bound limit search.

Every completed tree is compiled and invalid candidates discarded. Beam is approximate, so zero candidates may reflect search failure, model errors or grammar coverage. [[85 - Diagnose an empty candidate beam]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/runtime.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/runtime.py)
