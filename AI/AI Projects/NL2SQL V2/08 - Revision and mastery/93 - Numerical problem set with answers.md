# Numerical problem set

Try before reading answers. Each task uses deliberately tiny dimensions, not production model activations.

1. With T=6,N=10,d=128,H=4, what is the question→schema attention score shape and head width?
2. For legal action logits [1,0,-1] with gold first, what is its masked CE? An illegal logit 100 is masked.
3. With graph weights .2,.3 and messages [1,2],[3,0], calculate aggregate before residual/normalization.
4. Gate [.25,.75], graph [4,2], sc [0,6]: calculate mixture.
5. Hidden d=2, projected state [2,0], legal candidate vectors [1,0],[0,1]: pointer probability first?
6. A gold sequence has 50 steps, 90% per-step accuracy independent: probability all correct?
7. 100 queries, 60 answered, 45 correct: overall, coverage, conditional accuracy and risk?
8. For 5,316,005 FP32 parameters, estimate bytes of weights + gradients + two moment arrays.

## Answers

1. [1,4,6,10], width 32. 2. p=e/(e+1+e⁻¹)≈.665, CE≈.408.
3. Weighted sum [.2+.9,.4+0]=[1.1,.4], denominator max(1,.5)=1 → [1.1,.4].
4. [.25×0+.75×4,.75×6+.25×2]=[3,5].
5. Scaled scores [√2,0], p≈.804.
6. .9^50≈.00515 (0.515%); independence is illustrative.
7. 45% overall, 60% coverage, 75% conditional, 25% risk.
8. 85,056,080 bytes ≈85.1 MB decimal, not actual peak memory.

Review [[41 - Self attention numerical calculation]], [[54 - Relational message passing by hand]], [[58 - Gated feature fusion worked example]], [[76 - Loss components and gradient flow]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/graph.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/graph.py)
