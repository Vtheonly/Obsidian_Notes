# BM25 and lexical features by hand

BM25 scores lexical overlap with inverse document frequency and length normalization. Illustrate a term with IDF=2, k1=1.2, b=.75, document length equal to average. For term frequency 1, contribution=2×2.2/(1+1.2)=2. For frequency 3, contribution=2×6.6/4.2≈3.143, not 6. Repetition saturates. For rare terms, IDF is greater; implementation conventions vary.

V1 normalizes clipped BM25 scores, blends with dense scores using fixed 0.45/0.55 weights, and adds value evidence. V2's actual lexical feature is simpler: overlap of unique casefolded whitespace tokens divided by number of unique question tokens. For question words {find,customer,city}, a node text sharing {customer,city} scores 2/3. Punctuation and singular/plural mismatches can reduce overlap.

The V2 MLP learns how to combine this feature with cosine and contextual vectors; it does **not** currently use BM25 directly. More sophisticated lexical retrieval is a future experiment, not implemented fusion. [[59 - Retrieval MLP numerical dimensions]].

## Source snapshot
- [src/nl2sql/retrieval/schema_retriever.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/retrieval/schema_retriever.py)
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
