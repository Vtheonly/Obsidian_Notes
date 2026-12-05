# Reading the actual benchmark — 2026-12-05 snapshot

These are repository-reported measurements, not tests rerun by this vault.

| Evidence | Result | What it establishes |
|---|---|---|
| Local regression | 339 passed | tested contracts and structural correctness |
| Single example optimization | 160 steps, 7.3756→1.5680 loss, correct executed SQL and reload | real optimization and memorization |
| Pretrained Spider CPU smoke | 8 train + 8 validation, disjoint DBs; 8/8 grounded each | small-label pipeline works |
| Parser | train 7.88750, val 7.28576; 2 optimizer steps | one epoch ran |
| Verifier | 35 train (8 positive), 30 val; loss 1.23683/1.25998 | candidate training path ran |
| Calibration | T=1.1910, ECE=.0106, Brier=.1997 | fit-set calibration metrics only |
| Policy | threshold 1.0, infeasible | no accepted answering policy |
| V1 and V2 | 0/8 internal val, 0/8 Spider dev each; 100% abstention | no measured quality gain |

The raw candidate bank illustrates why calibration alone is insufficient: highest ~17 of 30 candidate probabilities are all wrong (risk 1.0 through coverage .5667). Low ECE can occur because probabilities are clustered around base rate, even with poor ranking. V2 raw held-out search had no valid candidate. Reported median ~7.2–7.6s is from attempted search before the new infeasible-policy short circuit, not production useful-answer speed.

Parameter report: 5,316,005 unique, shared encoder 4,385,920, projection 16,512, graph 18,177, six MHA blocks 396,288, GRU 246,528. CPU sampled RSS 634 MB is not peak VRAM. No CUDA or private HF credential was available to the reported experiment.

Conclusion: **implementation exists, pipeline is testable, real held-out utility remains unproven.** Full training may improve results; no guarantee. [[92 - Structural tests versus learned ability]].

## Source snapshot
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
- [docs/verification/neural-v2-cpu.json](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/verification/neural-v2-cpu.json)
