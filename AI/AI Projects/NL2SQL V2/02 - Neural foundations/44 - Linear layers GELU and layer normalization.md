# Linear layers, GELU and LayerNorm

A linear layer maps x to Wx+b. If x has 3d+2=386 features and hidden size d=128, the retrieval layer has 386×128 weights and 128 biases. GELU introduces nonlinearity, approximately xΦ(x); a second linear layer produces a single relevance logit. Without nonlinearity, composing two affine layers is only one affine layer.

LayerNorm computes mean μ and variance σ² over the last feature axis of each vector, then y=γ(x−μ)/√(σ²+ε)+β. For x=[1,3], mean=2, variance=1, normalized ≈[-1,1] before learned scale/shift. This differs from BatchNorm, which depends on batch statistics. V2 graph and fusion normalize along node feature dimensions.

Sigmoid maps a scalar to (0,1) for independent gates. Softmax creates a probability distribution across mutually exclusive choices. Dropout randomly zeroes activations during training and is disabled at evaluation.

These small operations matter: concatenation preserves separate features; a linear layer mixes them; GELU permits nonlinear interactions; LayerNorm stabilizes feature scales. [[58 - Gated feature fusion worked example]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/graph.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/graph.py)
