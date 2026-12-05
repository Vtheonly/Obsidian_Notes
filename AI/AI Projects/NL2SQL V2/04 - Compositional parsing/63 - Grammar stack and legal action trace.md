# Grammar stack and legal action trace

A pushdown grammar tracks unfinished nodes/lists, filled fields and whether it expects a value. Actions include BOS (previous-action marker), NODE:Class, FIELD:name, LIST, END_LIST, LEAF:kind and END_NODE. Completion means a root exists, stack is empty and no value is expected.

Simplified fragment for a column:
| Action | Stack meaning |
|---|---|
| NODE:Column | open column |
| FIELD:this | expect its child |
| NODE:Identifier | open identifier |
| FIELD:this | expect identifier leaf |
| LEAF:identifier → amount | attach leaf |
| END_NODE | close identifier into column |
| END_NODE | close column |

This fragment would occur inside a legal root query. Required fields must exist before END_NODE; existing fields cannot be emitted again; max depth/actions prevent unbounded tree construction. Root accepts Select, Union, Intersect or Except. List grammar accepts nodes and closing list.

At each step `GrammarState.legal()` yields action IDs. The network masks all others before softmax. Some fields have specific allowed kinds; others broadly accept nodes/leaves/lists. Full scope/type validity is not enforced for every partial tree: compilation filters completed invalid trees. [[67 - Scope masking and post validation]].

## Source snapshot
- [src/nl2sql/v2/grammar.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/grammar.py)
