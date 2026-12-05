# Scope masking and post validation

A scope determines visible relation bindings. Example: `SELECT c.name FROM customers c WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id=c.id)`. Inner scope sees o and the correlated outer c; outer cannot refer to o.

Canonical binding names remove arbitrary alias spellings, and physical identifiers come from runtime schema candidates. Actual grammar terminal masks mainly enforce kind and a few field constraints. They do not yet compute complete visibility and type masks for all partial trees. A wrong alias may be selected and rejected only after tree completion.

This separates structural legality (is this field allowed?) from binding validity (does this reference resolve?) and type validity (does this operation accept that expression?). All three matter. Stronger partial masks could prevent wasted beams and improve speed without adding natural-language heuristics.

Audit idea: measure fraction of grammar-complete beams rejected by scope validation; group by unknown relation, column, alias, invalid type and permission. Add tests for nested shadowing, correlated references, CTE dependencies and duplicate column names. [[92 - Structural tests versus learned ability]].

## Source snapshot
- [src/nl2sql/v2/grammar.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/grammar.py)
- [src/nl2sql/v2/ir.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/ir.py)
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
