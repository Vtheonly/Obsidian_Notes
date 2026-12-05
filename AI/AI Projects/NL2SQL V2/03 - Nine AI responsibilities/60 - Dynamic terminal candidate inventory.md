# Dynamic terminal candidates

V2 enumerates Candidate(kind,value,text,node,span). Physical identifiers (table/column names) use graph node index. Alias symbols c0…c63 and a0…a63 are grammar-level identifiers. String candidates come from supplied indexed values and contiguous question spans up to 8 whitespace words. Numeric tokens parsed by Decimal become number candidates; fixed structural constants, booleans, enum/data types and small ints are also available.

Deduplication key is (kind,str(value)); same spelling across tables can map to the first node. Scope/alias AST validation resolves final names, but candidate representation may lose distinctions between equally named columns. This is a real audit limitation, not a complete scoped-pointer system.

Example “orders over 1,000” creates a numeric candidate Decimal-normalized to "1000" and strings spanning words; it does not guarantee interpreting “over” correctly or normalizing “last month”. Gold SQL values are not injected into candidates. If gold terminal cannot be grounded, target construction fails and reports uncovered label.

The candidate inventory is variable-length [K] with resource cap 4096. All candidates are typed; pointers are learned. [[61 - Literal spans and candidate scoring]].

## Source snapshot
- [src/nl2sql/v2/grammar.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/grammar.py)
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
