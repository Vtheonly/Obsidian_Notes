# Diagnose an empty candidate beam

A runtime reason such as no_valid_v2_candidate does not identify the root cause. Separate stages in logs:
| Probe | Question |
|---|---|
| IR coverage | Can gold SQL be represented? |
| Candidate grounding | Are every required identifier/literal available? |
| Teacher forcing | What first action/pointer is mispredicted? |
| Free decoding | How many branches end, time out or hit action cap? |
| Compilation | Which completed trees violate scope/type/permission? |
| Execution | Which valid SQL fails or returns wrong rows? |
| Ranking | Was a correct candidate present but ranked lower? |
| Policy | Was a correct top candidate refused by threshold? |

An infeasible calibration policy returns early and does not even call decoder, so normal abstention is not evidence that raw beams are empty. Inspect a diagnostic decoder run separately with trained model and authorized schema, not by disabling production safety.

If teacher-forced accuracy rises while complete beams remain empty, consider exposure bias, action length, weak masks or poor search. Measure search under a fixed time budget at several beam sizes. The verified smoke reported no valid held-out V2 candidate; do not infer the same after every future training run.

Log aggregate reasons, timings and counts, not sensitive question/value strings. [[77 - Teacher forcing and exposure bias]], [[66 - Beam search numerical trace]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/runtime.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/runtime.py)
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
