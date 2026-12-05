# BERT and ModernBERT in your engine

A BERT-family encoder transforms a sequence of token embeddings into contextual hidden states using bidirectional attention and feed-forward layers. A masked-language-model pretraining objective teaches representations by predicting masked tokens; V2 does not use that LM head for inference. `AutoModel` loads the backbone rather than a text-generation head.

V1: BGE-small produces dense retrieval embeddings; two separate ModernBERT models serve linker and verifier. V2: one backbone reused for question, node descriptions and extra candidate text. It may warm-start from a compatible V1 linker, otherwise use cfg.models.linker_model_id. The verified compact experiment used `prajjwal1/bert-tiny`, with 4,385,920 encoder parameters, while the ordinary configured linker model is ModernBERT-base.

ModernBERT is a BERT-family modernization; exact internal blocks, dimensions, positional mechanisms and attention schedule depend on the selected model config. The vault does not assign ModernBERT's dimensions to bert-tiny. Inspect `encoder.config` (hidden_size, num_hidden_layers, num_attention_heads, intermediate_size), and `parameter_report()`. V2's external width 128 and 4 heads are independent of the pretrained encoder's internal width and head count.

Pretrained language understanding is a starting point, not evidence that the model can generate correct SQL. [[78 - Fine-tuning and encoder transfer]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/training.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/training.py)
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
