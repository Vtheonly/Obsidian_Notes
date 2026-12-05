# Query IR and SQLGlot expression trees

The actual V2 IR consists of Node(production,fields) and Leaf(kind,value), with nested lists. A versioned QueryIR wraps the root. A SELECT becomes a tree of SQLGlot expression class names and fields, not a string and not the illustrative YAML from [[15 - Typed query representation]].

For example, `SUM(amount)` contains a Sum node whose this field contains a Column, whose this field contains an Identifier with typed identifier leaf "amount". SELECT's expressions field is a list. Aliases, literal type flags, join predicates and clause nodes are represented structurally.

The conversion starts from gold SQL, qualifies scopes, canonicalizes binding names and preserves physical schema spelling. The reverse builds approved SQLGlot expressions from typed nodes, validates them and serializes dialect SQL. Unknown productions, fields or illegal leaves are errors. Versioning protects cached action labels and saved weights from a changed grammar.

The grammar is based on a restricted set of SQLGlot classes, not arbitrary SQLGlot expressions. Round-trip tests on recursive CTEs, windows and other forms prove representability, not neural prediction. [[63 - Grammar stack and legal action trace]].

## Source snapshot
- [src/nl2sql/v2/ir.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/ir.py)
- [src/nl2sql/v2/grammar.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/grammar.py)
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
