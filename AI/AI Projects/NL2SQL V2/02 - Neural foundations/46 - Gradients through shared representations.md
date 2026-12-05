# Gradients through shared representations

If a shared encoder feeds both question and schema pathways, the loss derivative w.r.t. its weights is the sum of contributions through every use: ∂L/∂θ=∂L_q/∂θ+∂L_s/∂θ+∂L_candidates/∂θ. PyTorch autograd accumulates these automatically. Sharing does not create duplicate parameters.

Consider a single weight w used in y1=2w and y2=3w. If L=(y1−1)²+(y2−2)², at w=.5 the first term's gradient is zero, second is 2(1.5−2)×3=−3. Both paths still contribute to the total. A gradient may be zero if the task has no relevant supervision, even though a path exists.

Actual V2 parser stage trains encoder, graph, attention, retrieval and structural heads while freezing verifier/confidence. Verifier stage freezes the parser, runs contextual features without gradients, and trains only verifier/confidence. Calibration fits a scalar afterward. There is no end-to-end verifier gradient back to parser in this implementation.

A finite-gradient test proves connectivity under tested inputs, not accuracy or well-conditioned training. [[76 - Loss components and gradient flow]].

## Source snapshot
- [src/nl2sql/v2/training.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/training.py)
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
