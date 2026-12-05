# Teacher forcing and exposure bias

Training supplies the correct previous action and pointer at every step. Example target sequence A,B,C: model predicts A from BOS, then predicts B from gold A, then C from gold B, regardless of its earlier predictions. It receives supervised gradients at all steps.

At inference the history contains model predictions. If it chooses A′, it may enter a grammar state where gold B isn't legal. This train/inference mismatch is exposure bias. High teacher-forced action accuracy need not produce valid complete trees.

For an illustrative independent 98%-accurate per-action model, probability of 100 correct actions in a row is .98^100≈13.3%. Real errors are correlated and alternative trees may be equivalent, so this is an illustration, not a measured V2 probability.

V2 uses the same GrammarState in target replay, teacher forcing and beam decoding. This prevents mismatched action definitions but does not eliminate exposure bias. Scheduled sampling, curriculum and search-aware training are potential experiments, not implemented defaults.

Measure exact action-sequence reconstruction, valid beam rate, first-error location and oracle execution candidate recall. [[85 - Diagnose an empty candidate beam]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/grammar.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/grammar.py)
