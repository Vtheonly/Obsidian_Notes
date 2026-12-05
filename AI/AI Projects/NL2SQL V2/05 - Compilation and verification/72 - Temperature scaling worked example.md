# Temperature scaling by hand

V2 fits temperature T=exp(log_temperature) on held-out candidate confidence logits using LBFGS and BCE. T is clamped in [.05,100] during fitting. T>1 softens extreme probabilities; T<1 sharpens them. It preserves rank for positive T.

For confidence logits [-2,0,2], T=1 yields [.119,.5,.881]; T=2 yields [.269,.5,.731]. If outcomes [0,1,1], Brier at T=1 ≈(.014+.25+.014)/3=.093; at T=2 ≈(.072+.25+.072)/3=.131. In this toy sample T=2 is worse, illustrating why fitting uses data rather than assuming softening helps.

Calibration requires both outcome classes and at least two samples. It cannot make a wrong ranking right, and probabilities calibrated on candidate banks may not be calibrated on top-ranked query answers. The reported fit-set ECE is not independent testing.

Runtime uses confidence/T (temperature clamped at min .05). Threshold selection happens afterward, separately. [[73 - Risk coverage and safe abstention]].

## Source snapshot
- [src/nl2sql/v2/calibration.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/calibration.py)
- [src/nl2sql/v2/runtime.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/runtime.py)
