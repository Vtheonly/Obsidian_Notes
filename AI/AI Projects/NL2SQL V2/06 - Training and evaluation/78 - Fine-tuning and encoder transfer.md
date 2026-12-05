# Fine-tuning and encoder transfer

V2 initializes from an existing saved V2 model if present; otherwise from saved V1 linker encoder/tokenizer if available; otherwise from configured pretrained encoder. V1 linker head and optimizer are not the V2 parser. Reusing encoder weights transfers text/schema representations, not structural decoding ability.

Example: encoder config D=128 and V2 d=128: projection is still a learned affine map, with 16,512 parameters. New graph, attention, GRU, pointers and grammar heads have their own initial weights. The actual smoke used bert-tiny and 248 actions (31,744 / 128) and 308 terminal symbols (39,424 / 128) in that environment.

Parser stage enables gradients on the parser/backbone but freezes verifier/confidence. Verifier stage freezes all then unfreezes only its two heads. If parser training is extended, verifier/calibration validity is reset and prior verifier checkpoints archived to prevent restoring stale encoder weights.

A model change or incompatible tokenizer requires a new run identity; epochs may extend compatible runs. Warm-start tests should compare parameter shapes and transferred count. Do not mix old optimizer moments with new heads. [[88 - Model artifacts compatibility and resume]].

## Source snapshot
- [src/nl2sql/v2/training.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/training.py)
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [docs/verification/neural-v2-cpu.json](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/verification/neural-v2-cpu.json)
