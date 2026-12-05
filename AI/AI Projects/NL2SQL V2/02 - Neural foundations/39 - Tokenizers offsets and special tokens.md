# Tokenizers, offsets and special tokens

The tokenizer splits input into subwords, maps them to IDs, adds model-specific special tokens, and returns an attention mask. Example only: "customers spent 1000" might produce [CLS, customers, spent, 1000, SEP]. Each content token has character offsets such as (16,20); actual offsets depend on tokenizer and exact text. V2 requires a fast tokenizer because it returns offset mappings.

Question encoding keeps contextual token states and offsets. Schema texts are batched in chunks of 32, padded and truncated to 96 tokens per text; a masked mean pools their projected states. Question tokenization has no silent truncation, but >512 tokens is rejected by resource policy. `encode_ids` discards token_type_ids for ModernBERT.

If a candidate span has character range [a,b), it selects tokens with token_end>a and token_start<b, excluding zero-width special offsets. The candidate representation is their mean. A multi-subword value still maps to one typed candidate.

**Caveat:** question pooling uses an ordinary mean over the single sequence, including special tokens; schema pooling uses attention masks. Span start/end logits are not currently used as inference ranking bonuses. [[61 - Literal spans and candidate scoring]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/training.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/training.py)
