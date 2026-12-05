# Literal spans and candidate scoring

Candidate memory c=[K,d] contains four sources: graph-indexed identifiers use fused node vectors; question spans use mean q over aligned token positions; finite grammar symbols use learned terminal embeddings; extra supplied values use shared encoder text pooling.

At each decoder step, projected state s is dot-multiplied with all candidate vectors, scaled by √d. Grammar allows only terminal kind compatible with the action. A numeric leaf cannot pick a string even if that has highest raw score.

Example: hidden width 2, projected state [1,1], candidates [2,0], [1,3], [0,0]. Raw dot/√2 = [1.414,2.828,0]. If first and third are numeric and second string, mask second; softmax over two = [.804,.196]. Thus type rules and neural scores cooperate.

Span heads predict start/end token logits, trained with CE when the gold pointer corresponds to a span. They are auxiliary supervision; current decode uses candidate-pointer log probabilities, not separately added span logits. Dates, units, multiword numbers and external normalized values still need improvement. [[60 - Dynamic terminal candidate inventory]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/grammar.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/grammar.py)
