# Bi-encoder BGE and contrastive retrieval

A bi-encoder encodes the question and each searchable document independently, so schema vectors can be precomputed. In V1, BGE-small produces a unit vector from the first contextual token. Column descriptions and table descriptions supply lexical/semantic evidence. “salary” may be close to “monthly compensation” without sharing tokens.

For normalized vectors, dot product equals cosine. Contrastive retrieval makes positive documents score above distractors. With scores [2,1,0] and the first as gold, softmax gives [.665,.245,.090], CE=-ln(.665)=.408. Temperature divides logits and controls sharpness.

V2 does not call the standalone BGE retriever as its primary semantic system. The shared encoder creates pooled node vectors and question vectors; V2 uses cosine similarity as one feature and learns a ranking MLP. Its auxiliary contrastive objective uses multiple positive nodes, averaging negative log probability over positives.

**Important:** V1 BGE training, V2 dense auxiliary loss and V2 relevance MLP are distinct mechanisms. See [[52 - V2 retrieval objective by hand]].

## Source snapshot
- [src/nl2sql/retrieval/schema_retriever.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/retrieval/schema_retriever.py)
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
